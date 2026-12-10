# Problem Statement: DA/DVAS Traffic Dependency on Stickiness

**Jira:** ALGCQ-198838 — Out-of-scope item  
**Status:** Not addressed  
**Context ticket:** ALGCQ-212029 (NativeBridge ALB affinity cookie handoff for DVAS launch — in scope, delivered)

---

## The Problem in Plain Terms

There are multiple portal nodes and multiple DVAS nodes, all behind an AWS load
balancer. A session created on one node is not visible to any other node — session
state is local.

Two independent variants of this problem exist:

---

### Variant 1 — Portal stickiness (VueExplorer → mp.exe study open)

```
1. NativeBridge logs in         → AWS ALB routes to  Portal node 1
                                   SEM session lives on node 1

2. VueExplorer opens a study   → AWS ALB routes to  Portal node 2
                                   Node 2 has no session for this user
                                   → mp.exe fails to open the study
```

The user successfully logged in through NativeBridge, but when VueExplorer later
triggers a study open the request lands on a different portal node. That node does not
hold the authenticated session, so the request is rejected and the study never opens
in mp.exe.

**Root cause:** subsequent requests from VueExplorer (and from the SEM SignalR
connection mp.exe uses) are not pinned to the portal node that handled login.

---

### Variant 2 — DVAS stickiness (worklist study open + NativeBridge DVAS launch)

```
1. Login / session creation     → AWS ALB routes to  DVAS node 1
                                   Viewing session lives on node 1

2a. Worklist opens a study      → AWS ALB routes to  DVAS node 2
                                    Node 2 has no viewing session
                                    → study fails to open

2b. NativeBridge launches DVAS  → AWS ALB routes to  DVAS node 2  (same gap)
                                    → launch fails or opens blank viewer
```

Both the worklist-driven study open and the NativeBridge-initiated DVAS launch can
hit a different DVAS node than the one that owns the viewing session.

---

## What Has Been Addressed

| Ticket | What it solved |
|---|---|
| ALGCQ-205581 | F5 BIG-IP portal stickiness via URL session-ID parameter + iRule |
| ALGCQ-212029 | AWS ALB: captures the affinity cookie from the DVAS `api/Create` call and hands it to the Chrome window NativeBridge opens |

ALGCQ-212029 closes a **narrow** gap: the Chrome window that NativeBridge launches
for the DVAS web-viewer gets the right affinity cookie. It does not cover:

- Portal node stickiness for VueExplorer / SEM / mp.exe connections (AWS ALB path)
- DVAS node stickiness for worklist-triggered study opens
- DVAS node stickiness when NativeBridge itself launches DVAS and the session was
  created by a different entry point (e.g. the worklist)

---

## Problem Statement

> **Sessions are not pinned to the portal or DVAS node where they were created.
> Subsequent requests — VueExplorer study opens, SEM connections from mp.exe, and
> worklist-driven DVAS launches — are routed independently by the AWS load balancer
> and regularly land on a different node, causing study-open failures and session
> loss in multi-node deployments.**

---

## Failure Scenarios

### S1 — VueExplorer study open fails

| Step | Actor | Node |
|---|---|---|
| Login | NativeBridge | Portal node 1 |
| Study open request | VueExplorer | Portal node 2 ← no session |
| **Result** | mp.exe cannot open study | — |

### S2 — Worklist study open fails on DVAS

| Step | Actor | Node |
|---|---|---|
| Session creation | Login flow | DVAS node 1 |
| Open from worklist | Worklist client | DVAS node 2 ← no session |
| **Result** | Study fails to open | — |

### S3 — NativeBridge DVAS launch fails

| Step | Actor | Node |
|---|---|---|
| Session creation | Any path | DVAS node 1 |
| NativeBridge launches DVAS | NativeBridge | DVAS node 2 ← no session |
| **Result** | Blank viewer or launch error | — |

---

## Goal

Ensure that all traffic belonging to a session — VueExplorer requests, SEM/SignalR
connections, mp.exe study opens, NativeBridge DVAS launches, and worklist-triggered
opens — is consistently routed to the **same portal and DVAS node** where the session
was created.

### Success criteria (to be refined)

- [ ] VueExplorer study opens reach the same portal node as the NativeBridge login.
- [ ] mp.exe SEM connection reaches the same portal node as the NativeBridge login.
- [ ] Worklist-driven DVAS study opens reach the DVAS node that owns the session.
- [ ] NativeBridge-launched DVAS reaches the DVAS node that owns the session.
- [ ] The solution works with AWS ALB (affinity cookie) and F5 (URL parameter).
- [ ] Stickiness disables cleanly when turned off in SEM server configuration.
- [ ] No regression to ALGCQ-212029 (NativeBridge → Chrome affinity handoff).

---

## Open Questions

1. **How does VueExplorer construct the study-open URL?**  
   Does it include the portal host? Can a session-ID parameter be injected there the
   same way ALGCQ-205581 injects it into portal URLs?

2. **Does mp.exe's SEM SignalR connection go through the portal load balancer?**  
   If yes, it needs the same stickiness treatment as portal browser connections.

3. **Who creates the DVAS session in the worklist path?**  
   Is it the portal, the worklist client directly, or another service? The answer
   determines where the affinity cookie is first issued and who must carry it forward.

4. **Is the DVAS session ID exposed in the URL or only in a cookie?**  
   If it is in the URL (`vsm_id`), a URL-rewrite approach (similar to F5 iRule) may
   be applicable without cookie infrastructure.

5. **Can the affinity cookie captured by NativeBridge (ALGCQ-212029) be shared with
   the worklist client or VueExplorer?**  
   Or does each client need to capture and carry its own cookie independently?

---

## Related Artefacts

| File | Purpose |
|---|---|
| `ALGCQ-212029_DVAS_Launch_Affinity_Handoff_Design.html` | Design for the in-scope NativeBridge → Chrome handoff |
| `ALGCQ-212029_NativeBridge_AWS_ALB_Affinity_Cookies_Design.html` | ALB cookie capture and storage |
| `F5_LB_Session_Stickiness_Design.html` | F5 URL-parameter stickiness (ALGCQ-205581) |
| `BrowserAffinityHandoff.cs` | Holds captured affinity cookies; Chrome hand-off logic |
| `SEMHttpRequestLauncher.cs` | Captures affinity cookies from DVAS create response |
| `LoadBalancerAffinityCookies.cs` | Name allow-list, cookie selection, `AddTo` |
