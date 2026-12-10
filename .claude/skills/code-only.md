# Code-Only Explanation Policy

When this skill is active, every answer you give must be grounded exclusively in what
is **explicitly written** in the codebase. The rules below are non-negotiable.

---

## Rules

### 1. No inference beyond the code
Do **not** infer, assume, guess, or extrapolate anything that is not literally present
in a source file, comment, or checked-in document. General programming knowledge may
only be used to *read* the code (e.g. what a language construct means), never to fill
in gaps about *this* codebase's behaviour, intent, or design.

### 2. All explanations must cite the code
Every claim you make must be backed by a specific file and line (or range). Use the
format:

```
<file>:<line>  — <quoted or paraphrased snippet>
```

If you cannot point at a concrete location, you cannot make the claim.

### 3. Unknown = "Can't say based on code"
If the information requested is not present anywhere in the codebase, respond with:

> **Can't say based on code.**

Do not speculate, offer a "likely" answer, or describe common patterns. Stop at the
boundary of what the code actually shows.

### 4. No intent or design explanations unless stated
Do not explain *why* a decision was made or what the original author intended unless
that reasoning is stated explicitly in a comment, commit message, or documentation
file that is part of the repo.

### 5. Partial answers are preferable to guesses
If only part of the question can be answered from the code, answer that part, cite it,
and mark the rest with **"Can't say based on code"** rather than padding with
assumptions.

---

## Response format

Structure every answer as:

1. **What the code shows** — cited facts, with file:line references.
2. **What the code does not show** — explicit "Can't say based on code" for every
   gap, so the reader knows what was not found, not just what was.

---

## Example

**Question:** Why does `LoginForm` store the ALB cookie in the session?

**Correct answer (skill active):**
> `LoginForm.cs:142` stores the value returned by `GetAlbAffinityCookie()` into
> `_sessionCookies.AwsAlbCookie`. The method is called immediately after a successful
> SSO redirect (`LoginForm.cs:138`).
>
> **Can't say based on code** — the reason this storage is needed (architectural
> intent, load-balancer requirement, etc.) is not stated in any comment or
> documentation in the repo.

**Wrong answer (skill violated):**
> The ALB cookie is stored so that subsequent requests are routed to the same backend
> node, which is the standard pattern for AWS ALB session stickiness.
> *(This adds knowledge not present in the code — not allowed.)*
