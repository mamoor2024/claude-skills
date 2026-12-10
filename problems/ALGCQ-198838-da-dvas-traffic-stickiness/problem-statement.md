# Problem Statement: Session Stickiness for NativeBridge and DVAS Workflows

**Jira:** ALGCQ-198838 — Out-of-scope item  
**Status:** Not addressed  
**Context ticket:** ALGCQ-212029 (partial fix for DVAS affinity handoff — in scope, delivered)

---

## Overview

Two independent workflows each have a session-stickiness problem caused by multiple
nodes sitting behind an AWS load balancer. Session state is node-local; any request
that lands on a different node than the one that handled login finds no session and
fails.

The two workflows are distinct: different entry points, different nodes, different
viewer applications.

---

## Workflow 1 — NativeBridge / mp.exe

### How it works

```
1. NativeBridge starts → user logs in
   → AWS ALB → Portal node 1
   → SEM session is created on node 1

2. VueExplorer page opens in the browser (served from portal)

3. mp.exe (Windows diagnostic viewer) is launched

4. User double-clicks a study in VueExplorer
   → AWS ALB → Portal node 2  ← different node
   → Node 2 has no session
   → Study does not open in mp.exe
```

### The stickiness problem

After login, all subsequent portal requests — the VueExplorer page, the study-open
calls that drive mp.exe, the SEM SignalR connection — must reach **Portal node 1**.
The AWS load balancer has no stickiness signal from these clients, so it routes them
independently and they regularly land on a different node.

### What is at stake

- Double-clicking a study in VueExplorer does nothing, or mp.exe shows an error.
- The SEM session disconnects because the SignalR connection lands on a node that
  does not own the session.

---

## Workflow 2 — DVAS / svmp.exe

DVAS (Digital Viewer Application Service) runs on its own set of nodes behind its own
AWS load balancer, separate from the portal nodes. The viewer is **svmp.exe** (not
mp.exe). There are two ways DVAS can be reached.

### Entry point A — Web (direct)

```
1. User logs in via the web browser
   → AWS ALB → DVAS node 1
   → Session is created on node 1

2. VueExplorer web UI opens

3. svmp.exe opens

4. User double-clicks a study in VueExplorer
   → AWS ALB → DVAS node 2  ← different node
   → Node 2 has no session
   → Study does not open in svmp.exe
```

### Entry point B — Launched from NativeBridge

NativeBridge.ini can be configured with `Product=DVAS`. In this mode NativeBridge
launches DVAS directly instead of connecting to the portal.

```
1. NativeBridge reads Product=DVAS from NativeBridge.ini
   → Launches DVAS

2. User logs in through the DVAS login flow
   → AWS ALB → DVAS node 1
   → Session is created on node 1

3. VueExplorer web UI and svmp.exe open (same as Entry point A)

4. User double-clicks a study in VueExplorer
   → AWS ALB → DVAS node 2  ← different node
   → Study does not open in svmp.exe
```

After the launch step, **Entry point B follows the same workflow as Entry point A**.
The stickiness problem is identical once DVAS is running; the only difference is how
DVAS was started.

### The stickiness problem

All requests after DVAS login — the VueExplorer web UI calls, the study-open requests
that drive svmp.exe — must reach **DVAS node 1**. Without a stickiness signal, the
load balancer routes them independently.

---

## Summary of the Two Problems

| | Workflow 1 (NativeBridge) | Workflow 2 (DVAS) |
|---|---|---|
| **Entry point** | NativeBridge.exe | Web browser — or NativeBridge with `Product=DVAS` |
| **Nodes** | Portal nodes | DVAS nodes |
| **Viewer** | mp.exe | svmp.exe |
| **Browser UI** | VueExplorer (served from portal) | VueExplorer web UI (served from DVAS) |
| **What fails** | Study open from VueExplorer doesn't reach mp.exe | Study open from VueExplorer doesn't reach svmp.exe |
| **Root cause** | Requests after login hit a different portal node | Requests after login hit a different DVAS node |

---

## What Has Already Been Addressed

| Ticket | What it solved | What it does NOT cover |
|---|---|---|
| ALGCQ-205581 | F5 BIG-IP portal stickiness via URL session-ID + iRule | AWS ALB path; DVAS nodes |
| ALGCQ-212029 | AWS ALB: captures affinity cookie from DVAS `api/Create` and hands it to the Chrome window NativeBridge opens | Portal node stickiness; DVAS worklist/web study opens |

---

## Goal

Ensure that after login — whether to a portal node or a DVAS node, and regardless of
whether DVAS was opened from the web or launched by NativeBridge — **all subsequent
requests in that session are pinned to the same node**.

### Success criteria (to be refined)

**Workflow 1 — NativeBridge / mp.exe**
- [ ] VueExplorer study-open requests reach the same portal node as the NativeBridge login.
- [ ] The SEM SignalR connection (used by mp.exe) reaches the same portal node.
- [ ] Works with AWS ALB affinity cookies.

**Workflow 2 — DVAS / svmp.exe**
- [ ] VueExplorer study-open requests reach the same DVAS node as the DVAS login, regardless of whether DVAS was opened from the web or launched by NativeBridge.
- [ ] svmp.exe session calls reach the correct DVAS node.
- [ ] Works with AWS ALB affinity cookies on the DVAS load balancer.

**Both workflows**
- [ ] Stickiness disables cleanly when turned off in SEM server configuration.
- [ ] No regression to ALGCQ-212029 (NativeBridge → Chrome affinity handoff).

---

## Open Questions

1. **Workflow 1:** How does VueExplorer construct the study-open URL? Can the portal
   affinity cookie (captured at NativeBridge login) be injected into or carried by
   that request?

2. **Workflow 1:** Does the mp.exe SEM SignalR connection go through the portal load
   balancer? If yes, it needs the same stickiness treatment.

3. **Workflow 2:** When DVAS is opened from the web, who issues the first request that
   determines the DVAS node — the browser, or a server-side redirect? This determines
   where the affinity cookie first appears and who must carry it forward.

4. **Workflow 2 / Entry point B:** When NativeBridge launches DVAS (`Product=DVAS`),
   does it make an `api/Create` call (same as ALGCQ-212029) or a different call? The
   answer determines whether the ALGCQ-212029 capture mechanism applies here.

5. **Both:** Is the ALB affinity cookie available to both the browser (VueExplorer)
   and the native client (mp.exe / svmp.exe), or only to one of them?

---

## Related Artefacts

| File | Purpose |
|---|---|
| `ALGCQ-212029_DVAS_Launch_Affinity_Handoff_Design.html` | Design for NativeBridge → Chrome affinity handoff |
| `ALGCQ-212029_NativeBridge_AWS_ALB_Affinity_Cookies_Design.html` | ALB cookie capture and storage design |
| `F5_LB_Session_Stickiness_Design.html` | F5 URL-parameter stickiness (ALGCQ-205581) |
| `BrowserAffinityHandoff.cs` | Holds captured affinity cookies; Chrome hand-off logic |
| `SEMHttpRequestLauncher.cs` | Captures affinity cookies from DVAS create response |
| `LoadBalancerAffinityCookies.cs` | Name allow-list, cookie selection, `AddTo` |
| `NativeBridge.ini` | Config file — `Product=DVAS` triggers NativeBridge DVAS launch mode |
