# Evidence and supersession plan

## Priority 1 — infrastructure and clear color fixes
- Preserve existing working witnesses, details, swatches, byte rows, ternary colors, and diagrams. Keep uniform decimal highlighting for badges without a better digit witness.
- Separate evidence groups from rendering; allow explicit group color choices and representation rows. Distinguish absent witness logic (uniform default) from failed explicit witness (neutral, diagnostic).
- Alternator: parity colors. Almost palindrome/echo: subdued matching portion and contrasting mismatched pair. Repeated blocks and mirrored positions: matching colors. Framed runs: include frames. Odd One Out: majority and exception. Base 0/1, binary palindrome, binary echo, fibbinary, hex palindrome: simple semantic colors. Preserve existing Meaningful Bytes.
- Supersession: compute transitive closure of explicit directed rules, validate cycles. Do not activate new scoring rules yet; preserve current scores.

## Priority 2 — review before scoring changes
Use RNGDLE-SUPERSESSION-REVIEW-2026-11-30.md as candidate ledger, not an approved rule set. Prefer direct same-witness relationships: divisibility 9→3, nested prime types, hexagonal→triangular, repeated runs→shorter repetitions, nested substring references. Remove redundant transitive edges when applying. Review cross-family effects and test all rolls, including historical score compatibility. Keep discoveries independent of EP.
More debatable: sequence→endpoint/neighbor/parity, zero/nine runs→many generic patterns, repunit→other representations, prime power→powerful, terminating→humble, perfect→harmonic divisor. Lowest confidence: highly composite→practical, superabundant→highly composite/practical, twice squared→Pythagorean, power of two→fibbinary/hex numbers (range-dependent or independent witnesses). Keep independent by default pending review. Existing family changes require separate balance decision.

## Priority 3 — optional design work
Annotations, graphs, equations with linked colors, arithmetic witnesses, RGB channel explanations, named CSS color names, written number evidence and more elaborate diagrams. Audit existing details before adding anything. No prime-permutation redesign. Keep existing missing-vowel details and base-palindrome rows. Rarity palette and plain-text details are not bugs; reconsider only as part of a coherent design. Do not force neutral decimal highlighting everywhere.

## Implementation status — 2026-11-30
- Evidence grouping and transitive closure implemented; multicolor audit preserves single-color predicate substring witnesses. Repetition, framing, mirrored and repeated-block colors refined. Exhaustive decimal evidence check over all rolls and earned badges found zero empty or out-of-range groups. Browser and representation-row visual testing remain outstanding.
- Approved high/fairly-high rules applied: 31 direct edges, exhaustively validated; perfect-power edges reduced transitively. All million scores recomputed; cutoffs 3560, 12498, 24117, 48717, 89524, 361948; cache version 11. Remaining debatable rules not activated.
- Structured representation-row renderer, optional annotations and richer design work remain future tasks.
