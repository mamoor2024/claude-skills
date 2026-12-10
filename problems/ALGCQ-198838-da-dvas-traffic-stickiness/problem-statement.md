# Problem Statement: Session Stickiness for NativeBridge and DVAS Workflows

**Jira:** ALGCQ-198838 — Out-of-scope item  
**Status:** Not addressed  
**Context ticket:** ALGCQ-212029 (partial fix for DVAS affinity handoff — in scope, delivered)

---

## DVAS Architecture (reference)

Before describing the problem, the key DVAS components and their relationships:

| Component | Where it lives | Responsibility |
|---|---|---|
| **Portal / SEM service** | Portal server (behind portal LB) | Session management, orchestrates launches |
| **WPM Service** | DVAS server (behind DVAS LB) | Creates and manages WPM Applications |
| **WPM Application** | DVAS server | One instance per user login session; holds WP References |
| **WP Reference** | DVAS server | One per open viewer; owns the `vsmid` for that viewer |
| **VE browser** | Client workstation | VueExplorer — the study worklist UI |
| **WP webclient browser** | Client workstation | The DVAS web viewer opened per study |
| **svmp process** | Client workstation | The local viewer process; addressed via `svmpguid` from mvsgateway |

---

## Normal Launch Flow (DVAS architecture)

```
Step 1   VE browser → Portal LB → Portal node 1
         VE connects to SEM.
         ► Portal LB establishes stickiness to Portal node 1 for this workstation.

Step 1b  SEM checks Start App = VE, Product = DVAS.
         SEM asks Window Manager to launch a new WPM Application.
         SEM launch request includes SEM_DOMAIN = Portal node 1
         (the specific portal node chosen in step 1).

Step 2   Window Manager → DVAS LB → DVAS node A
         Window Manager asks WPM Service to create a new WPM Application,
         passing SSOT (login token) and SEM_DOMAIN.
         ► DVAS LB issues an affinity cookie binding this workstation to DVAS node A.

Step 2.1 WPM Application is created on DVAS node A by WPM Factory.

Step 3.1 WPM Application connects to SEM on Portal node 1
         (using SEM_DOMAIN received in step 2).
Step 3.2 SEM approves; sends Join Perform to WPM Application.

Step 4   WPM Application creates a WP Reference on DVAS node A.
         WP Reference is assigned a new vsmid.

Step 5   WP Reference requests launch of a WP (viewer) with the vsmid and SSO token.

Step 6   WPM Application sends Launch WP webclient request (via SEM client on DVAS).

Step 7   SEM sends Launch command to Window UI Manager on the client workstation.

Step 8   Window UI Manager opens a new browser with the DVAS viewer URL,
         passing ssot, vsmid, and other parameters.

Step 8.1 WP webclient connects to mvsgateway → gets svmpguid → connects to svmp process.

Step 9   WP webclient → DVAS LB → DVAS node A  (supposed to be sticky since step 2)
         WP webclient connects to WP Reference on DVAS node A
         and verifies the vsmid matches the one created in step 4.
```

The document states step 9 is **"supposed to be sticky since step 2"**. This is the
critical gap: the affinity established in step 2 must still be in effect when the WP
webclient makes its connection in step 9. If the DVAS LB routes step 9 to a different
node, the WP Reference is not found and the viewer fails.

---

## Problem 1 — NativeBridge Workflow (mp.exe viewer)

### Workflow

```
1. NativeBridge → user logs in
   → Portal LB → Portal node 1
   → SEM session created on Portal node 1

2. VueExplorer page opens in the browser.

3. mp.exe (Windows diagnostic viewer) is launched.

4. User double-clicks a study in VueExplorer.
   → Portal LB → Portal node 2   ← different node
   → Portal node 2 has no session
   → Study does not open in mp.exe.
```

### The gap

The Portal LB is intended to establish stickiness at step 1 when VE connects to SEM.
On **F5** deployments this is solved by ALGCQ-205581 (URL session-ID parameter + iRule).
On **AWS ALB** deployments the equivalent mechanism is missing: subsequent requests from
VueExplorer and mp.exe carry no affinity signal, so the ALB routes them freely.

### What fails

- Double-clicking a study in VueExplorer does nothing (request lands on wrong node).
- mp.exe SEM connection may also drift to a different portal node, breaking the session.

---

## Problem 2 — DVAS Workflow (svmp.exe / WP webclient viewer)

There are two ways to enter the DVAS workflow. After entry the problem is identical.

### Entry point A — Web (direct)

The user opens the DVAS URL in the browser directly.  
Login → DVAS LB → DVAS node A. The full launch flow above proceeds from step 1.

### Entry point B — Launched by NativeBridge (`Product=DVAS`)

`NativeBridge.ini` contains `Product=DVAS`.  
NativeBridge starts and launches DVAS directly.  
After the DVAS launch step the workflow is identical to Entry point A.

### The gap (both entry points)

```
Step 2   Window Manager → DVAS LB → DVAS node A
         WPM Application and WP Reference created on DVAS node A.
         DVAS LB affinity cookie issued — binds to DVAS node A.

Step 9   WP webclient → DVAS LB → DVAS node B   ← different node
         WP Reference for this vsmid lives on DVAS node A, not node B.
         → "Session not found" / blank viewer / launch failure.
```

