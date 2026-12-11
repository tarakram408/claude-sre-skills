---
name: cert-expiry-check
description: Check for TLS certificates that are expired or expiring soon on a Kubernetes or OpenShift cluster. Use when a route or ingress shows certificate errors, before a certificate renewal window, after a "certificate expired" alert, or as a periodic sweep for certificates nobody is watching.
---

# Certificate expiry check

An expired certificate takes a service down as surely as a crashed pod,
and it does so on a schedule somebody set months ago and forgot. This
skill finds every certificate that is expired or close to it, says who
owns each one, and separates "renewal automation has this" from "a human
must act."

## Ground rules

- Read-only. This skill never renews, replaces, or deletes a certificate
  or a TLS secret. Renewal steps are proposed to a human, never run.
- Never print private keys. Do not dump a TLS secret's `tls.key`, and do
  not paste decoded secret contents into logs or tickets. The public
  certificate (`tls.crt`) is enough for every check below.
- Every claim must come from output actually seen in this session. If a
  namespace could not be read, say so — an unchecked namespace is not a
  clean namespace.
- Plain English. Explain each finding as: what expires, when, what
  breaks, and what to do next.

## Step 1 — Inventory the certificates

Start from the places certificates actually live, not from memory:

```bash
# cert-manager, if installed: the managed certificates and their state
oc get certificates -A
oc get certificaterequests -A

# Routes and ingresses, and which secret each one serves
oc get routes -A
oc get ingress -A

# TLS secrets across the cluster (names and ages only — no contents)
oc get secrets -A --field-selector type=kubernetes.io/tls
```

On OpenShift, also note the platform certificates: the API server and
the default ingress/router certificate are managed and rotate
automatically, but a *custom* API or ingress certificate is the
cluster owner's problem. Check whether one is set:

```bash
oc get apiserver cluster -o yaml        # spec.servingCerts
oc get ingresscontroller default -n openshift-ingress -o yaml
```

## Step 2 — Read the expiry dates

For cert-manager certificates, the resource already knows:

```bash
oc get certificate <name> -n <ns> -o yaml
```

Read `status.notAfter` (expiry), `status.renewalTime` (when renewal
should start), and the `Ready` condition. A certificate whose
`renewalTime` has passed but which is not `Ready` means the automation
is stuck — that is a finding even if expiry is still weeks away.

For a plain TLS secret, read only the public certificate:

```bash
oc get secret <name> -n <ns> -o jsonpath='{.data.tls\.crt}' \
  | base64 -d \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

Check four things, not just the date:

- **Expiry** (`notAfter`) and **start** (`notBefore` — a certificate
  that is not valid *yet* usually means clock skew or a bad renewal).
- **Names** (subjectAltName): every hostname the route or ingress
  serves must be listed, or covered by a wildcard that actually matches
  (`*.example.com` covers `app.example.com`, not `example.com` itself
  and not `a.b.example.com`).
- **Issuer:** a self-signed or internal-CA certificate is fine if
  clients trust it, and an outage if they do not.
- **Chain:** if `tls.crt` holds several certificates, check each one —
  an intermediate can expire before the leaf. Split the bundle and run
  the same `openssl x509` command on each certificate.

## Step 3 — Check what clients actually see

The secret in the cluster is not always the certificate being served —
a load balancer or CDN in front may terminate TLS with its own. For
each public hostname that matters:

```bash
echo | openssl s_client -connect <host>:443 -servername <host> 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

If the served certificate differs from the secret, report both and say
which one clients hit. Renewing the secret does nothing for a
certificate that lives on the load balancer.

## Step 4 — Sort by urgency

- **FAIL — expired, or expiring within 14 days** with no working
  renewal automation. This is an outage with a date on it.
- **WARN — expiring within 30 days,** or renewal automation that
  should have acted (`renewalTime` passed, `Ready` not true, a
  `CertificateRequest` stuck or failed).
- **NOTE — expiring within 90 days** and healthy automation, or a
  long-lived certificate with no owner named. No action now; it belongs
  on a calendar, not in a surprise.

A certificate with no identifiable owner is a WARN at any date: when it
expires, nobody will know whose job the renewal is.

## Step 5 — Common pitfalls

- **Secret renewed, pod still serving the old certificate.** Many apps
  read the certificate once at startup. After a renewal, check whether
  the workload needs a restart or reload — and verify with Step 3, not
  by trusting the secret.
- **Right certificate, wrong namespace.** A route can only use a secret
  in its own namespace. A renewal applied to a copy elsewhere changes
  nothing.
- **OpenShift service serving certificates** (annotation
  `service.beta.openshift.io/serving-cert-secret-name`) rotate
  automatically — but only while the annotation and secret stay as the
  platform created them. A hand-edited secret breaks the rotation
  silently.
- **Clock skew** on a node or client makes a valid certificate look
  expired (or an expired one look valid). If dates look impossible,
  check the clock before blaming the certificate.

## Step 6 — Write it up

```
Certificates: <n checked> — <n FAIL, n WARN, n NOTE>
Could not check: <namespaces or hosts with no access, or "nothing">

Soonest first:
- <host or secret, namespace> — expires <date> (<n> days)
  Issuer: <issuer>  Names: <SANs>
  Renewal: <automatic and healthy / automatic but stuck: why / manual, owner: who>
  Action: <none / renew by <date> / fix the stuck renewal first>

Served vs stored: <matches / differs at <host> — clients see <issuer, expiry>>
```

Lead with anything already expired. End by naming the single most
urgent renewal and its owner — a list of dates with no owner attached
is how the next expiry surprise happens.
