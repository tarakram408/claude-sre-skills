---
name: route-ingress-triage
description: Diagnose why an OpenShift Route or Kubernetes Ingress is not serving traffic — hostname does not resolve, route not admitted, 503 "Application is not available", empty endpoints, or the wrong backend answers. Use when users cannot reach an application through its route or ingress hostname but the pods may be fine.
---

# Route and ingress triage

"The app is down" through a route is really four separate questions:
does the hostname resolve, did a router admit the route, does the
service have ready endpoints, and does the backend answer on the port
the route points at. This skill answers them in that order, from the
outside in, so each layer is cleared before the next one is blamed.

## Ground rules

- Read-only. This skill never edits a route, ingress, service, or
  endpoint, and never restarts a router pod. Fixes are proposed to a
  human with the exact change shown, never applied.
- Never print private keys. If TLS is involved, the certificate's
  public details are enough; for expiry problems switch to the
  cert-expiry-check skill.
- Every claim must come from output actually seen in this session.
  "The route looks fine" is not evidence — the Admitted condition and
  the endpoint list are.
- Plain English. Name the layer that is broken, what proves it, and
  what to do next.

## Step 1 — Pin down the exact symptom

Get the hostname and the exact failure before touching the cluster.
Each symptom points at a different layer:

| Symptom | Likely layer |
|---|---|
| DNS name does not resolve | DNS record or wildcard apps domain |
| Connection refused / timed out | Router or load balancer not reachable |
| 503 "Application is not available" | Route admitted, but no ready endpoints |
| 404 from the router | Hostname or path not claimed by any route |
| TLS error in the browser | Certificate — use cert-expiry-check |
| Wrong application answers | Hostname claimed by another route/namespace |

```bash
curl -vk https://<hostname>/ -o /dev/null
nslookup <hostname>
```

Note the HTTP status and which certificate was presented, even on
failure. A 503 from the router already proves DNS and the router are
working — skip ahead to endpoints.

## Step 2 — Was the route admitted?

A route that no router admitted serves nothing, no matter how healthy
the pods are.

```bash
oc get route <name> -n <ns> -o yaml
```

Read `status.ingress`: each router that considered the route leaves an
entry with an `Admitted` condition. `Admitted=True` on at least one
router is enough. `Admitted=False` carries a reason — the common one
is `HostAlreadyClaimed`, meaning another route (often in a different
namespace) already owns that hostname, and the older claim wins. No
`status.ingress` at all means no router has picked the route up yet,
or none matches its labels.

For a Kubernetes Ingress, check the class and whether an address was
assigned:

```bash
kubectl get ingress <name> -n <ns> -o yaml
kubectl get ingressclass
```

An ingress with no `status.loadBalancer` address and a class no
controller serves will sit there forever looking valid.

## Step 3 — Does the service have ready endpoints?

This is the most common cause of the 503. The route points at a
service; the service points at pods matching its selector; only
*ready* pods become endpoints.

```bash
oc get svc <service> -n <ns> -o yaml
oc get endpoints <service> -n <ns>
oc get endpointslices -n <ns> -l kubernetes.io/service-name=<service>
oc get pods -n <ns> --show-labels
```

Compare three things by eye: the service `spec.selector` against the
pod labels (a one-character typo selects nothing), the endpoint list
(empty means no ready pods, whatever `oc get pods` says about
Running), and the ports — the route's `spec.port.targetPort` must
match a service port by name or number, and that service port's
`targetPort` must be a port the container actually listens on. A
named targetPort that no container port declares routes to nothing.

If endpoints are empty because pods are not Ready, the route is
innocent: hand over to pod-crash-triage and say so.

## Step 4 — Check the router or ingress controller

Only go here if routes are not being admitted or nothing answers at
all. On OpenShift the routers live in `openshift-ingress`:

```bash
oc get pods -n openshift-ingress
oc get ingresscontroller default -n openshift-ingress -o yaml
```

Read the IngressController conditions (`Available`, `Progressing`,
`Degraded`) and whether the router pods are Ready on the nodes that
should run them. One sick router pod out of several explains
intermittent failures that move between users. Do not restart
anything — report which pods, on which nodes, with what condition.

## Step 5 — Test inside versus outside

Separate "the cluster cannot serve it" from "the outside cannot reach
the cluster":

- From outside: the `curl` from Step 1. For a custom hostname, check
  its DNS record points at the router's canonical hostname or load
  balancer — a CNAME to an old cluster is a classic after a migration.
- From inside: if a shell in any pod is available, `curl` the service
  by its cluster DNS name (`<service>.<ns>.svc`) on the service port.
  If that works but the route does not, the backend is fine and the
  fault is between router and service — check for a NetworkPolicy in
  the namespace that does not allow ingress from the router namespace.

Propose any debug pod or `oc exec` to the human first; do not create
workloads in someone's namespace unasked.

## Step 6 — Common pitfalls

- **TLS termination mismatch.** Edge termination expects a plain HTTP
  backend port; passthrough expects the pod itself to speak TLS;
  re-encrypt needs a destination CA the backend certificate chains to.
  Pointing passthrough at an HTTP port (or edge at an HTTPS port)
  gives connection resets that look like a dead backend.
- **Path routes.** A route with `spec.path` only claims that path
  prefix. The hostname answering 404 at `/` may be correct behaviour.
- **Wildcard routes** need the router to allow them
  (`wildcardPolicy`); a wildcard claim silently not admitted is
  usually policy, not a bug.
- **Hostname claimed in another namespace.** `HostAlreadyClaimed`
  names the winner. Deleting or renaming the losing route does
  nothing until the owner releases the hostname — that is a
  coordination problem, not a config fix.
- **Readiness, not liveness.** Pods can be Running and passing
  liveness while failing readiness, which removes them from
  endpoints. "Pods are up" never clears the endpoints layer.
- **Stale DNS after a change.** If the route was just created or
  moved, check the record's TTL before debugging the cluster.

## Step 7 — Write it up

Report layer by layer, in the order checked:

```
Hostname: <hostname>
DNS: resolves to <answer> / does not resolve
Route: Admitted=True on <router> / Admitted=False (<reason>) / no status
Service: selector matches <n> pods; endpoints: <n> ready
Backend: answers on <port> from inside / not tested (why)
Verdict: <the broken layer, in one plain sentence>
Next step: <the exact proposed change, for a human to apply>
```

If every layer checks out and it still fails, say that plainly and
list what was not tested (a specific client network, IPv6, a WAF in
front) instead of guessing.