The affinity cookie from step 2 is not carried by the WP webclient browser in step 9.
Chrome opens as a new process with an empty cookie jar and no knowledge of the
affinity signal established by the Window Manager's HTTP call.

ALGCQ-212029 addressed a specific sub-case of this: when **NativeBridge itself** makes
the `api/Create` call it captures the affinity cookie and hands it to Chrome via a
URL-fragment hand-off page. This covers Entry point B when NativeBridge is the
Window Manager.

What remains uncovered:
- Entry point A (web login): the browser that makes the step-2 call and the browser
  that makes the step-9 call may be different browser processes/sessions with no
  shared cookie jar.
- Any path where the Window Manager making the step-2 call is not NativeBridge (e.g.
  the portal VE session manager).

---

## Summary

| | Problem 1 (NativeBridge / mp.exe) | Problem 2 (DVAS / svmp.exe) |
|---|---|---|
| **Entry** | NativeBridge.exe | Web browser — or NativeBridge with `Product=DVAS` |
| **Nodes** | Portal nodes | DVAS nodes |
| **Viewer** | mp.exe | svmp.exe (via WP webclient + mvsgateway + svmpguid) |
| **Affinity signal** | Portal LB cookie (AWS ALB) | DVAS LB cookie (issued at step 2 / `api/Create`) |
| **Who must carry it** | VueExplorer browser + mp.exe SEM client | WP webclient browser (step 9) |
| **What breaks** | Study open from VueExplorer does not reach mp.exe | WP webclient cannot find WP Reference (wrong node) |
| **F5 fix exists?** | Yes — ALGCQ-205581 | No |
| **AWS ALB fix exists?** | No | Partial — ALGCQ-212029 (NativeBridge path only) |

---

## What Has Already Been Addressed

| Ticket | What it solved | What it does NOT cover |
|---|---|---|
| ALGCQ-205581 | F5 portal stickiness via URL session-ID + iRule | AWS ALB path; DVAS nodes |
| ALGCQ-212029 | NativeBridge captures DVAS affinity cookie from `api/Create` and hands it to Chrome | Portal node stickiness (AWS ALB); DVAS web-login path (Entry point A) |

---

## Goal

For **Problem 1**: ensure VueExplorer requests and mp.exe SEM connections are pinned to
the same portal node as the NativeBridge login, on AWS ALB deployments.

For **Problem 2**: ensure the WP webclient browser in step 9 carries the same DVAS
affinity cookie that was issued in step 2, regardless of whether DVAS was entered via
web or via NativeBridge, so it reaches DVAS node A where the WP Reference lives.

### Success criteria

**Problem 1 — NativeBridge / Portal**
- [ ] VueExplorer study-open requests reach the same portal node as the NativeBridge login (AWS ALB).
- [ ] mp.exe SEM SignalR connection reaches the same portal node.

**Problem 2 — DVAS / WP webclient**
- [ ] WP webclient (step 9) carries the DVAS affinity cookie issued at step 2 — both for web entry (Entry A) and NativeBridge entry (Entry B).
- [ ] WP Reference lookup (vsmid verification) succeeds consistently in multi-node deployments.
- [ ] No regression to ALGCQ-212029 (NativeBridge → Chrome hand-off).

**Both**
- [ ] Stickiness disables cleanly when turned off in SEM server configuration.
- [ ] Works consistently alongside the existing F5 and AWS ALB mechanisms.

---

## Open Questions (updated from architecture doc)

1. **Problem 1:** The portal LB is intended to go sticky at step 1 (VE→SEM). On AWS
   ALB, what prevents subsequent VueExplorer requests from carrying the affinity
   cookie that the ALB would have issued at step 1?

2. **Problem 2 / Entry A:** In the web-login path, is the step-2 `api/Create` call
   made by the browser (which already holds an ALB cookie) or by a server-side
   component? If server-side, the browser has no cookie and Entry A is not covered
   by any existing mechanism.

3. **Problem 2:** The `vsmid` is passed in the step-8 URL. Can the DVAS affinity
   cookie also be embedded in that URL (similar to the ALGCQ-212029 fragment
   hand-off) so the WP webclient browser picks it up without a prior cookie?

4. **Both:** `SEM_DOMAIN` pins the WPM Application → SEM connection to a specific
   portal node. Is there an equivalent parameter that pins the WP webclient → DVAS
   connection to a specific DVAS node? If so, it could replace the affinity-cookie
   approach for Problem 2.

---

## Related Artefacts

| File | Purpose |
|---|---|
| `dvas_architecture.docx` | DVAS component architecture and launch-flow description |
| `ALGCQ-212029_DVAS_Launch_Affinity_Handoff_Design.html` | Design for NativeBridge → Chrome affinity hand-off |
| `ALGCQ-212029_NativeBridge_AWS_ALB_Affinity_Cookies_Design.html` | ALB cookie capture and storage design |
| `F5_LB_Session_Stickiness_Design.html` | F5 URL-parameter stickiness (ALGCQ-205581) |
| `BrowserAffinityHandoff.cs` | Holds captured affinity cookies; Chrome hand-off logic |
| `SEMHttpRequestLauncher.cs` | Captures affinity cookies from DVAS `api/Create` response |
| `LoadBalancerAffinityCookies.cs` | Name allow-list, cookie selection, `AddTo` |
| `NativeBridge.ini` | `Product=DVAS` triggers NativeBridge DVAS-launch mode |
