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

### Root cause

**NativeBridge login and VueExplorer are different browsers with separate cookie jars.**

- NativeBridge login happens inside an embedded **WebView2** browser.
- VueExplorer opens in a separate **Chrome** browser process.

The Portal ALB issues an affinity cookie to the WebView2 session during login. Chrome
has no access to that cookie — it opens with an empty jar and the ALB routes its
requests independently. This is structurally identical to the DVAS root cause solved
by ALGCQ-212029 (NativeBridge `HttpClient` vs Chrome).

On **F5** deployments this is solved by ALGCQ-205581 (URL session-ID injected into
every portal URL + iRule). On **AWS ALB** deployments the equivalent mechanism is
missing.

### What fails

- Double-clicking a study in VueExplorer does nothing (Chrome request lands on wrong portal node).
- mp.exe SEM connection may also drift to a different portal node, breaking the session.

---

## Problem 2 — DVAS Workflow (svmp.exe / WP webclient viewer)

There are two ways to enter the DVAS workflow. After entry the problem is identical.

### Entry point A — Web (direct)

The user opens the DVAS URL in the browser directly.  
Login → DVAS LB → DVAS node A. The browser holds the DVAS ALB affinity cookie from
login. The step-2 `api/Create` call is made **by that same browser**, so it carries
the affinity cookie — the DVAS ALB correctly routes it to DVAS node A, and the WPM
Application and WP Reference are created there.

The gap is at **step 8**: the WP webclient viewer opens in a **new browser window**.
That new window has no affinity cookie and the DVAS ALB routes its step-9 request
independently, potentially landing on a different node.

### Entry point B — Launched by NativeBridge (`Product=DVAS`)

`NativeBridge.ini` contains `Product=DVAS`.  
NativeBridge starts and launches DVAS directly.  
After the DVAS launch step the workflow is identical to Entry point A.

### The gap (both entry points)

In both entry points the DVAS affinity cookie is correctly issued and present during
the step-2 `api/Create` call. The gap is always the same: **step 8 opens a new browser
window** that does not inherit the affinity cookie from the step-2 call.

```
Entry A — Web
  Step 2   Browser (logged-in, has cookie) → DVAS LB → DVAS node A   ✓
  Step 8   NEW browser window opened for WP webclient (no cookie)
  Step 9   New window → DVAS LB → DVAS node B   ✗  WP Reference not found

Entry B — NativeBridge (Product=DVAS)
  Step 2   NativeBridge HttpClient → DVAS LB → DVAS node A            ✓ (ALGCQ-212029)
  Step 8   Chrome opened by NativeBridge (no cookie — different process)
  Step 9   Chrome → DVAS LB → DVAS node B   ✗  (without ALGCQ-212029 hand-off)
```

ALGCQ-212029 addressed Entry B: NativeBridge captures the affinity cookie from its
`HttpClient` and hands it to Chrome via a URL-fragment hand-off page before step 8.

**Entry A remains uncovered**: the browser makes step-2 itself (with cookie), but the
new WP webclient window that opens at step 8 has no mechanism to receive that cookie.

---

## Summary

| | Problem 1 (NativeBridge / mp.exe) | Problem 2 (DVAS / svmp.exe) |
|---|---|---|
| **Entry** | NativeBridge.exe | Web browser (Entry A) — or NativeBridge `Product=DVAS` (Entry B) |
| **Nodes** | Portal nodes | DVAS nodes |
| **Viewer** | mp.exe | svmp.exe (via WP webclient + mvsgateway + svmpguid) |
| **Cookie holder at login** | WebView2 (NativeBridge embedded browser) | Logged-in browser (Entry A) / NativeBridge HttpClient (Entry B) |
| **Who needs the cookie** | Chrome (VueExplorer) — separate process, empty jar | WP webclient — new browser window, empty jar |
| **Root cause** | WebView2 and Chrome are different browsers; cookie not shared | New browser window opened at step 8 has no cookie from step-2 call |
| **What breaks** | Study open from VueExplorer does not reach mp.exe | WP webclient cannot find WP Reference (wrong DVAS node) |
| **F5 fix exists?** | Yes — ALGCQ-205581 | No |
| **AWS ALB fix exists?** | No | Entry B partial — ALGCQ-212029; Entry A uncovered |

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

## Confirmed Solution Direction

Both problems share the same structural fix: **embed the affinity cookie in the URL
used to open the new browser**, so the new browser can write the cookie before its
first request to the LB. This is the same technique as ALGCQ-212029.

### Problem 1 — Portal affinity hand-off to Chrome (VueExplorer)

The Portal ALB affinity cookie is held by NativeBridge's **WebView2** session.
Before VueExplorer opens in Chrome, NativeBridge must:

1. Extract the portal affinity cookie from the WebView2 cookie store.
2. Build a hand-off URL (same `LbAffinityHandoff.html` mechanism as ALGCQ-212029)
   targeting the VueExplorer entry point.
3. Open Chrome on that hand-off URL — Chrome writes the cookie, then redirects to
   the real VueExplorer URL.

Chrome now carries the portal affinity cookie on all subsequent requests, pinning it
to Portal node 1.

### Problem 2 / Entry A — DVAS affinity hand-off for web-login path

The DVAS ALB affinity cookie is held by the **logged-in browser session** that made
the step-2 `api/Create` call. The server (DVAS/portal) must:

1. Read the affinity cookie from the step-2 request (it is present in that call).
2. Include it in the step-8 URL passed to the Window UI Manager (alongside `vsmid`
   and `ssot`), using the URL-fragment hand-off pattern.
3. The WP webclient browser writes the cookie before connecting to DVAS at step 9.

This extends the ALGCQ-212029 pattern from NativeBridge-driven launches (Entry B) to
web-driven launches (Entry A).

---

## Open Questions

1. **Both:** `SEM_DOMAIN` pins the WPM Application → SEM connection to a specific
   portal node. Is there an equivalent parameter that could pin the WP webclient →
   DVAS connection to a specific DVAS node by node identity rather than by affinity
   cookie? If so, it would be an alternative to the cookie hand-off for Problem 2.

2. **Problem 1:** When NativeBridge opens Chrome for VueExplorer, does it use
   `SEMBrowserLauncher` (the same code path as ALGCQ-212029)? If yes, the hand-off
   infrastructure is already in place and only the portal cookie capture is new work.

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
