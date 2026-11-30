# Pending evidence and scoring suggestions
Live backlog, plus explicitly labeled rejected/deferred ideas. Historical [implication review](RNGDLE-SUPERSESSION-REVIEW-2026-11-30.md) remains unchanged. Preserve uniform default, missing-vowel and base-palindrome presentation; no prime-permutation redesign.
## Next step — targeted visual regression and remaining scoring decisions
Test 1260 and 108135 for fang whitespace; 0 and 1 for Trimorphic under Idempotent; 999999 for individual covered badge disclosures; 0 for Named Color without RGB/lightness detail. Transcendant is roll-only, above 33,389,955 EP (100 rolls). Homogeneous→Even Spacing is conditional. Check both themes.
## Priority 2 — pending scoring decisions
Current family coverage, explicit transitive closure, and selected guaranteed co-earned suppressions have been removed from the historical proposed-edge list below. Sum of Powers and Power Anagrams are split by exponent divisibility; power-of-two base digit badges use directed implications (calculation version 17). Some historical suggestions are questionable; review before applying. Prefer direct same-witness implications; retain independent properties and exact-number exceptions. Recalculate all scores if rules change.
- `repunit` → `repdigitunlimited`
- `snake` → `pair`
- `kind4` → `cpair`
- `kind5` → `cpair`, `hop2`, `rhyme`, `pocket`
- `framed4` → `miniecho`, `rhyme`, `pocket`
- `run4` → `miniecho`, `rhyme`, `pocket`
- `run5` → `miniecho`, `rhyme`, `pocket`
- `run6` → `miniecho`, `rhyme`, `pocket`
- `asc` → `grounded`, `groundedextreme`, `hetero`
- `dec` → `liftoff`, `liftoffextreme`, `hetero`
- `seq6` → `metronome`
- `cascade` → `grounded`, `groundedextreme`, `neighbors`, `hetero`, `steps`, `scramble`, `con2c`
- `waterfall` → `liftoff`, `liftoffextreme`, `neighbors`, `hetero`, `slopes`, `scramble`
- `royal` → `neighbors`, `con2c`, `con3c`, `con4c`
- `con2` → `neighbors`
- `con2c` → `neighbors`
- `con3` → `neighbors`
- `con3c` → `neighbors`
- `con4` → `neighbors`
- `con4c` → `neighbors`
- `base2` → `fibbin`, `hexnums`
- `terminating` → `humble`
- `perfect` → `harmonicdivisor`
- `hcn` → `practical`
- `super` → `hcn`, `practical`
- `sqtwice` → `pyth`
- `con2two` → `neighbors`
Additional family restructuring proposals (not approved): Mirror Powers, repeated digits, pairs, base mirrors; use directed exponent divisibility or actual implications where appropriate. Test balance separately. Lower confidence: highly composite/practical, superabundant/highly composite, twice squared/Pythagorean, cross-representation implications. Keep independent by default.
### Next proposed batch (not approved)
Same-family overlaps checked exhaustively against current predicates and baked counts.
- Split Repeated digits into independent badges using existing explicit closure plus `kind5` → `run3` (guaranteed for at most six digits). Example 100010 earns Four of a Kind and Framed Triple independently; neither implies the other generally.
- Split Pairs into independent badges using existing edges plus `twopair` → `pair`; `threepair` → `twopair`; `ctwopair` → `twopair`, `cpair`; `cthreepair` → `ctwopair`, `framedpair`; `frameddouble` → `ctwopair`, `framedpair`. Contiguous Three Pair does not imply Three Pair (112211). Consider conditional same-witness suppression separately.
- Split Base Mirrors: `basepal7` → `basepal6` → `basepal5` → `basepal4` → `basepal3`; `baserep` → `basepal3`. Repdigit and 4+ base palindromes can score independently (21 qualifies for both).
- Split Consecutive Numbers: `con4c` → `con3c` → `con2c`; `con2` → `con2c`; `con3` → `con3c`; `con4` → `con4c`; `con2two` → `con2c`. Consider conditional overlaps where the same partition qualifies (e.g. 1011) before implementation.
- Mirror Powers: retain existing family or make a conditional rule for overlapping Mirror Power and Mirror Square (11 rolls); do not add an unconditional implication. No Mirror Cube overlap with these badges in current range.

## Rejected for now — may be reconsidered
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
Only the incremental improvements beyond existing text/graphics are listed; do not recreate current evidence.
- Sequence graphs: Ascension/Decay rising/falling; Steps/Slopes horizontal segments; Mountain/Valley two slope colors and turning point; Mesa/Canyon entire plateau; Hills/Dunes/Rollercoaster alternating slopes.
- Inline signed differences: Cascade/Waterfall/Neighbor Chain (existing text), Turtle −1/0/+1, Even Spacing and Absolute Spacing; base staircases ±1. Scramble/Mini Scramble sorted representation with linked colors; Digit Symphony sorted differences alongside existing list; extreme endpoints min/max labels; Gap One/Neighbors difference.
- Arithmetic annotations on existing colored terms (reuse two alternating colors for long term sequences): Consecutive Numbers +1, Metronome difference, Crescendo ratio, Fibonacci Chain additions, Ladder/Down first and second differences; Balanced sums, Half Divisor quotient, Sum Pairs/Complement common sum; Polydivisible progressive prefixes; Digit Quine position-to-count mapping; Juggler throw/landing diagram.
- Binary Rainbow eight patterns with counts/selectable matches; Pentomino link grid cells to bit positions.
- Mathematical witness enhancements: Prime factor count; Mersenne/Fermat defining formula; Wilson congruence; Reptend period and truncated reciprocal; prime chains linked transformations; Emirp linked reversal; prime factor exponents for Square-Free/Powerful, prime base/exponent for Prime Power, distinct factor colors for Semiprime/Sphenic, permitted factors for Humble/Rough, terminating reciprocal; divisor sum comparisons, Highly Composite prior record, Superabundant ratio/prior record, Practical criterion, Weird no divisor subset, Carmichael/Euler modular arithmetic; Smith linked digit sums, Digit Divisor each distinct nonzero digit/quotient, repdigit factor witness or shortest length, non-repdigit incompatible 2/5 powers. Compact notation for large witnesses.
- Color-link existing equations: perfect powers base/exponent, Ouroboros matching base/exponent, fixed-base exponent, sums/differences of powers, power anagrams digit occurrences; Fibonacci/Lucas neighbors/index, Catalan formula/index, Factorial index, Primorial factors, polygonal/polyhedral formulas/index; Pythagorean triangle and primitive coprimality, two representations for Twice Squared/Taxicab (existing text), Leyland terms.
- Digit transformation graphics: Automorphic/Trimorphic suffix, Digital Fossil square substring (already highlighted; link colors), Unearthed Fossil linked root, Narcissistic/Factorion/Disarium/Munchausen terms, Happy/persistence/Root Climber iteration steps (existing text), Reverse Divisible/Engineer linked reversal, Rotational direction, Kaprekar Fixed Point sorted digits, Kaprekar Number square partitions, Mirror Powers reversal/addition/power, Odd Reflection resulting digits. 
- Pure Hue min/max channels and Colorless matching channels visually; No Repeats distinct written letters; Long Name word boundaries; Average mean, Feather/Heavy threshold, Blackjack/Perfect Ten addition if not already present. Optional neutral decimal row for non-decimal properties; no global change.
- Rarity palette and plain text are not bugs; revisit only in coherent design work. Broader badge organization remains future design work.