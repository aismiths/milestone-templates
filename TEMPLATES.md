# Milestone Templates

Three shapes covering most fixed-price jobs $1,000 and up. Copy the one
closest to your project, adjust the titles/amounts/dates, and use it —
either paste it into your job description or proposal notes, or enter it
directly into Smith's milestone builder when posting a job or submitting a
proposal.

Every milestone amount here is $250 or more — that's the platform minimum,
to keep review/processing overhead reasonable relative to milestone size.

---

## 1. Simple 2-milestone split (deposit + final)

Good for smaller, well-scoped projects where there isn't a natural
mid-point checkpoint — a straightforward bug fix, a single-feature build,
a focused integration.

| # | Milestone | Amount | Acceptance criteria |
|---|-----------|--------|----------------------|
| 1 | Project kickoff & core implementation | 50% | Core functionality working end-to-end in a dev/staging environment — specific enough to demo |
| 2 | Final delivery & handoff | 50% | Deployed to production (or handed off per agreed method), client has verified the acceptance criteria from the original scope |

**Example — $2,000 job:**
- Milestone 1: "Auth + dashboard shell working in staging" — $1,000
- Milestone 2: "Production deploy + handoff docs" — $1,000

---

## 2. 4–5 milestone build-out (typical web app project)

Good for a multi-feature build where progress is genuinely incremental and
each phase is independently checkable.

| # | Milestone | Typical % | Acceptance criteria |
|---|-----------|-----------|----------------------|
| 1 | Setup, architecture, and design system | 15–20% | Repo scaffolded, CI passing, core data model + auth working, design tokens/components in place |
| 2 | Core feature #1 | 20–25% | The single most important feature working end-to-end, demoable |
| 3 | Core feature #2 | 20–25% | Second major feature working end-to-end, demoable |
| 4 | Integration & polish | 15–20% | Features integrated together, edge cases handled, responsive/accessible |
| 5 | Testing, deploy & handoff | 10–15% | Deployed to production, tests passing, documentation delivered |

**Example — $6,000 job:**
- Milestone 1: "Repo setup, Supabase auth, design tokens" — $1,000
- Milestone 2: "Job posting + proposal flow working end-to-end" — $1,500
- Milestone 3: "Payment + escrow flow working end-to-end" — $1,500
- Milestone 4: "Admin dashboard + notifications integrated" — $1,000
- Milestone 5: "Production deploy, test coverage, handoff docs" — $1,000

---

## 3. Discovery + build (when the scope isn't fully clear yet)

Good when the client knows the problem but the exact technical approach
needs a short discovery phase first — common for rescues of an
AI-tool-built app, or integrating with an unfamiliar third-party system.

| # | Milestone | Typical % | Acceptance criteria |
|---|-----------|-----------|----------------------|
| 1 | Discovery & scoped plan | 10–15% | Written findings + a concrete implementation plan with the remaining milestones' scope locked in |
| 2 | Core build | 50–60% | Split further per template #2 above if the remaining work is itself multi-phase |
| 3 | Final delivery & handoff | 25–35% | Deployed, verified against the plan from milestone 1 |

This shape exists specifically so neither side has to guess the full scope
upfront — milestone 1's output is what makes milestones 2–3's amounts and
acceptance criteria concrete, rather than guessed at before any real
investigation has happened.

---

## What makes a milestone's acceptance criteria actually usable

A good acceptance criterion is something a **third party could check
without asking either of you a follow-up question**. Compare:

- ❌ "Backend work" — not checkable, means something different to each side
- ✅ "User auth working end-to-end: signup, login, session persistence, and
  password reset all functional" — either it does these four things or it
  doesn't

If you can't tell whether a milestone is done just by reading the
criteria, rewrite the criteria before starting the work, not after.
