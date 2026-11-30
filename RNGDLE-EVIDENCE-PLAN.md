# Pending evidence and scoring suggestions
Live backlog, plus explicitly labeled rejected/deferred ideas. Historical [implication review](RNGDLE-SUPERSESSION-REVIEW-2026-11-30.md) remains unchanged. Preserve uniform default, missing-vowel and base-palindrome presentation; no prime-permutation redesign.
## Next step — targeted visual regression and remaining scoring decisions
Test 1260 and 108135 for fang whitespace; 0 and 1 for Trimorphic under Idempotent; 999999 for individual covered badge disclosures; 0 for Named Color without RGB/lightness detail. Transcendant is roll-only, above 33,389,955 EP (100 rolls). Homogeneous→Even Spacing is conditional. Check both themes.
## Priority 2 — pending scoring decisions
Pending list excludes existing transitive coverage and proposals with zero incremental EP impact under current rules (audit below). Sum of Powers and Power Anagrams are split by exponent divisibility; power-of-two base digit badges use directed implications (calculation version 19). Some historical suggestions are questionable; review before applying. Prefer direct same-witness implications; retain independent properties and exact-number exceptions. Recalculate all scores if rules change.
- `snake` → `pair`
- `kind5` → `pocket`
- `framed4` → `miniecho`, `pocket`
- `run4` → `miniecho`, `pocket`
- `run5` → `miniecho`, `pocket`
- `run6` → `pocket`
- `asc` → `groundedextreme`, `hetero`
- `dec` → `liftoffextreme`, `hetero`
- `cascade` → `groundedextreme`, `scramble`
- `waterfall` → `liftoffextreme`, `scramble`
- `con2` → `neighbors`
- `con2c` → `neighbors`
- `con3` → `neighbors`
- `con3c` → `neighbors`
- `con4` → `neighbors`
- `con4c` → `neighbors`
- `base2` → `fibbin`, `hexnums`
- `terminating` → `humble`
- `hcn` → `practical`
- `super` → `hcn`, `practical`
- `sqtwice` → `pyth`
- `con2two` → `neighbors`
Pairs split; Base-N Repdigit separated; higher base palindrome tiers and Repeated Digits remain families. Mirror Powers and Consecutive Numbers restructuring not approved. Full Repeated Digits split deferred by user; example 121113 earns Four of a Kind (8437 EP) and Framed Triple (6532 EP), currently only Four of a Kind scores. Keep existing family unless reconsidered. Lower confidence: highly composite/practical, superabundant/highly composite, twice squared/Pythagorean, cross-representation implications. Keep independent by default.
### Version 18 transitivity and scoring audit
Removed 13 redundant direct graph edges without changing closure: idempotent→pow2 through pow9, run5→hop3, hexrep→basepal3, seq3/seq4/straight→neighbors. 155 direct edges; 266 closure edges. Current three conditional rules all affect EP (rhyme→twopair: 29241 rolls; repunit→homog: 4; homog→evensp: 36). Same-family edges may propagate cross-family suppression, so do not delete them solely because of family membership.
Pending historical proposals removed as already covered transitively: kind5→cpair/hop2. Additional proposals archived here as having zero incremental EP impact in v18 (not unconditional graph implications): kind5/framed4/run4/run5/run6→rhyme; run6→miniecho; asc→grounded; dec→liftoff; cascade→grounded/neighbors/hetero/steps/con2c; waterfall→liftoff/neighbors/hetero/slopes; royal→neighbors/con2c/con3c. Recheck if affected families or rules change.
### Next proposed batch (not approved)
- Keep same-family Mini Echo→Rhyme, Base 9 0/1→Ternary 0/1, Even Spacing→Absolute Spacing, Deeply Grounded→Grounded, Maximum Liftoff→Liftoff, Repdigit Factor→Repdigit Factor (Any Length) implicit unless splitting their families; all implications verified. Do not add redundant edges without a purpose.
- Consecutive Numbers restructure remains deferred: con4c→con3c→con2c, con2→con2c, con3→con3c, con4→con4c, con2two→con2c. Consider conditional overlap for same partition (1011). If approved, con2c→neighbors would cover all other proposed consecutive-number→neighbors edges transitively; consider gameplay redundancy before adopting.
- Pairs: conditional cthreepair→threepair implemented in v19; ctwopair vs framedpair/threepair same-witness overlaps remain pending.

### Version 19 follow-up
Cascade and Waterfall moved to Monotone digits; Sequence (6)→Metronome (existing con3/con4 precedent), Four of a Kind→Contiguous Pair, conditional Contiguous Three Pair→Three Pair, Repunit→both Repdigit Factor variants implemented. Family suppression is not transitive with explicit rules: weaker family members may score when the stronger member is explicitly suppressed. Conditional edges are not included in the unconditional closure. Power of Two→Fibbinary and All-Number Hex remain unimplemented pending approval; both are recommended because a single set bit implies both representations (7 rolls each still score the target).
### New P2 proposals (not approved)
- Homogeneous→Repdigit Factor (Any Length): 45 qualifying, 40 still scoring the weaker variant after the existing short-factor suppression; closes the same family fallback as Repunit.
- Power of Three→Ternary 0/1: 13 qualifying, 6 still scoring target. Consider analogous Power of Five→Base 5 0/1 and Power of Seven→Base 7 0/1; verify before implementation. Consider suppressing Base 9 0/1 as well when co-earned, since family fallback is not transitive.
- Cascade/Waterfall→Scramble: 30/35 qualifying, 26/30 still scoring target. The whole monotone unit-step sequence is necessarily a scramble.
- Ascension→Deeply Grounded, Decay→Maximum Liftoff: 456/837 qualifying and scoring; consider covering both endpoint tiers to avoid fallback if accepted.

