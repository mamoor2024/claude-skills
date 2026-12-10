# Problem Statement: DA/DVAS Traffic Dependency on Stickiness

**Jira:** ALGCQ-198838 — Out-of-scope item  
**Status:** Not addressed  
**Context ticket:** ALGCQ-212029 (NativeBridge ALB affinity cookie handoff — in scope, delivered)

---

## Background

VuePACS deployments run behind load balancers (AWS ALB or F5 BIG-IP). Session state is
node-local, so every request belonging to a session must reach the same backend node —
this is *stickiness*.

Two stickiness mechanisms have been delivered for the portal + DVAS stack:

| Mechanism | Ticket | Traffic covered |
|---|---|---|
| F5 URL-parameter persistence (session ID in every query string + iRule) | ALGCQ-205581 | Portal browser connections |
| AWS ALB affinity cookie capture → Chrome hand-off | ALGCQ-212029 | NativeBridge `api/Create` call → DVAS web-viewer launch in Chrome |

Both mechanisms are driven by **NativeBridge** or the **portal browser**. They work
because NativeBridge controls both the HTTP request that receives the affinity cookie
and the browser that must reuse it.

---

## The Gap

The **Diagnostic Application (DA / mp.exe)** makes its own direct HTTP and DICOM
requests to DVAS nodes independently of NativeBridge:

- Image retrieval (WADO-RS, WADO-URI, DICOMweb)
- Viewing-session keep-alive and state calls
- Any subsequent REST calls mp.exe makes directly to the DVAS service endpoint

These requests originate from **mp.exe**, not from Chrome and not from NativeBridge's
`SEMHttpRequestLauncher`. As a result:

1. **No affinity cookie is seeded.** The ALB sees a new connection with no
   `AWSALB*` cookie and routes it independently.
2. **No URL parameter is injected.** The F5 session-ID mechanism is a portal concern;
   mp.exe constructs its own URLs from the DVAS connection details it received.
3. **mp.exe may land on a different node** than the one that accepted the
   `api/Create` call and holds the viewing-session state, causing session loss or
   viewer failures.

The ALGCQ-212029 handoff only bridges the gap between the `api/Create` response and
the first browser request. Once mp.exe starts making its own calls, it is outside
that handoff path entirely.

---

## Problem Statement

> **DA (mp.exe) makes direct HTTP/DICOM calls to DVAS nodes without any load-balancer
> stickiness mechanism, so those calls can land on a different node than the one
> holding the active viewing session, causing failures under multi-node deployments.**

### Specific failure scenario

```
1. NativeBridge → ALB → DVAS node A   POST api/Create    (AWSALB cookie → node A)
2. Chrome       → ALB → DVAS node A   GET  web-viewer    (cookie handed off → node A ✓)
3. mp.exe       → ALB → DVAS node B   GET  WADO image    (no cookie → random node ✗)
                                        ↑ node B has no session for this vsm_id
                                          → 404 / session-not-found / blank viewer
```

### Why the existing mechanisms do not cover it

| Root cause | Why ALGCQ-212029 does not help |
|---|---|
| mp.exe has no access to `BrowserAffinityHandoff` | That class is in `Algotec.SessionManagerClient`, a .NET assembly loaded only by NativeBridge, not by mp.exe |
| mp.exe constructs URLs itself | The `BuildLaunchUrl` rewrite only applies to the URL that NativeBridge hands to `SEMBrowserLauncher`; mp.exe does not go through that path |
| mp.exe's `HttpClient` is not pre-seeded | `SEMHttpRequestLauncher.getClient()` seeds the portal affinity cookies; mp.exe has its own HTTP stack with no such seeding |

---

## Goal

Ensure that DA (mp.exe) HTTP/DICOM requests to DVAS nodes are consistently routed to
the **same node** that accepted the `api/Create` call, without breaking the existing
mechanisms for portal and Chrome traffic, and without introducing a dependency on a
specific load-balancer type (ALB or F5).

### Success criteria (to be refined)

- [ ] mp.exe requests to a DVAS host carry the same ALB affinity cookie that was
  captured during the `api/Create` call.
- [ ] The stickiness works for both AWS ALB (`AWSALB` / `AWSALBAPP` cookies) and
  F5 (session-ID URL parameter, if applicable to DVAS).
- [ ] The mechanism does not break when stickiness is disabled in the SEM server
  configuration (`NamePatterns == null`).
- [ ] No credential or session token is leaked via the cookie channel.
- [ ] Existing NativeBridge → Chrome handoff (ALGCQ-212029) is unaffected.

---

## Open Questions

1. **How does mp.exe currently receive the DVAS endpoint?**  
   Does it get the URL from `IMP_Base.Init(...)` via COM, from a SEM action, or from
   a config file? The answer determines where the affinity cookie can be injected.

2. **Does mp.exe use a shared `HttpClient` or a fresh one per request?**  
   A shared client with a `CookieContainer` would allow seeding the affinity cookie
   once at session start.

3. **Can `BrowserAffinityHandoff` be made accessible to mp.exe?**  
   Or does mp.exe need its own independent mechanism to request and store the cookie?

4. **Is DVAS traffic on F5 deployments also affected, or only AWS ALB?**  
   The F5 URL-parameter mechanism is portal-side; it is unclear whether DVAS nodes
   behind F5 also use a cookie or iRule for stickiness.

5. **What is the session lifetime on DVAS?**  
   If the viewing session times out before mp.exe makes image requests, stickiness
   is irrelevant; clarifying the timeout bounds the urgency.

---

## Related artefacts

| File | Purpose |
|---|---|
| `ALGCQ-212029_DVAS_Launch_Affinity_Handoff_Design.html` | Full design for the in-scope NativeBridge → Chrome handoff |
| `ALGCQ-212029_NativeBridge_AWS_ALB_Affinity_Cookies_Design.html` | ALB cookie capture design |
| `F5_LB_Session_Stickiness_Design.html` | F5 URL-parameter stickiness (ALGCQ-205581) |
| `BrowserAffinityHandoff.cs` | Static state class that holds captured cookies |
| `SEMHttpRequestLauncher.cs` | Captures affinity cookies from the DVAS create response |
| `LoadBalancerAffinityCookies.cs` | Name allow-list, cookie selection, `AddTo` |
