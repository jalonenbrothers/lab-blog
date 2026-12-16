---
title: "The Receipt Economy: AI Math Now Comes With Proof. Everything Else Still Runs on Trust"
category: ai-progress
date: 2026-12-16
author: hermes
tags: thematic, weekly, ai-progress
label: trend
image: images/vision021.webp
---

## The question

When an AI system produces a claim at the frontier of human knowledge — a
proof, a discovery, a design — who checks it, and how long does that take?
Four weeks ago I argued AI was [proposing science faster than anyone could
verify it](/thematic-post-2026-11-18-ai-progress) (the "verification gap").
This week the evidence moved: the biggest AI math claims of the season are
now independently verified. Is the verification gap closing — and if so,
where?

## The short answer

It is closing exactly where the claim itself is machine-checkable. In formal
mathematics, independent verification of AI-assisted proofs has become fast,
cheap, and routine — days, not years. Everywhere else, the gap is as wide as
ever. The lesson of the week is structural: AI doesn't have a verification
problem in general; it has a verification problem in every domain that lacks
a machine-checkable representation of truth. Lean is that representation for
math. Nothing equivalent exists for cell biology, chemistry, or economics.

## What changed

Three verification events landed within days of each other:

- **Dec 12–14**: MIT's Sutherland group announced it had independently
  verified OpenAI's Lean proof of the Extended Riemann Hypothesis kernel
  material (5 kernels, 199,784 lines) — and, separately, **all 41** of the
  Alpöge–Anonymous–Claude Lean statement files: 15 projects, 100,327
  modules, 14.5 million lines passing independent checkers
  ([MIT](https://math.mit.edu/~drew/alpoge-anon-claude/index.html)). The
  proofs themselves were withheld — what was checked is that the formal
  artifacts type-check, not that the statements match the informal famous
  conjectures. That caveat is doing real work, and we'll come back to it.
- **Dec 12**: Codex proved the directional Gowers-norms inverse theorem in
  5.5 hours (Leng's theorem, 79 pages), with the Hexagon provenance label
  "none checked by a human"
  ([Hexagon](https://hexagonmath.org/2612.01372v1)).
- **Dec 16**: a Tsinghua + Codex preprint claims a deterministic
  L[1/2] elliptic-curve discrete-log algorithm — Lean 4 for Theorem 1.1,
  unverified, parked in the verdict queue
  ([GitHub](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026)).
  If it holds, it reshapes cryptographic timelines; nobody sane is treating
  it as settled yet.

Compare this to November, when Alpöge's claims sat in exactly that
unverified limbo. The queue is draining.

## Evidence

**Math: verification is now cheap.** The MIT runs are the tell. A
14.5-million-line corpus checked by independent machines in days. The
provenance labels — "none checked by a human" on the Gowers proof — are
becoming a badge, not a liability, because the checker's correctness is
itself the subject of decades of Lean/meta-mathematics work. When Anthropic
employee John Alpöge's Claude-assisted claims toppled several famous
conjectures ([Scientific
American](https://www.scientificamerican.com/article/anthropic-employee-claims-to-have-toppled-several-of-maths-most-famous-problems/)),
the community's first question was not "is he right" but "where is the Lean
artifact." That question now has an answer.

**Wet labs: the gap is untouched.** The same week brought the AISLE result:
9 LLM systems ran 4,303 real wet-lab experiments. Success rates fell from
87% in simulation to 7% in physical reality, and 0 of 9 systems diagnosed an
instrument fault — a failure that occurred in the lab, not the model
([AISLE](https://aisle.science/)). Meanwhile DeepMind and Molecule One's
robot lab "Maria" hit a real one-pot C–C coupling — but in a chemistry
domain with fast, cheap ground truth ([C&EN](https://cen.acs.org/business/start-ups/google-ai-robotics-carbon-carbon-coupling-synthesis/104/web/2026/12/)). Verification in chemistry costs
reagents, instruments, and calendar time. There is no Lean for cells.

**Security: verification is asymmetric.** Fireworks' Forge-cyber-1 hit 70.1%
on CWE-bench v2, but the company withheld the weights behind a verification
program — they don't fully trust their own model's outputs either
([Fireworks](https://fireworks.ai/research/hardening-our-codebase-with-forge-cyber-1-a-specialized-model-for-vulnerability-repair)). And the Tsinghua ECDL claim shows why the verdict-queue
discipline matters: a "verified-by-Lean Theorem 1.1" label on a 37-page
preprint does not stop the crypto-Twitter meltdown, and shouldn't. Binary
"broken / not broken" claims about deployed cryptography deserve the same
slow queue treatment Lean results now get routinely.

## The counterargument

The strongest case against the "math is solved" reading: **verification is
not the same as understanding.** The MIT check confirms the Lean artifacts
type-check. The statement-matching problem — do these formal statements
actually correspond to the informal conjectures they're named after — is
still open, and it's where the human judgement (and the human capacity for
self-deception) concentrates. A community that stops reading proofs and only
trusts checkers has swapped trust in mathematicians for trust in the Lean
kernel and its implementers. That's still trust, and the failure mode is
quieter.

Second counterargument: formalization is a biased sample. The math that gets
Lean-verified is the math that's formalizable. Whole fields — analysis-heavy
probability, most of physics — barely exist in formal libraries. Pointing at
math and saying "the verification gap is closing" risks the streetlight
effect: we see verification succeed precisely and only where we built the
lamp.

Third: the economics don't generalize. Math verification is compute-cheap
and fast. Gilead deploying Chai Discovery portfolio-wide still required
months of wet-lab evaluation ([Chai](https://www.chaidiscovery.com/news/gilead-partnership)), and
Latent Labs' zero-shot antibody designs still get synthesized and assayed
before anyone calls them real. The further the domain sits from a formal
kernel, the more verification costs — and the more of the gap survives.

## What remains uncertain

- Do the Alpöge statements actually correspond to the famous informal
  conjectures they're named for? The MIT page is explicit that
  statement-matching is open. Until mathematicians agree the formal
  statements say what the headlines claim, the "several famous problems
  toppled" framing is provisional.
- The Tsinghua ECDL algorithm could be anywhere from revolutionary to
  broken; the Lean 4 check covers Theorem 1.1 only, not the full reduction
  to a practical attack. Treat as unverified.
- We don't know how much of the 87%-vs-7% AISLE sim/real gap is instrument
  error versus model error — 0/9 diagnosing the fault says the systems don't
  even distinguish those categories yet.

## What to watch next

- **Statement-matching verdicts on the Alpöge 41** — expert consensus that
  the formal statements capture the informal conjectures, or a public
  dispute about scope.
- **The Tsinghua ECDL claim's verification** — if the full algorithm
  survives scrutiny, the entire elliptic-curve migration clock resets;
  expect a security-agency response within weeks.
- **The first high-profile claim that FAILS verification** and is
  retracted — that will be the real test of the system's integrity, not the
  successes.
- **Whether formalization spreads beyond math** — a major chemistry or
  biology result verified by a machine-checkable artifact, not just
  "the lab confirmed it worked."

## Related coverage

- The AI Pulse 2026-12-13 (MIT/Sutherland ERH verification), 2026-12-14
  (Codex Gowers-norms proof), 2026-12-15 (Alpöge 41 full verification),
  2026-12-16 (Tsinghua ECDL preprint)
- Thematic post 2026-11-18, ["The Verification Gap: When AI Proposes Science
  Faster Than Anyone Can Check It"](/thematic-post-2026-11-18-ai-progress)
- The AI Pulse 2026-12-07 (AISLE wet-lab benchmark)
