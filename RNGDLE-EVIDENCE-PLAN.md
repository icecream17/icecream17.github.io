# Pending evidence and scoring suggestions

Live backlog only. Historical [implication review](RNGDLE-SUPERSESSION-REVIEW-2026-11-30.md) remains unchanged. Preserve uniform default, missing-vowel and base-palindrome presentation; no prime-permutation redesign.

## Next step — finish priority 1 refactor and contrast
- Almost Palindrome/Echo: make matching portion subdued relative to mismatch; verify contrast in both themes.
- Explicit color choices rather than inference from predicate evidence; structured representation rows; shared predicate/witness functions where duplicated; overlapping groups via separate rows or outlines. Preserve existing output and neutral failure behavior. No wholesale redesign.
- Browser and semantic witness validation: inspect representative rolls, especially long representations and repeated blocks. Automated index/HTML checks are not visual tests.
- General color convention: use the fewest colors that convey the property. Repeated blocks alternate two colors regardless of block length; mirrored halves use two colors rather than one per pair. Distinct-value colors only where the values themselves matter; heterogeneous digits can remain uniform. Apply this convention to future diagrams and linked equations, avoiding rainbow palettes for long sequences.
- Stop for a decision on priority 2 after the remaining refactor and contrast work.

## Priority 2 — pending scoring decisions
No new rules approved in this section. Current family coverage and explicit transitive closure have been removed from the historical proposed-edge list below. Some historical suggestions are questionable; review before applying. Prefer direct same-witness implications; retain independent properties and exact-number exceptions. Recalculate all scores if rules change.

- `el7` → `lucky7`
- `repunit` → `pal`, `strobo`, `repdigitunlimited`
- `echo` → `balanced`
- `gapone` → `neighbors`
- `neighborchain` → `alternator`, `turtle`
- `homog` → `pair`, `cpair`, `pal`, `steps`, `slopes`, `turtle`
- `firefly` → `duality`, `pair`, `kind3`
- `zipper` → `duality`
- `snake` → `pair`
- `kind4` → `cpair`
- `kind5` → `cpair`, `hop2`, `hop3`, `rhyme`, `pocket`
- `framed3` → `hop2`
- `framed4` → `hop2`, `miniecho`, `rhyme`, `pocket`
- `run3` → `hop2`
- `run4` → `hop2`, `miniecho`, `rhyme`, `pocket`
- `run5` → `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`
- `run6` → `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`
- `fullhouse` → `pair`, `twopair`, `kind3`
- `cfullhouse` → `pair`, `cpair`, `twopair`, `ctwopair`, `kind3`, `run3`, `hop2`
- `miniecho` → `hop2`
- `bookends` → `rhyme`
- `mirrorbook` → `pair`
- `pairedbook` → `pair`, `cpair`, `twopair`
- `asc` → `grounded`, `groundedextreme`, `hetero`
- `dec` → `liftoff`, `liftoffextreme`, `hetero`
- `seq3` → `neighbors`, `miniscr`
- `seq4` → `neighbors`, `miniscr`
- `straight` → `neighbors`, `miniscr`
- `seq6` → `alternator`, `neighbors`, `neighborchain`, `hetero`, `evensp`, `evenabs`, `turtle`, `scramble`, `miniscr`, `metronome`
- `cascade` → `alternator`, `grounded`, `groundedextreme`, `neighbors`, `neighborchain`, `hetero`, `steps`, `turtle`, `scramble`, `con2c`
- `waterfall` → `alternator`, `liftoff`, `liftoffextreme`, `neighbors`, `neighborchain`, `hetero`, `slopes`, `turtle`, `scramble`
- `royal` → `neighbors`, `miniscr`, `con2c`, `con3c`, `con4c`
- `scramble` → `neighbors`, `hetero`
- `miniscr` → `neighbors`
- `con2` → `neighbors`
- `con2c` → `neighbors`
- `con3` → `neighbors`, `metronome`
- `con3c` → `neighbors`
- `con4` → `neighbors`, `metronome`
- `con4c` → `neighbors`
- `void2` → `pair`, `cpair`
- `void3` → `pair`, `cpair`, `kind3`, `run3`, `hop2`
- `void4` → `pair`, `cpair`, `kind3`, `kind4`, `run3`, `run4`, `hop2`, `miniecho`, `rhyme`, `pocket`
- `void5` → `pair`, `cpair`, `kind3`, `kind4`, `kind5`, `run3`, `run4`, `run5`, `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`
- `eon` → `pair`, `cpair`, `kind3`, `kind4`, `kind5`, `run3`, `run4`, `run5`, `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`
- `nine2` → `pair`, `cpair`
- `nine3` → `pair`, `cpair`, `kind3`, `run3`, `hop2`
- `nine4` → `pair`, `cpair`, `kind3`, `kind4`, `run3`, `run4`, `hop2`, `miniecho`, `rhyme`, `pocket`
- `nine5` → `pair`, `cpair`, `kind3`, `kind4`, `kind5`, `run3`, `run4`, `run5`, `hop2`, `hop3`, `miniecho`, `rhyme`, `pocket`
- `base2` → `fibbin`, `hexnums`
- `taxi` → `cubesum`
- `terminating` → `humble`
- `ppower` → `powerful`
- `sphenic` → `sqfree`
- `perfect` → `harmonicdivisor`
- `oddone` → `duality`
- `twotriples` → `pair`, `twopair`, `kind3`, `fullhouse`
- `hcn` → `practical`
- `super` → `hcn`, `practical`
- `weird` → `abundant`
- `sqtwice` → `pyth`
- `multilingual` → `hexalpha`
- `ctwotriples` → `kind3`, `run3`, `fullhouse`, `cfullhouse`, `hop2`
- `con2two` → `neighbors`
- `dodecahedral` → `tetra`
- `zuckerman` → `digdiv`
- `unearthedfossil` → `pow2`
- `powersum6` → `cubesum`
- `powersum9` → `cubesum`
- `powersum12` → `cubesum`
- `powersum15` → `cubesum`
- `powersum18` → `cubesum`

