# RNGdle+ supersession guidelines

**Goal:** reward distinct achievements, not every consequence of an achievement. A mathematical implication establishes validity, not automatically desirability.

## When to suppress
- **Same witness or stronger version of the same achievement:** usually sufficient. Double Hop covers Three of a Kind because the very same three positions qualify.
- **Meaningful mathematical consequence:** favor when the construction explains the target, particularly a generic background reward. Twice Squared covers Pythagorean via the integer-triangle construction; Colorless explains divisibility by 3, 7 and 13 through the repeated RGB pair.
- **Game-specific structural proof:** equally legitimate. Five of a Kind guarantees Contiguous Trips within six digits. For number-theoretic properties defined beyond the game, distinguish a proof using the range (Rough→Deficient) from merely observing no counterexamples (Perfect→Even).
- **Independent interest can override any implication.** Keep Power of Ten and Binary Soul, recognizable zero/nine patterns, and distinct divisor-statistics achievements independently rewarding. Elementary incidental properties need not be suppressed: Prime→Odd and Factorial→Even are rejected.
- **Rarity is supporting evidence, not justification.** Consider target EP, its size relative to source EP, and how many rolls lose it. Do not automatically suppress digit length or other background badges just because they are common.

## Conditional supersession
Ask **why do the exceptions exist?**, not just how many there are.
| Exception type | Example | Default |
|---|---|---|
| Insufficient witness length | Zipper→Hopscotch; two-digit rolls lack a third position | Favor |
| Boundary case | Practical→Even; 1 needs no representation of 2 | Consider; not automatic |
| Restricted mathematical identity | Even-length Palindrome→Eleven | Favor |
| Same witness only in part of overlap | Rhyme→Two Pair only if the repeated chunk has distinct digits | Use a precise witness condition |
| Independently meaningful subtype | Zipper→Alternator; Semiprime→Square-Free | Keep independent unless other justification outweighs |
| Conditional equivalence, no intrinsic direction | Neighbor Chain and Gap One on two-digit rolls | Keep independent; global rarity alone is insufficient |

A condition may select a small fraction of the source without being objectionable. Power of Two→Base 16 0/1 is valid for exponents divisible by four. Conversely, even a tiny exception class can represent real additional information. Distinguish logical necessity, independent interest and mathematical extendability; do not use a fixed exception-rate threshold.

## Implementation and validation
1. Check the actual predicates, relevant witnesses, and all roll-range implications. Do not add a rule based on co-occurrence alone.
2. Higher EP within a family covers weaker members (declaration order breaks ties); explicit and conditional edges propagate through every earned badge, including covered members. Check that the proposed relationship is not already covered by a path on all relevant rolls.
3. Use a shared condition for scoring and coverage attribution. Keep all earned badges discoverable and their evidence expandable. Avoid cycles and accidental suppression of independent witnesses through family paths.
4. Recount changed predicates and recalibrate scores exactly when scoring changes; during an explicitly deferred calibration, mark roll rarity unavailable rather than display stale cutoffs.
5. Explain surprising mathematical dependencies to players as an evidence improvement, not a reason to reject them. Record exceptions and rejected decisions in the [live backlog](RNGDLE-EVIDENCE-PLAN.md).

These are design guidelines, not an automatic rule generator. Independent gameplay interest is deliberately subjective.