## On hold / rejected for now — may be reconsidered
Explicitly on hold (v19): Royal Flush (`royal`) → 4 Consecutive Numbers (Contains) (`con4c`), to preserve recognizable-pattern rewards; Perfect (`perfect`) → Harmonic Divisor (`harmonicdivisor`), different mathematical properties. Neither implemented.
Explicitly rejected: Deep Void (3) and Triple Nine → Contiguous Trips; Deep Void (4) and Quadruple Nine → Contiguous Quads. User considers familiar 000/999 patterns particularly exciting and prefers their independent rewards. Related zero/nine proposals below are deferred on the same rationale, not individually rejected:
- `void2` → `pair`, `cpair`
- `void3` → `pair`, `cpair`, `kind3`, `run3`, `hop2`
- `void4` → `pair`, `cpair`, `kind3`, `kind4`, `run3`, `run4`, `hop2`, `miniecho`, `rhyme`, `pocket`
- `void5` → `pair`, `cpair`, `kind3`, `kind4`, `kind5`, `run3`, `run4`, `run5`, `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`
- `eon` → `pair`, `cpair`, `kind3`, `kind4`, `kind5`, `run3`, `run4`, `run5`, `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`
- `nine2` → `pair`, `cpair`
- `nine3` → `pair`, `cpair`, `kind3`, `run3`, `hop2`
- `nine4` → `pair`, `cpair`, `kind3`, `kind4`, `run3`, `run4`, `hop2`, `miniecho`, `rhyme`, `pocket`
- `nine5` → `pair`, `cpair`, `kind3`, `kind4`, `kind5`, `run3`, `run4`, `run5`, `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`

## Priority 3 — optional design improvements
### High P3
- Juggler visualization: show the actual periodic siteswap throws/landings, with an animated juggling visualization if feasible; retain ball count and landing-beat evidence. Prioritize over other optional witness enhancements.
### Roll suspense idea (pending; not implemented)
- For Trash or higher, progressively reveal digits one by one while all remaining unrevealed digits continue scrambling. Treat leading zero positions as disappearing rather than showing zero: six scrambling digits become five, then four, etc. for shorter rolls, conveying the number's length through the reveal. Once the final digit is revealed, wait one second. Then reveal earned badges one by one from worst to best (Trash exception: show all badges together, not individually). Show final EP and roll rarity only at the end. Preserve the non-recording Test a number feature; exact animation timing and reduced-motion/skip behavior remain design decisions.
Only the incremental improvements beyond existing text/graphics are listed; do not recreate current evidence.
- Sequence graphs: Ascension/Decay rising/falling; Steps/Slopes horizontal segments; Mountain/Valley two slope colors and turning point; Mesa/Canyon entire plateau; Hills/Dunes/Rollercoaster alternating slopes.
- Inline signed differences: Cascade/Waterfall/Neighbor Chain (existing text), Turtle −1/0/+1, Even Spacing and Absolute Spacing; base staircases ±1. Scramble/Mini Scramble sorted representation with linked colors; Digit Symphony sorted differences alongside existing list; extreme endpoints min/max labels; Gap One/Neighbors difference.
- Arithmetic annotations on existing colored terms (reuse two alternating colors for long term sequences): Consecutive Numbers +1, Metronome difference, Crescendo ratio, Fibonacci Chain additions, Ladder/Down first and second differences; Balanced sums, Half Divisor quotient, Sum Pairs/Complement common sum; Polydivisible progressive prefixes; Digit Quine position-to-count mapping.
- Binary Rainbow eight patterns with counts/selectable matches; Pentomino link grid cells to bit positions.
- Mathematical witness enhancements: Prime factor count; Mersenne/Fermat defining formula; Wilson congruence; Reptend period and truncated reciprocal; prime chains linked transformations; Emirp linked reversal; prime factor exponents for Square-Free/Powerful, prime base/exponent for Prime Power, distinct factor colors for Semiprime/Sphenic, permitted factors for Humble/Rough, terminating reciprocal; divisor sum comparisons, Highly Composite prior record, Superabundant ratio/prior record, Practical criterion, Weird no divisor subset, Carmichael/Euler modular arithmetic; Smith linked digit sums, Digit Divisor each distinct nonzero digit/quotient, repdigit factor witness or shortest length, non-repdigit incompatible 2/5 powers. Compact notation for large witnesses.
- Color-link existing equations: perfect powers base/exponent, Ouroboros matching base/exponent, fixed-base exponent, sums/differences of powers, power anagrams digit occurrences; Fibonacci/Lucas neighbors/index, Catalan formula/index, Factorial index, Primorial factors, polygonal/polyhedral formulas/index; Pythagorean triangle and primitive coprimality, two representations for Twice Squared/Taxicab (existing text), Leyland terms.
- Digit transformation graphics: Automorphic/Trimorphic suffix, Digital Fossil square substring (already highlighted; link colors), Unearthed Fossil linked root, Narcissistic/Factorion/Disarium/Munchausen terms, Happy/persistence/Root Climber iteration steps (existing text), Reverse Divisible/Engineer linked reversal, Rotational direction, Kaprekar Fixed Point sorted digits, Kaprekar Number square partitions, Mirror Powers reversal/addition/power, Odd Reflection resulting digits. 
- Pure Hue min/max channels and Colorless matching channels visually; No Repeats distinct written letters; Long Name word boundaries; Average mean, Feather/Heavy threshold, Blackjack/Perfect Ten addition if not already present. Optional neutral decimal row for non-decimal properties; no global change.
- Rarity palette and plain text are not bugs; revisit only in coherent design work. Broader badge organization remains future design work.