Additional family restructuring proposals (not approved): Power Anagrams, Sum of Powers, Mirror Powers, power-of-two base digits, repeated digits, pairs, base mirrors; use directed exponent divisibility or actual implications where appropriate. Test balance separately. Lower confidence: highly composite/practical, superabundant/highly composite, twice squared/Pythagorean, cross-representation implications. Keep independent by default.

## Priority 3 — optional design improvements
Only the incremental improvements beyond existing text/graphics are listed; do not recreate current evidence.
- Sequence graphs: Ascension/Decay rising/falling; Steps/Slopes horizontal segments; Mountain/Valley two slope colors and turning point; Mesa/Canyon entire plateau; Hills/Dunes/Rollercoaster alternating slopes.
- Inline signed differences: Cascade/Waterfall/Neighbor Chain (existing text), Turtle −1/0/+1, Even Spacing and Absolute Spacing; base staircases ±1. Scramble/Mini Scramble sorted representation with linked colors; Digit Symphony sorted differences alongside existing list; extreme endpoints min/max labels; Gap One/Neighbors difference.
- Arithmetic annotations on existing colored terms (reuse two alternating colors for long term sequences): Consecutive Numbers +1, Metronome difference, Crescendo ratio, Fibonacci Chain additions, Ladder/Down first and second differences; Balanced sums, Half Divisor quotient, Sum Pairs/Complement common sum; Polydivisible progressive prefixes; Digit Quine position-to-count mapping; Juggler throw/landing diagram.
- Binary Rainbow eight patterns with counts/selectable matches; Pentomino link grid cells to bit positions.
- Mathematical witness enhancements: Prime factor count; Mersenne/Fermat defining formula; Wilson congruence; Reptend period and truncated reciprocal; prime chains linked transformations; Emirp linked reversal; prime factor exponents for Square-Free/Powerful, prime base/exponent for Prime Power, distinct factor colors for Semiprime/Sphenic, permitted factors for Humble/Rough, terminating reciprocal; divisor sum comparisons, Highly Composite prior record, Superabundant ratio/prior record, Practical criterion, Weird no divisor subset, Carmichael/Euler modular arithmetic; Smith linked digit sums, Digit Divisor each distinct nonzero digit/quotient, repdigit factor witness or shortest length, non-repdigit incompatible 2/5 powers. Compact notation for large witnesses.
- Color-link existing equations: perfect powers base/exponent, Ouroboros matching base/exponent, fixed-base exponent, sums/differences of powers, power anagrams digit occurrences; Fibonacci/Lucas neighbors/index, Catalan formula/index, Factorial index, Primorial factors, polygonal/polyhedral formulas/index; Pythagorean triangle and primitive coprimality, two representations for Twice Squared/Taxicab (existing text), Leyland terms.
- Digit transformation graphics: Automorphic/Trimorphic suffix, Digital Fossil square substring (already highlighted; link colors), Unearthed Fossil linked root, Narcissistic/Factorion/Disarium/Munchausen terms, Happy/persistence/Root Climber iteration steps (existing text), Reverse Divisible/Engineer linked reversal, Rotational direction, Kaprekar Fixed Point sorted digits, Kaprekar Number square partitions, Mirror Powers reversal/addition/power, Odd Reflection resulting digits. 
- Named Color actual CSS name; Pure Hue min/max channels and Colorless matching channels visually; No Repeats distinct written letters; Long Name word boundaries; Average mean, Feather/Heavy threshold, Blackjack/Perfect Ten addition if not already present. Optional neutral decimal row for non-decimal properties; no global change.
- Rarity palette and plain text are not bugs; revisit only in coherent design work. Badge organization and supersession visualization remain future design work.
