# RNGdle+ supersession decision review — 2026-11-30

Source HTML blob `b41604d28dc500e2a313f5d814486cc8c9e0bac3`. All 495 badges, all one million rolls; includes exact-number relationships for completeness, but keeps them outside new supersession policy. Every directed implication receives a decision. This is a proposal, not a scoring change.

- Keep: 2482
- Covered: 322
- Supersede: 256

## Proposed new directed rules

- **Divisible by Nine** (`div9`) → Divisible by Three (`div3`)
- **Nitrogen (7)** (`el7`) → Lucky Seven (`lucky7`)
- **Repunit** (`repunit`) → Palindrome (`pal`), Strobogrammatic (`strobo`), Repdigit Factor (Any Length) (`repdigitunlimited`)
- **Echo** (`echo`) → Balanced (`balanced`)
- **Gap One** (`gapone`) → Neighbors (`neighbors`)
- **Neighbor Chain** (`neighborchain`) → Alternator (`alternator`), Turtle (`turtle`)
- **Homogeneous** (`homog`) → Pair (`pair`), Contiguous Pair (`cpair`), Palindrome (`pal`), Steps (`steps`), Slopes (`slopes`), Turtle (`turtle`)
- **Firefly** (`firefly`) → Duality (`duality`), Pair (`pair`), Three of a Kind (`kind3`)
- **Zipper** (`zipper`) → Duality (`duality`)
- **Snake Eyes** (`snake`) → Pair (`pair`)
- **Three of a Kind** (`kind3`) → Pair (`pair`)
- **Four of a Kind** (`kind4`) → Pair (`pair`), Contiguous Pair (`cpair`)
- **Five of a Kind** (`kind5`) → Pair (`pair`), Contiguous Pair (`cpair`), Hopscotch (`hop2`), Double Hop (`hop3`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Framed Triple** (`framed3`) → Pair (`pair`), Contiguous Pair (`cpair`), Hopscotch (`hop2`)
- **Framed Quad** (`framed4`) → Pair (`pair`), Contiguous Pair (`cpair`), Hopscotch (`hop2`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Contiguous Trips** (`run3`) → Pair (`pair`), Contiguous Pair (`cpair`), Hopscotch (`hop2`)
- **Contiguous Quads** (`run4`) → Pair (`pair`), Contiguous Pair (`cpair`), Hopscotch (`hop2`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Contiguous Fives** (`run5`) → Pair (`pair`), Contiguous Pair (`cpair`), Hopscotch (`hop2`), Double Hop (`hop3`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Contiguous Sixes** (`run6`) → Pair (`pair`), Contiguous Pair (`cpair`), Hopscotch (`hop2`), Double Hop (`hop3`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Full House** (`fullhouse`) → Pair (`pair`), Two Pair (`twopair`), Three of a Kind (`kind3`)
- **Contiguous Full House** (`cfullhouse`) → Pair (`pair`), Contiguous Pair (`cpair`), Two Pair (`twopair`), Contiguous Two Pair (`ctwopair`), Three of a Kind (`kind3`), Contiguous Trips (`run3`), Hopscotch (`hop2`)
- **Mini Echo** (`miniecho`) → Hopscotch (`hop2`)
- **Bookends** (`bookends`) → Rhyme (`rhyme`)
- **Mirror Bookends** (`mirrorbook`) → Pair (`pair`)
- **Paired Bookends** (`pairedbook`) → Pair (`pair`), Contiguous Pair (`cpair`), Two Pair (`twopair`)
- **Ascension** (`asc`) → Grounded (`grounded`), Deeply Grounded (`groundedextreme`), Heterogeneous (`hetero`)
- **Decay** (`dec`) → Liftoff (`liftoff`), Maximum Liftoff (`liftoffextreme`), Heterogeneous (`hetero`)
- **Sequence (3)** (`seq3`) → Neighbors (`neighbors`), Mini Scramble (`miniscr`)
- **Sequence (4)** (`seq4`) → Neighbors (`neighbors`), Mini Scramble (`miniscr`)
- **Straight** (`straight`) → Neighbors (`neighbors`), Mini Scramble (`miniscr`)
- **Sequence (6)** (`seq6`) → Alternator (`alternator`), Neighbors (`neighbors`), Neighbor Chain (`neighborchain`), Heterogeneous (`hetero`), Even Spacing (`evensp`), Even Spacing (Absolute) (`evenabs`), Turtle (`turtle`), Scramble (`scramble`), Mini Scramble (`miniscr`), Metronome (`metronome`)
- **Cascade** (`cascade`) → Alternator (`alternator`), Grounded (`grounded`), Deeply Grounded (`groundedextreme`), Neighbors (`neighbors`), Neighbor Chain (`neighborchain`), Heterogeneous (`hetero`), Steps (`steps`), Turtle (`turtle`), Scramble (`scramble`), 2 Consecutive Numbers (Contains) (`con2c`)
- **Waterfall** (`waterfall`) → Alternator (`alternator`), Liftoff (`liftoff`), Maximum Liftoff (`liftoffextreme`), Neighbors (`neighbors`), Neighbor Chain (`neighborchain`), Heterogeneous (`hetero`), Slopes (`slopes`), Turtle (`turtle`), Scramble (`scramble`)
- **Royal Flush** (`royal`) → Neighbors (`neighbors`), Mini Scramble (`miniscr`), 2 Consecutive Numbers (Contains) (`con2c`), 3 Consecutive Numbers (Contains) (`con3c`), 4 Consecutive Numbers (Contains) (`con4c`)
- **Scramble** (`scramble`) → Neighbors (`neighbors`), Heterogeneous (`hetero`)
- **Mini Scramble** (`miniscr`) → Neighbors (`neighbors`)
- **2 Consecutive Numbers** (`con2`) → Neighbors (`neighbors`)
- **2 Consecutive Numbers (Contains)** (`con2c`) → Neighbors (`neighbors`)
- **3 Consecutive Numbers** (`con3`) → Neighbors (`neighbors`), Metronome (`metronome`)
- **3 Consecutive Numbers (Contains)** (`con3c`) → Neighbors (`neighbors`)
- **4 Consecutive Numbers** (`con4`) → Neighbors (`neighbors`), Metronome (`metronome`)
- **4 Consecutive Numbers (Contains)** (`con4c`) → Neighbors (`neighbors`)
- **Deep Void** (`void2`) → Pair (`pair`), Contiguous Pair (`cpair`)
- **Deep Void (3)** (`void3`) → Pair (`pair`), Contiguous Pair (`cpair`), Three of a Kind (`kind3`), Contiguous Trips (`run3`), Hopscotch (`hop2`)
- **Deep Void (4)** (`void4`) → Pair (`pair`), Contiguous Pair (`cpair`), Three of a Kind (`kind3`), Four of a Kind (`kind4`), Contiguous Trips (`run3`), Contiguous Quads (`run4`), Hopscotch (`hop2`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Deep Void (5)** (`void5`) → Pair (`pair`), Contiguous Pair (`cpair`), Three of a Kind (`kind3`), Four of a Kind (`kind4`), Five of a Kind (`kind5`), Contiguous Trips (`run3`), Contiguous Quads (`run4`), Contiguous Fives (`run5`), Hopscotch (`hop2`), Double Hop (`hop3`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Eon** (`eon`) → Pair (`pair`), Contiguous Pair (`cpair`), Three of a Kind (`kind3`), Four of a Kind (`kind4`), Five of a Kind (`kind5`), Contiguous Trips (`run3`), Contiguous Quads (`run4`), Contiguous Fives (`run5`), Hopscotch (`hop2`), Double Hop (`hop3`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Double Nine** (`nine2`) → Pair (`pair`), Contiguous Pair (`cpair`)
- **Triple Nine** (`nine3`) → Pair (`pair`), Contiguous Pair (`cpair`), Three of a Kind (`kind3`), Contiguous Trips (`run3`), Hopscotch (`hop2`)
- **Quad Nine** (`nine4`) → Pair (`pair`), Contiguous Pair (`cpair`), Three of a Kind (`kind3`), Four of a Kind (`kind4`), Contiguous Trips (`run3`), Contiguous Quads (`run4`), Hopscotch (`hop2`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Quint Nine** (`nine5`) → Pair (`pair`), Contiguous Pair (`cpair`), Three of a Kind (`kind3`), Four of a Kind (`kind4`), Five of a Kind (`kind5`), Contiguous Trips (`run3`), Contiguous Quads (`run4`), Contiguous Fives (`run5`), Hopscotch (`hop2`), Double Hop (`hop3`), Mini Echo (`miniecho`), Rhyme (`rhyme`), Pocket Mirror (`pocket`)
- **Botanist** (`bot`) → Meaning of Life (`mean`)
- **Hello** (`hello`) → Hell (`hell`)
- **Funny Numbers** (`funny2`) → Nice (`nice`), Botanist (`bot`), Meaning of Life (`mean`)
- **Power of Two** (`base2`) → Fibbinary (`fibbin`), All-Number Hex (`hexnums`)
- **Hexagonal** (`hexa`) → Triangular (`tri`)
- **Taxicab** (`taxi`) → Sum of Cubes (`cubesum`)
- **Twin Prime** (`twin`) → Prime Number (`prime`)
- **Cousin Prime** (`cousin`) → Prime Number (`prime`)
- **Sexy Prime** (`sexy`) → Prime Number (`prime`)
- **Safe Prime** (`safe`) → Prime Number (`prime`)
- **Sophie Germain Prime** (`sophie`) → Prime Number (`prime`)
- **Cunningham Chain (3)** (`cunn3`) → Prime Number (`prime`)
- **Cunningham Chain (4)** (`cunn4`) → Prime Number (`prime`)
- **Emirp** (`emirp`) → Prime Number (`prime`)
- **Palindromic Prime** (`palprime`) → Palindrome (`pal`), Prime Number (`prime`)
- **Full Reptend Prime** (`reptend`) → Prime Number (`prime`)
- **Terminating Decimal** (`terminating`) → Humble Number (`humble`)
- **Prime Power** (`ppower`) → Powerful Number (`powerful`)
- **Sphenic** (`sphenic`) → Square-Free (`sqfree`)
- **Perfect Number** (`perfect`) → Harmonic Divisor Number (`harmonicdivisor`)
- **Odd One Out** (`oddone`) → Duality (`duality`)
- **Two Triples** (`twotriples`) → Pair (`pair`), Two Pair (`twopair`), Three of a Kind (`kind3`), Full House (`fullhouse`)
- **Highly Composite** (`hcn`) → Practical Number (`practical`)
- **Superabundant** (`super`) → Highly Composite (`hcn`), Practical Number (`practical`)
- **Weird Number** (`weird`) → Abundant (`abundant`)
- **Twice Squared** (`sqtwice`) → Pythagorean (`pyth`)
- **Multilingual** (`multilingual`) → All-Letter Hex (`hexalpha`)
- **Two Contiguous Triples** (`ctwotriples`) → Three of a Kind (`kind3`), Contiguous Trips (`run3`), Full House (`fullhouse`), Contiguous Full House (`cfullhouse`), Hopscotch (`hop2`)
- **Two-Digit Consecutive Numbers** (`con2two`) → Neighbors (`neighbors`)
- **Dodecahedral Number** (`dodecahedral`) → Tetrahedral (`tetra`)
- **Zuckerman Number** (`zuckerman`) → Digit Divisor (`digdiv`)
- **Unearthed Fossil** (`unearthedfossil`) → 2nd Power (`pow2`)
- **Sum of 6th Powers** (`powersum6`) → Sum of Cubes (`cubesum`)
- **Sum of 9th Powers** (`powersum9`) → Sum of Cubes (`cubesum`)
- **Sum of 12th Powers** (`powersum12`) → Sum of Cubes (`cubesum`)
- **Sum of 15th Powers** (`powersum15`) → Sum of Cubes (`cubesum`)
- **Sum of 18th Powers** (`powersum18`) → Sum of Cubes (`cubesum`)

## Full decision ledger

### Single Digit (`len1`)

| Implied badge | Decision | Reason |
|---|---|---|
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Spy Number (`spy`) | Keep | Small-set implication or independent property; no automatic suppression |
| Palindrome (`pal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Narcissistic (`narc`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dark Mode (`darkmode`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (`repdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Zero (`dig0`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Nine (`div9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Eleven (`div11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dozen (`div12`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Baker’s Dozen (`div13`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 4 (`digitsdiv4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ghost (`ghost`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Soul (`binary`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Strobogrammatic (`strobo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Clean (`clean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2nd Power (`pow2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 3rd Power (`pow3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 4th Power (`pow4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 5th Power (`pow5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 6th Power (`pow6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 7th Power (`pow7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 8th Power (`pow8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 9th Power (`pow9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 10th Power (`pow10`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 11th Power (`pow11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 12th Power (`pow12`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 13th Power (`pow13`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 14th Power (`pow14`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 15th Power (`pow15`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 16th Power (`pow16`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 17th Power (`pow17`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 18th Power (`pow18`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 19th Power (`pow19`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Number (`fib`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Triangular (`tri`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pronic Number (`pronic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pentagonal (`penta`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hexagonal (`hexa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Tetrahedral (`tetra`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Automorphic (`auto`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cubic Digits (`cubedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Colorless (`colorless`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Named Color (`namedcolor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ternary 0/1 (`tern01`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 0/1 (`base01_4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 5 0/1 (`base01_5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 6 0/1 (`base01_6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 7 0/1 (`base01_7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 8 0/1 (`base01_8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 9 0/1 (`base01_9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 16 0/1 (`base01_16`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| No Repeats (`norepeats`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### One (`dig1`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Soul (`binary`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repunit (`repunit`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Strobogrammatic (`strobo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2nd Power (`pow2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 3rd Power (`pow3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 4th Power (`pow4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 5th Power (`pow5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 6th Power (`pow6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 7th Power (`pow7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 8th Power (`pow8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 9th Power (`pow9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 10th Power (`pow10`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 11th Power (`pow11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 12th Power (`pow12`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 13th Power (`pow13`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 14th Power (`pow14`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 15th Power (`pow15`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 16th Power (`pow16`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 17th Power (`pow17`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 18th Power (`pow18`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 19th Power (`pow19`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ouroboros (`ouro`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Two (`base2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Three (`base3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Five (`base5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Seven (`base7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Ten (`base10`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Number (`fib`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucas Number (`lucas`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Catalan Number (`catalan`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Factorial (`factorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Primorial (`primorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Triangular (`tri`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pentagonal (`penta`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hexagonal (`hexa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Tetrahedral (`tetra`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Factorion (`factorion`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Automorphic (`auto`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Happy Number (`happy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Terminating Decimal (`terminating`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cubic Digits (`cubedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Product (`sqprod`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Highly Composite (`hcn`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Superabundant (`super`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Totient Square (`totsq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Powerful Number (`powerful`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Roman Mirror (`romanmirror`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Star Number (`starnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Subfactorial (`subfactorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Partition Number (`partitionnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ternary 0/1 (`tern01`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 0/1 (`base01_4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 5 0/1 (`base01_5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 6 0/1 (`base01_6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 7 0/1 (`base01_7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 8 0/1 (`base01_8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 9 0/1 (`base01_9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 16 0/1 (`base01_16`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| No Repeats (`norepeats`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Two (`dig2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Two (`base2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Number (`fib`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucas Number (`lucas`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Catalan Number (`catalan`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Factorial (`factorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Primorial (`primorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pronic Number (`pronic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Factorion (`factorion`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Number (`prime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sophie Germain Prime (`sophie`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cunningham Chain (3) (`cunn3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cunningham Chain (4) (`cunn4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindromic Prime (`palprime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Terminating Decimal (`terminating`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sum of Cubes (`cubesum`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Highly Composite (`hcn`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Superabundant (`super`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Totient Square (`totsq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Roman Mirror (`romanmirror`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Sum (`primesum`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Subfactorial (`subfactorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Partition Number (`partitionnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mirror Square (`mirrorsquare`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Primary Pseudoperfect (`primarypseudo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| No Repeats (`norepeats`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Three (`dig3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Three (`base3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Number (`fib`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucas Number (`lucas`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Triangular (`tri`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Number (`prime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mersenne Prime (`mersenne`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fermat Prime (`fermat`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twin Prime (`twin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cousin Prime (`cousin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sophie Germain Prime (`sophie`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindromic Prime (`palprime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Roman Mirror (`romanmirror`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Partition Number (`partitionnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ternary 0/1 (`tern01`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Echo (`binecho`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Four (`dig4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 4 (`digitsdiv4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2nd Power (`pow2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ouroboros (`ouro`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Two (`base2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucas Number (`lucas`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Tetrahedral (`tetra`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Smith Number (`smith`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twin Sandwich (`twinsand`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Terminating Decimal (`terminating`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Power (`ppower`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Product (`sqprod`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Highly Composite (`hcn`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Superabundant (`super`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Powerful Number (`powerful`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mirror Cube (`mirrorcube`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 3 Palindrome (`palbase3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ternary 0/1 (`tern01`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 0/1 (`base01_4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| No Repeats (`norepeats`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Five (`dig5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Boron (5) (`el5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semi-Clean (`semiclean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Five (`base5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Number (`fib`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Catalan Number (`catalan`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pentagonal (`penta`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Automorphic (`auto`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Number (`prime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fermat Prime (`fermat`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Wilson Prime (`wilson`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twin Prime (`twin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sexy Prime (`sexy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Safe Prime (`safe`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sophie Germain Prime (`sophie`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cunningham Chain (3) (`cunn3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cunningham Chain (4) (`cunn4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindromic Prime (`palprime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Terminating Decimal (`terminating`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Primitive Pythagorean (`primitivepyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Totient Square (`totsq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Roman Mirror (`romanmirror`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Sum (`primesum`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Partition Number (`partitionnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 Palindrome (`palbase4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 0/1 (`base01_4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 5 0/1 (`base01_5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| No Repeats (`norepeats`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Six (`dig6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Factorial (`factorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Primorial (`primorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Triangular (`tri`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pronic Number (`pronic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hexagonal (`hexa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Automorphic (`auto`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twin Sandwich (`twinsand`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Perfect Number (`perfect`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Highly Composite (`hcn`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Superabundant (`super`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Octahedral Number (`octahedral`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harmonic Divisor Number (`harmonicdivisor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Primary Pseudoperfect (`primarypseudo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 5 Palindrome (`palbase5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 5 0/1 (`base01_5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 6 0/1 (`base01_6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| No Repeats (`norepeats`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Seven (`dig7`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Seven (`base7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucas Number (`lucas`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Happy Number (`happy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Number (`prime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mersenne Prime (`mersenne`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twin Prime (`twin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cousin Prime (`cousin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sexy Prime (`sexy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Safe Prime (`safe`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindromic Prime (`palprime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Full Reptend Prime (`reptend`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Difference of Like Powers (`powerdifference`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Four Squares (`foursq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Partition Number (`partitionnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 6 Palindrome (`palbase6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 6 0/1 (`base01_6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 7 0/1 (`base01_7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Echo (`binecho`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Eight (`dig8`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 4 (`digitsdiv4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Oxygen (8) (`el8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Strobogrammatic (`strobo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 3rd Power (`pow3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Two (`base2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Number (`fib`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Terminating Decimal (`terminating`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Power (`ppower`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cubic Digits (`cubedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Totient Square (`totsq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Powerful Number (`powerful`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mirror Square (`mirrorsquare`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mirror Power (`mirrorpower`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 3 Palindrome (`palbase3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 7 Palindrome (`palbase7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 7 0/1 (`base01_7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 8 0/1 (`base01_8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| No Repeats (`norepeats`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Nine (`dig9`)

| Implied badge | Decision | Reason |
|---|---|---|
| Single Digit (`len1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Nine (`div9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fluorine (9) (`el9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Spy Number (`spy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2nd Power (`pow2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Power of Three (`base3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Narcissistic (`narc`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Power (`ppower`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Product (`sqprod`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sum of Cubes (`cubesum`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Powerful Number (`powerful`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Identity (`doubleidentity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Kaprekar Number (`kaprekarnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Subfactorial (`subfactorial`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 8 Palindrome (`palbase8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ternary 0/1 (`tern01`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 8 0/1 (`base01_8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 9 0/1 (`base01_9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Colossal (`colossal`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### Maximum (`maximum`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Colossal (`colossal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Nine (`div9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Eleven (`div11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Baker’s Dozen (`div13`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heavy (`heavy`) | Covered | Existing series |
| Heavier (`heavier`) | Covered | Existing series |
| Heaviest (`heaviest`) | Covered | Existing series |
| Balanced (`balanced`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Echo (`echo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Homogeneous (`homog`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Three of a Kind (`kind3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Four of a Kind (`kind4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Five of a Kind (`kind5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Trips (`run3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Quads (`run4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Fives (`run5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Sixes (`run6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Hop (`hop3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mini Echo (`miniecho`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Rhyme (`rhyme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Bookends (`bookends`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mirror Bookends (`mirrorbook`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pocket Mirror (`pocket`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Steps (`steps`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Slopes (`slopes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (`evensp`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (Absolute) (`evenabs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Turtle (`turtle`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Nine (`nine2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Triple Nine (`nine3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Quad Nine (`nine4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Quint Nine (`nine5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sum Pairs (`sumpairs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ladder (`ladder`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ladder Down (`ladderdown`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Product (`sqprod`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Difference of Like Powers (`powerdifference`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Four Squares (`foursq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Light Mode (`lightmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Colorless (`colorless`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Named Color (`namedcolor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trimorphic Number (`trimorphic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Kaprekar Number (`kaprekarnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Divisible by Nine (`div9`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Supersede | Selected same-witness or mathematical specialization |

### Dozen (`div12`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |

### Every Digit Divisible by 3 (`digitsdiv3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |

### Every Digit Divisible by 4 (`digitsdiv4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |

### Nitrogen (7) (`el7`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Supersede | Selected same-witness or mathematical specialization |

### High Roller (`highroller`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |

### Binary Soul (`binary`)

| Implied badge | Decision | Reason |
|---|---|---|
| Low Ball (`lowball`) | Keep | Independent property or incidental implication; retain separate EP |
| Feather (`feather`) | Keep | Independent property or incidental implication; retain separate EP |
| Cubic Digits (`cubedig`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Digits (`sqdig`) | Keep | Independent property or incidental implication; retain separate EP |
| Dark Mode (`darkmode`) | Keep | Independent property or incidental implication; retain separate EP |

### Repunit (`repunit`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Low Ball (`lowball`) | Keep | Small-set implication or independent property; no automatic suppression |
| Binary Soul (`binary`) | Covered | Existing series |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Palindrome (`pal`) | Supersede | Selected same-witness or mathematical specialization |
| Strobogrammatic (`strobo`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Cubic Digits (`cubedig`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square Digits (`sqdig`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square Product (`sqprod`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dark Mode (`darkmode`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Supersede | Selected same-witness or mathematical specialization |
| Repdigit Factor (`repdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Blackjack (`blackjack`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |

### Perfect Ten (`tenner`)

| Implied badge | Decision | Reason |
|---|---|---|
| Feather (`feather`) | Keep | Independent property or incidental implication; retain separate EP |

### Heavy (`heavy`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Heavier (`heavier`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| High Roller (`highroller`) | Keep | Independent property or incidental implication; retain separate EP |
| Heavy (`heavy`) | Covered | Existing series |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |

### Heaviest (`heaviest`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Colossal (`colossal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Maximum (`maximum`) | Covered | Existing series |
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Lucky Seven (Divisible) (`div7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Nine (`div9`) | Keep | Small-set implication or independent property; no automatic suppression |
| Eleven (`div11`) | Keep | Small-set implication or independent property; no automatic suppression |
| Baker’s Dozen (`div13`) | Keep | Small-set implication or independent property; no automatic suppression |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| High Roller (`highroller`) | Keep | Small-set implication or independent property; no automatic suppression |
| Flush (`flush`) | Keep | Small-set implication or independent property; no automatic suppression |
| Heavy (`heavy`) | Covered | Existing series |
| Heavier (`heavier`) | Covered | Existing series |
| Balanced (`balanced`) | Keep | Small-set implication or independent property; no automatic suppression |
| Echo (`echo`) | Keep | Small-set implication or independent property; no automatic suppression |
| Homogeneous (`homog`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Three of a Kind (`kind3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Four of a Kind (`kind4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Five of a Kind (`kind5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Trips (`run3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Quads (`run4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Fives (`run5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Sixes (`run6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Double Hop (`hop3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mini Echo (`miniecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Rhyme (`rhyme`) | Keep | Small-set implication or independent property; no automatic suppression |
| Bookends (`bookends`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mirror Bookends (`mirrorbook`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pocket Mirror (`pocket`) | Keep | Small-set implication or independent property; no automatic suppression |
| Palindrome (`pal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Steps (`steps`) | Keep | Small-set implication or independent property; no automatic suppression |
| Slopes (`slopes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even Spacing (`evensp`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even Spacing (Absolute) (`evenabs`) | Keep | Small-set implication or independent property; no automatic suppression |
| Turtle (`turtle`) | Keep | Small-set implication or independent property; no automatic suppression |
| Double Nine (`nine2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Triple Nine (`nine3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Quad Nine (`nine4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Quint Nine (`nine5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Abundant (`abundant`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum Pairs (`sumpairs`) | Keep | Small-set implication or independent property; no automatic suppression |
| Composite Digits (`compdig`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square Digits (`sqdig`) | Keep | Small-set implication or independent property; no automatic suppression |
| Ladder (`ladder`) | Keep | Small-set implication or independent property; no automatic suppression |
| Ladder Down (`ladderdown`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square Product (`sqprod`) | Keep | Small-set implication or independent property; no automatic suppression |
| Persistent (`per3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Difference of Like Powers (`powerdifference`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Four Squares (`foursq`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Light Mode (`lightmode`) | Keep | Small-set implication or independent property; no automatic suppression |
| Colorless (`colorless`) | Keep | Small-set implication or independent property; no automatic suppression |
| Named Color (`namedcolor`) | Keep | Small-set implication or independent property; no automatic suppression |
| Trimorphic Number (`trimorphic`) | Keep | Small-set implication or independent property; no automatic suppression |
| Kaprekar Number (`kaprekarnumber`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Palindrome (`basepal3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Repdigit (`baserep`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (`repdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Spy Number (`spy`)

| Implied badge | Decision | Reason |
|---|---|---|
| Feather (`feather`) | Keep | Independent property or incidental implication; retain separate EP |

### Echo (`echo`)

| Implied badge | Decision | Reason |
|---|---|---|
| Balanced (`balanced`) | Supersede | Selected same-witness or mathematical specialization |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Deeply Grounded (`groundedextreme`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Grounded (`grounded`) | Covered | Existing series |

### Maximum Liftoff (`liftoffextreme`)

| Implied badge | Decision | Reason |
|---|---|---|
| Liftoff (`liftoff`) | Covered | Existing series |

### Gap One (`gapone`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |

### Neighbor Chain (`neighborchain`)

| Implied badge | Decision | Reason |
|---|---|---|
| Alternator (`alternator`) | Supersede | Selected same-witness or mathematical specialization |
| Neighbors (`neighbors`) | Covered | Existing series |
| Turtle (`turtle`) | Supersede | Selected same-witness or mathematical specialization |

### Homogeneous (`homog`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Flush (`flush`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Palindrome (`pal`) | Supersede | Selected same-witness or mathematical specialization |
| Steps (`steps`) | Supersede | Selected same-witness or mathematical specialization |
| Slopes (`slopes`) | Supersede | Selected same-witness or mathematical specialization |
| Turtle (`turtle`) | Supersede | Selected same-witness or mathematical specialization |
| Digit Divisor (`digdiv`) | Keep | Independent property or incidental implication; retain separate EP |
| Base-N Palindrome (`basepal3`) | Keep | Independent property or incidental implication; retain separate EP |
| Base-N Repdigit (`baserep`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (`repdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Firefly (`firefly`)

| Implied badge | Decision | Reason |
|---|---|---|
| Duality (`duality`) | Supersede | Selected same-witness or mathematical specialization |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Odd One Out (`oddone`) | Covered | Existing series |

### Zipper (`zipper`)

| Implied badge | Decision | Reason |
|---|---|---|
| Duality (`duality`) | Supersede | Selected same-witness or mathematical specialization |

### Snake Eyes (`snake`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |

### Contiguous Pair (`cpair`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Covered | Existing series |

### Two Pair (`twopair`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Covered | Existing series |

### Contiguous Two Pair (`ctwopair`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Covered | Existing series |
| Contiguous Pair (`cpair`) | Covered | Existing series |
| Two Pair (`twopair`) | Covered | Existing series |

### Three Pair (`threepair`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Trinity (`trinity`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Covered | Existing series |
| Two Pair (`twopair`) | Covered | Existing series |

### Contiguous Three Pair (`cthreepair`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Eleven (`div11`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Covered | Existing series |
| Contiguous Pair (`cpair`) | Covered | Existing series |
| Two Pair (`twopair`) | Covered | Existing series |
| Contiguous Two Pair (`ctwopair`) | Covered | Existing series |
| Framed Pair (`framedpair`) | Covered | Existing series |

### Framed Pair (`framedpair`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Covered | Existing series |
| Contiguous Pair (`cpair`) | Covered | Existing series |

### Framed Double (`frameddouble`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Covered | Existing series |
| Contiguous Pair (`cpair`) | Covered | Existing series |
| Two Pair (`twopair`) | Covered | Existing series |
| Contiguous Two Pair (`ctwopair`) | Covered | Existing series |
| Framed Pair (`framedpair`) | Covered | Existing series |

### Three of a Kind (`kind3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |

### Four of a Kind (`kind4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |

### Five of a Kind (`kind5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |
| Four of a Kind (`kind4`) | Covered | Existing series |
| Contiguous Trips (`run3`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Double Hop (`hop3`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |

### Framed Triple (`framed3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |
| Contiguous Trips (`run3`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |

### Framed Quad (`framed4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |
| Four of a Kind (`kind4`) | Covered | Existing series |
| Contiguous Trips (`run3`) | Covered | Existing series |
| Contiguous Quads (`run4`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |

### Contiguous Trips (`run3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |

### Contiguous Quads (`run4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |
| Four of a Kind (`kind4`) | Covered | Existing series |
| Contiguous Trips (`run3`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |

### Contiguous Fives (`run5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |
| Four of a Kind (`kind4`) | Covered | Existing series |
| Five of a Kind (`kind5`) | Covered | Existing series |
| Contiguous Trips (`run3`) | Covered | Existing series |
| Contiguous Quads (`run4`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Double Hop (`hop3`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |

### Contiguous Sixes (`run6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Lucky Seven (Divisible) (`div7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Eleven (`div11`) | Keep | Small-set implication or independent property; no automatic suppression |
| Baker’s Dozen (`div13`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Flush (`flush`) | Keep | Small-set implication or independent property; no automatic suppression |
| Balanced (`balanced`) | Keep | Small-set implication or independent property; no automatic suppression |
| Echo (`echo`) | Keep | Small-set implication or independent property; no automatic suppression |
| Homogeneous (`homog`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Covered | Existing series |
| Four of a Kind (`kind4`) | Covered | Existing series |
| Five of a Kind (`kind5`) | Covered | Existing series |
| Contiguous Trips (`run3`) | Covered | Existing series |
| Contiguous Quads (`run4`) | Covered | Existing series |
| Contiguous Fives (`run5`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Double Hop (`hop3`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Bookends (`bookends`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mirror Bookends (`mirrorbook`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |
| Palindrome (`pal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Steps (`steps`) | Keep | Small-set implication or independent property; no automatic suppression |
| Slopes (`slopes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even Spacing (`evensp`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even Spacing (Absolute) (`evenabs`) | Keep | Small-set implication or independent property; no automatic suppression |
| Turtle (`turtle`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum Pairs (`sumpairs`) | Keep | Small-set implication or independent property; no automatic suppression |
| Ladder (`ladder`) | Keep | Small-set implication or independent property; no automatic suppression |
| Ladder Down (`ladderdown`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square Product (`sqprod`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Colorless (`colorless`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Palindrome (`basepal3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Repdigit (`baserep`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (`repdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Full House (`fullhouse`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Two Pair (`twopair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |

### Contiguous Full House (`cfullhouse`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Two Pair (`twopair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Two Pair (`ctwopair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Full House (`fullhouse`) | Covered | Existing series |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |

### Hopscotch (`hop2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Double Hop (`hop3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Covered | Existing series |

### Mini Echo (`miniecho`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Covered | Existing series |

### Rhyme (`rhyme`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Bookends (`bookends`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |

### Mirror Bookends (`mirrorbook`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |

### Paired Bookends (`pairedbook`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Two Pair (`twopair`) | Supersede | Selected same-witness or mathematical specialization |

### Pocket Mirror (`pocket`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Ascension (`asc`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Grounded (`grounded`) | Supersede | Selected same-witness or mathematical specialization |
| Deeply Grounded (`groundedextreme`) | Supersede | Selected same-witness or mathematical specialization |
| Heterogeneous (`hetero`) | Supersede | Selected same-witness or mathematical specialization |
| Steps (`steps`) | Covered | Existing series |

### Decay (`dec`)

| Implied badge | Decision | Reason |
|---|---|---|
| Liftoff (`liftoff`) | Supersede | Selected same-witness or mathematical specialization |
| Maximum Liftoff (`liftoffextreme`) | Supersede | Selected same-witness or mathematical specialization |
| Heterogeneous (`hetero`) | Supersede | Selected same-witness or mathematical specialization |
| Slopes (`slopes`) | Covered | Existing series |

### Steps (`steps`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |

### Mountain (`mountain`)

| Implied badge | Decision | Reason |
|---|---|---|
| Mesa (`mesa`) | Covered | Existing series |

### Valley (`valley`)

| Implied badge | Decision | Reason |
|---|---|---|
| Canyon (`canyon`) | Covered | Existing series |

### Hills (`hills`)

| Implied badge | Decision | Reason |
|---|---|---|
| Dunes (`dunes`) | Covered | Existing series |

### Rollercoaster (`roller`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Hills (`hills`) | Covered | Existing series |
| Dunes (`dunes`) | Covered | Existing series |

### Sequence (3) (`seq3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Scramble (`miniscr`) | Supersede | Selected same-witness or mathematical specialization |

### Sequence (4) (`seq4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Sequence (3) (`seq3`) | Covered | Existing series |
| Mini Scramble (`miniscr`) | Supersede | Selected same-witness or mathematical specialization |

### Straight (`straight`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Sequence (3) (`seq3`) | Covered | Existing series |
| Sequence (4) (`seq4`) | Covered | Existing series |
| Mini Scramble (`miniscr`) | Supersede | Selected same-witness or mathematical specialization |

### Sequence (6) (`seq6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Beryllium (4) (`el4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Boron (5) (`el5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Alternator (`alternator`) | Supersede | Selected same-witness or mathematical specialization |
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Neighbor Chain (`neighborchain`) | Supersede | Selected same-witness or mathematical specialization |
| Heterogeneous (`hetero`) | Supersede | Selected same-witness or mathematical specialization |
| Sequence (3) (`seq3`) | Covered | Existing series |
| Sequence (4) (`seq4`) | Covered | Existing series |
| Straight (`straight`) | Covered | Existing series |
| Even Spacing (`evensp`) | Supersede | Selected same-witness or mathematical specialization |
| Even Spacing (Absolute) (`evenabs`) | Supersede | Selected same-witness or mathematical specialization |
| Turtle (`turtle`) | Supersede | Selected same-witness or mathematical specialization |
| Scramble (`scramble`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Scramble (`miniscr`) | Supersede | Selected same-witness or mathematical specialization |
| Metronome (`metronome`) | Supersede | Selected same-witness or mathematical specialization |
| Sum Pairs (`sumpairs`) | Keep | Small-set implication or independent property; no automatic suppression |

### Cascade (`cascade`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Alternator (`alternator`) | Supersede | Selected same-witness or mathematical specialization |
| Grounded (`grounded`) | Supersede | Selected same-witness or mathematical specialization |
| Deeply Grounded (`groundedextreme`) | Supersede | Selected same-witness or mathematical specialization |
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Neighbor Chain (`neighborchain`) | Supersede | Selected same-witness or mathematical specialization |
| Heterogeneous (`hetero`) | Supersede | Selected same-witness or mathematical specialization |
| Ascension (`asc`) | Keep | Independent property or incidental implication; retain separate EP |
| Steps (`steps`) | Supersede | Selected same-witness or mathematical specialization |
| Turtle (`turtle`) | Supersede | Selected same-witness or mathematical specialization |
| Scramble (`scramble`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Supersede | Selected same-witness or mathematical specialization |

### Waterfall (`waterfall`)

| Implied badge | Decision | Reason |
|---|---|---|
| Alternator (`alternator`) | Supersede | Selected same-witness or mathematical specialization |
| Liftoff (`liftoff`) | Supersede | Selected same-witness or mathematical specialization |
| Maximum Liftoff (`liftoffextreme`) | Supersede | Selected same-witness or mathematical specialization |
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Neighbor Chain (`neighborchain`) | Supersede | Selected same-witness or mathematical specialization |
| Heterogeneous (`hetero`) | Supersede | Selected same-witness or mathematical specialization |
| Decay (`dec`) | Keep | Independent property or incidental implication; retain separate EP |
| Slopes (`slopes`) | Supersede | Selected same-witness or mathematical specialization |
| Turtle (`turtle`) | Supersede | Selected same-witness or mathematical specialization |
| Scramble (`scramble`) | Supersede | Selected same-witness or mathematical specialization |

### Royal Flush (`royal`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Sequence (3) (`seq3`) | Covered | Existing series |
| Sequence (4) (`seq4`) | Covered | Existing series |
| Straight (`straight`) | Covered | Existing series |
| Mini Scramble (`miniscr`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Supersede | Selected same-witness or mathematical specialization |
| 3 Consecutive Numbers (Contains) (`con3c`) | Supersede | Selected same-witness or mathematical specialization |
| 4 Consecutive Numbers (Contains) (`con4c`) | Supersede | Selected same-witness or mathematical specialization |
| Six-Seven (`s67`) | Keep | Small-set implication or independent property; no automatic suppression |

### Even Spacing (`evensp`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even Spacing (Absolute) (`evenabs`) | Covered | Existing series |

### Scramble (`scramble`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Heterogeneous (`hetero`) | Supersede | Selected same-witness or mathematical specialization |

### Mini Scramble (`miniscr`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |

### 2 Consecutive Numbers (`con2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Covered | Existing series |

### 2 Consecutive Numbers (Contains) (`con2c`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |

### 3 Consecutive Numbers (`con3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Metronome (`metronome`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Covered | Existing series |
| 3 Consecutive Numbers (Contains) (`con3c`) | Covered | Existing series |

### 3 Consecutive Numbers (Contains) (`con3c`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Covered | Existing series |

### 4 Consecutive Numbers (`con4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| Metronome (`metronome`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Covered | Existing series |
| 3 Consecutive Numbers (Contains) (`con3c`) | Covered | Existing series |
| 4 Consecutive Numbers (Contains) (`con4c`) | Covered | Existing series |

### 4 Consecutive Numbers (Contains) (`con4c`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Covered | Existing series |
| 3 Consecutive Numbers (Contains) (`con3c`) | Covered | Existing series |

### Clean (`clean`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |

### Deep Void (`void2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |

### Century (`century`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Liftoff (`liftoff`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Semi-Century (`semicent`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Liftoff (`liftoff`) | Keep | Independent property or incidental implication; retain separate EP |
| Clean (`clean`) | Covered | Existing series |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Deep Void (3) (`void3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Deep Void (`void2`) | Covered | Existing series |

### Millennium (`millennium`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Liftoff (`liftoff`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Century (`century`) | Covered | Existing series |
| Deep Void (3) (`void3`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Practical Number (`practical`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Semi-Millennium (`semimill`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Liftoff (`liftoff`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Century (`century`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Deep Void (4) (`void4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Four of a Kind (`kind4`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Quads (`run4`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |
| Deep Void (`void2`) | Covered | Existing series |
| Deep Void (3) (`void3`) | Covered | Existing series |

### Epoch (`epoch`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Liftoff (`liftoff`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Four of a Kind (`kind4`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Quads (`run4`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Echo (`miniecho`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Keep | Independent property or incidental implication; retain separate EP |
| Pocket Mirror (`pocket`) | Keep | Independent property or incidental implication; retain separate EP |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Century (`century`) | Covered | Existing series |
| Deep Void (3) (`void3`) | Covered | Existing series |
| Millennium (`millennium`) | Covered | Existing series |
| Deep Void (4) (`void4`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Practical Number (`practical`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Semi-Epoch (`semiepoch`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Liftoff (`liftoff`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Century (`century`) | Covered | Existing series |
| Deep Void (3) (`void3`) | Covered | Existing series |
| Millennium (`millennium`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Practical Number (`practical`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Deep Void (5) (`void5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Liftoff (`liftoff`) | Keep | Small-set implication or independent property; no automatic suppression |
| Duality (`duality`) | Keep | Small-set implication or independent property; no automatic suppression |
| Firefly (`firefly`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Four of a Kind (`kind4`) | Supersede | Selected same-witness or mathematical specialization |
| Five of a Kind (`kind5`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Quads (`run4`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Fives (`run5`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Double Hop (`hop3`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |
| Slopes (`slopes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Century (`century`) | Covered | Existing series |
| Deep Void (3) (`void3`) | Covered | Existing series |
| Millennium (`millennium`) | Covered | Existing series |
| Deep Void (4) (`void4`) | Covered | Existing series |
| Epoch (`epoch`) | Covered | Existing series |
| Eon (`eon`) | Covered | Existing series |
| Harshad Number (`harshad`) | Keep | Small-set implication or independent property; no automatic suppression |
| Abundant (`abundant`) | Keep | Small-set implication or independent property; no automatic suppression |
| Odd One Out (`oddone`) | Keep | Small-set implication or independent property; no automatic suppression |
| Almost Palindrome (`almostpal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Almost Echo (`almostecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Half Divisor (`halfdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Eon (`eon`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Liftoff (`liftoff`) | Keep | Small-set implication or independent property; no automatic suppression |
| Duality (`duality`) | Keep | Small-set implication or independent property; no automatic suppression |
| Firefly (`firefly`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Four of a Kind (`kind4`) | Supersede | Selected same-witness or mathematical specialization |
| Five of a Kind (`kind5`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Quads (`run4`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Fives (`run5`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Double Hop (`hop3`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |
| Slopes (`slopes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Century (`century`) | Covered | Existing series |
| Deep Void (3) (`void3`) | Covered | Existing series |
| Millennium (`millennium`) | Covered | Existing series |
| Deep Void (4) (`void4`) | Covered | Existing series |
| Epoch (`epoch`) | Covered | Existing series |
| Deep Void (5) (`void5`) | Covered | Existing series |
| Harshad Number (`harshad`) | Keep | Small-set implication or independent property; no automatic suppression |
| Abundant (`abundant`) | Keep | Small-set implication or independent property; no automatic suppression |
| Odd One Out (`oddone`) | Keep | Small-set implication or independent property; no automatic suppression |
| Almost Palindrome (`almostpal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Almost Echo (`almostecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Half Divisor (`halfdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Semi-Eon (`semieon`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Liftoff (`liftoff`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Three of a Kind (`kind3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Four of a Kind (`kind4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Trips (`run3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Quads (`run4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mini Echo (`miniecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Rhyme (`rhyme`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pocket Mirror (`pocket`) | Keep | Small-set implication or independent property; no automatic suppression |
| Clean (`clean`) | Covered | Existing series |
| Deep Void (`void2`) | Covered | Existing series |
| Century (`century`) | Covered | Existing series |
| Deep Void (3) (`void3`) | Covered | Existing series |
| Millennium (`millennium`) | Covered | Existing series |
| Deep Void (4) (`void4`) | Covered | Existing series |
| Epoch (`epoch`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Semi-Clean (`semiclean`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |

### Quarter-Century (`quarter`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Semi-Clean (`semiclean`) | Covered | Existing series |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Three-Quarter Century (`threeq`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Semi-Clean (`semiclean`) | Covered | Existing series |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Double Nine (`nine2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Triple Nine (`nine3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Double Nine (`nine2`) | Covered | Existing series |
| Four Squares (`foursq`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Quad Nine (`nine4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Four of a Kind (`kind4`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Quads (`run4`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |
| Double Nine (`nine2`) | Covered | Existing series |
| Triple Nine (`nine3`) | Covered | Existing series |
| Four Squares (`foursq`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Quint Nine (`nine5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Heavy (`heavy`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Pair (`cpair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Four of a Kind (`kind4`) | Supersede | Selected same-witness or mathematical specialization |
| Five of a Kind (`kind5`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Quads (`run4`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Fives (`run5`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Double Hop (`hop3`) | Supersede | Selected same-witness or mathematical specialization |
| Mini Echo (`miniecho`) | Supersede | Selected same-witness or mathematical specialization |
| Rhyme (`rhyme`) | Supersede | Selected same-witness or mathematical specialization |
| Pocket Mirror (`pocket`) | Supersede | Selected same-witness or mathematical specialization |
| Steps (`steps`) | Keep | Small-set implication or independent property; no automatic suppression |
| Double Nine (`nine2`) | Covered | Existing series |
| Triple Nine (`nine3`) | Covered | Existing series |
| Quad Nine (`nine4`) | Covered | Existing series |
| Four Squares (`foursq`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Pi Slice (3) (`pi3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |

### Pi Slice (4) (`pi4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Pi Slice (3) (`pi3`) | Covered | Existing series |

### Pi Slice (5) (`pi5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pi Slice (3) (`pi3`) | Covered | Existing series |
| Pi Slice (4) (`pi4`) | Covered | Existing series |
| Two-Digit Consecutive Numbers (`con2two`) | Keep | Small-set implication or independent property; no automatic suppression |

### Pi (`pi`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pi Slice (3) (`pi3`) | Covered | Existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Euler’s Number Slice (3) (`e3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |

### Euler’s Number Slice (4) (`e4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Euler’s Number Slice (3) (`e3`) | Covered | Existing series |

### Euler’s Number Slice (5) (`e5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Euler’s Number Slice (3) (`e3`) | Covered | Existing series |
| Euler’s Number Slice (4) (`e4`) | Covered | Existing series |

### Euler’s Number (`e`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Euler’s Number Slice (3) (`e3`) | Covered | Existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Tau Slice (4) (`tau4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |

### Tau Slice (5) (`tau5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Tau Slice (4) (`tau4`) | Covered | Existing series |

### Tau (`tau`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Tau Slice (4) (`tau4`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Golden Ratio Slice (4) (`phi4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### Golden Ratio Slice (5) (`phi5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dunes (`dunes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Golden Ratio Slice (4) (`phi4`) | Covered | Existing series |

### Golden Ratio (`phi`)

| Implied badge | Decision | Reason |
|---|---|---|
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Oxygen (8) (`el8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Snake Eyes (`snake`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Golden Ratio Slice (4) (`phi4`) | Covered | Existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Root Two Slice (4) (`root24`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Echo (`miniecho`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Keep | Independent property or incidental implication; retain separate EP |

### Root Two Slice (5) (`root25`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Two Pair (`twopair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mini Echo (`miniecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Rhyme (`rhyme`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Root Two Slice (4) (`root24`) | Covered | Existing series |
| Meaning of Life (`mean`) | Keep | Small-set implication or independent property; no automatic suppression |
| Two-Digit Consecutive Numbers (`con2two`) | Keep | Small-set implication or independent property; no automatic suppression |

### Root Two (`root2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Two Pair (`twopair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mini Echo (`miniecho`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Rhyme (`rhyme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Root Two Slice (4) (`root24`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sphenic (`sphenic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Missing I (`missingvowel`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Very Nice (`nice4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Echo (`miniecho`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Keep | Independent property or incidental implication; retain separate EP |
| Nice (`nice`) | Covered | Existing series |

### Exact Nice (`nicex`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Alternator (`alternator`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Zipper (`zipper`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Strobogrammatic (`strobo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nice (`nice`) | Covered | Existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Botanist (`bot`)

| Implied badge | Decision | Reason |
|---|---|---|
| Meaning of Life (`mean`) | Supersede | Selected same-witness or mathematical specialization |

### Exact Botanist (`botx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dozen (`div12`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Clean (`clean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Botanist (`bot`) | Covered | Existing series |
| Meaning of Life (`mean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twin Sandwich (`twinsand`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Highly Abundant (`veryabundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Juggler (`juggler`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Deeper Meaning (`mean4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Echo (`miniecho`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Keep | Independent property or incidental implication; retain separate EP |
| Meaning of Life (`mean`) | Covered | Existing series |

### Exact Meaning (`meanx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Zipper (`zipper`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Meaning of Life (`mean`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### When You See It (`wysi`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### WYSI Twice (`wysi4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Echo (`miniecho`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Keep | Independent property or incidental implication; retain separate EP |
| When You See It (`wysi`) | Covered | Existing series |

### Exact WYSI (`wysix`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| When You See It (`wysi`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Four Squares (`foursq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Six-Seven (`s67`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Independent property or incidental implication; retain separate EP |

### 6767 (`s6767`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Echo (`miniecho`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Keep | Independent property or incidental implication; retain separate EP |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Independent property or incidental implication; retain separate EP |
| Six-Seven (`s67`) | Covered | Existing series |

### Exact Six-Seven (`s67x`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Alternator (`alternator`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Gap One (`gapone`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbor Chain (`neighborchain`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Zipper (`zipper`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Turtle (`turtle`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Six-Seven (`s67`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Jackpot (`jp3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### Jackpot Four (`jp4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Four of a Kind (`kind4`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Quads (`run4`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Echo (`miniecho`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Keep | Independent property or incidental implication; retain separate EP |
| Pocket Mirror (`pocket`) | Keep | Independent property or incidental implication; retain separate EP |
| Jackpot (`jp3`) | Covered | Existing series |

### Jackpot Five (`jp5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Three of a Kind (`kind3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Four of a Kind (`kind4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Five of a Kind (`kind5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Trips (`run3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Quads (`run4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Fives (`run5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Double Hop (`hop3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mini Echo (`miniecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Rhyme (`rhyme`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pocket Mirror (`pocket`) | Keep | Small-set implication or independent property; no automatic suppression |
| Jackpot (`jp3`) | Covered | Existing series |
| Jackpot Four (`jp4`) | Covered | Existing series |

### Jackpot Six (`jp6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Eleven (`div11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Baker’s Dozen (`div13`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Balanced (`balanced`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Echo (`echo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Homogeneous (`homog`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Three of a Kind (`kind3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Four of a Kind (`kind4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Five of a Kind (`kind5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Trips (`run3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Quads (`run4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Fives (`run5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Sixes (`run6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Double Hop (`hop3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mini Echo (`miniecho`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Rhyme (`rhyme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Bookends (`bookends`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mirror Bookends (`mirrorbook`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pocket Mirror (`pocket`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Steps (`steps`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Slopes (`slopes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (`evensp`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (Absolute) (`evenabs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Turtle (`turtle`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Jackpot (`jp3`) | Covered | Existing series |
| Jackpot Four (`jp4`) | Covered | Existing series |
| Jackpot Five (`jp5`) | Covered | Existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sum Pairs (`sumpairs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ladder (`ladder`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ladder Down (`ladderdown`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Product (`sqprod`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Colorless (`colorless`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Missing I (`missingvowel`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Long Name (`longname`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Exact Jackpot (`jpx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Three Digits (`len3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Blackjack (`blackjack`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Homogeneous (`homog`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Three of a Kind (`kind3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Trips (`run3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Steps (`steps`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Slopes (`slopes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (`evensp`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (Absolute) (`evenabs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Turtle (`turtle`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Jackpot (`jp3`) | Covered | Existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sphenic (`sphenic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 6 Palindrome (`palbase6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Devil (`devil`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Devil (`devilx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Nine (`div9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Homogeneous (`homog`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Three of a Kind (`kind3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Trips (`run3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Steps (`steps`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Slopes (`slopes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (`evensp`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (Absolute) (`evenabs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Turtle (`turtle`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Devil (`devil`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Leet (`leet`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Framed Pair (`framedpair`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Leet (`leetx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Four Digits (`len4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deeply Grounded (`groundedextreme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Framed Pair (`framedpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Steps (`steps`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Leet (`leet`) | Covered | Existing series |
| Happy Number (`happy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Almost Palindrome (`almostpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Hell (`hell`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Hell (`hellx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Four Digits (`len4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Blackjack (`blackjack`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Canyon (`canyon`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hell (`hell`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sphenic (`sphenic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Hello (`hello`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Ghost (`ghost`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Framed Pair (`framedpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dunes (`dunes`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hell (`hell`) | Supersede | Selected same-witness or mathematical specialization |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Boob (`boob`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Framed Pair (`framedpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Pocket Mirror (`pocket`) | Keep | Independent property or incidental implication; retain separate EP |
| Deep Void (`void2`) | Keep | Independent property or incidental implication; retain separate EP |

### 80085 (`boob85`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Two Pair (`twopair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Framed Pair (`framedpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pocket Mirror (`pocket`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deep Void (`void2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Boob (`boob`) | Covered | Existing series |

### 58008 (`boob58`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Two Pair (`twopair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Framed Pair (`framedpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pocket Mirror (`pocket`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deep Void (`void2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Boob (`boob`) | Covered | Existing series |

### Exact Boob (`boobx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Two Pair (`twopair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Framed Pair (`framedpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pocket Mirror (`pocket`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deep Void (`void2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Boob (`boob`) | Covered | Existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Emergency (`em`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Emergency (`emx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Emergency (`em`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Product (`sqprod`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Four Squares (`foursq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Error 404 (`err`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### Not Found (`errx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Three Digits (`len3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 4 (`digitsdiv4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ghost (`ghost`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Zipper (`zipper`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Valley (`valley`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Canyon (`canyon`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (Absolute) (`evenabs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Error 404 (`err`) | Covered | Existing series |
| Happy Number (`happy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sandwich (`sandwich`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd One Out (`oddone`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Orientation (`ori`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Orientation (`orix`)

| Implied badge | Decision | Reason |
|---|---|---|
| Three Digits (`len3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ghost (`ghost`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Soul (`binary`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Alternator (`alternator`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbor Chain (`neighborchain`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Zipper (`zipper`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Snake Eyes (`snake`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindrome (`pal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Strobogrammatic (`strobo`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Valley (`valley`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Canyon (`canyon`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even Spacing (Absolute) (`evenabs`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Turtle (`turtle`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Orientation (`ori`) | Covered | Existing series |
| Prime Number (`prime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twin Prime (`twin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cousin Prime (`cousin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sexy Prime (`sexy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Palindromic Prime (`palprime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sandwich (`sandwich`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd One Out (`oddone`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cubic Digits (`cubedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Digits (`sqdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Primitive Pythagorean (`primitivepyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Totient Square (`totsq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Rough Number (`rough`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Readable Bytes (`readablebytes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Partition Number (`partitionnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Calendar (`cal`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |

### Always (`always`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Nine (`div9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Boron (5) (`el5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Scramble (`scramble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mini Scramble (`miniscr`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Calendar (`cal`) | Covered | Existing series |
| Happy Number (`happy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Exact Calendar (`calx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semi-Clean (`semiclean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Calendar (`cal`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Exact Eighty-Six (`e86x`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| High Roller (`highroller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Zipper (`zipper`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Eighty-Six (`e86`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Composite Digits (`compdig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Big Brother (`bb`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |

### Orwellian (`orwell`)

| Implied badge | Decision | Reason |
|---|---|---|
| Four Digits (`len4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Oxygen (8) (`el8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fluorine (9) (`el9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Quartet (`quartet`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mountain (`mountain`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mesa (`mesa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Exact Meme (`exactmeme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Big Brother (`bb`) | Covered | Existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Four Squares (`foursq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Anagram (`squareanagram`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Secret Agent (`agent`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Deep Void (`void2`) | Keep | Independent property or incidental implication; retain separate EP |

### Funny Numbers (`funny2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Nice (`nice`) | Supersede | Selected same-witness or mathematical specialization |
| Botanist (`bot`) | Supersede | Selected same-witness or mathematical specialization |
| Meaning of Life (`mean`) | Supersede | Selected same-witness or mathematical specialization |

### Funny Number (`funny1`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ghost (`ghost`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fluorine (9) (`el9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Blackjack (`blackjack`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nice (`nice`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Botanist (`bot`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Meaning of Life (`mean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Funny Numbers (`funny2`) | Covered | Existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Cyclic (`cyclic`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Nine (`div9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Eleven (`div11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Baker’s Dozen (`div13`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Boron (5) (`el5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Oxygen (8) (`el8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Rollercoaster (`roller`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Meaning of Life (`mean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Rotational (`rotdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Half Divisor (`halfdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Average (`average`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Kaprekar Number (`kaprekarnumber`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cube Anagram (`cubeanagram`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### 4th Power (`pow4`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |

### 6th Power (`pow6`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |
| 3rd Power (`pow3`) | Covered | Existing explicit supersession |

### 8th Power (`pow8`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |
| 4th Power (`pow4`) | Covered | Existing explicit supersession |

### 9th Power (`pow9`)

| Implied badge | Decision | Reason |
|---|---|---|
| 3rd Power (`pow3`) | Covered | Existing explicit supersession |

### 10th Power (`pow10`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |
| 5th Power (`pow5`) | Covered | Existing explicit supersession |

### 12th Power (`pow12`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |
| 3rd Power (`pow3`) | Covered | Existing explicit supersession |
| 4th Power (`pow4`) | Covered | Existing explicit supersession |
| 6th Power (`pow6`) | Covered | Existing explicit supersession |

### 13th Power (`pow13`)

| Implied badge | Decision | Reason |
|---|---|---|
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |

### 14th Power (`pow14`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |
| 7th Power (`pow7`) | Covered | Existing explicit supersession |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 4 0/1 (`base01_4`) | Keep | Small-set implication or independent property; no automatic suppression |

### 15th Power (`pow15`)

| Implied badge | Decision | Reason |
|---|---|---|
| 3rd Power (`pow3`) | Covered | Existing explicit supersession |
| 5th Power (`pow5`) | Covered | Existing explicit supersession |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 8 0/1 (`base01_8`) | Keep | Small-set implication or independent property; no automatic suppression |

### 16th Power (`pow16`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |
| 4th Power (`pow4`) | Covered | Existing explicit supersession |
| 8th Power (`pow8`) | Covered | Existing explicit supersession |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 4 0/1 (`base01_4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 16 0/1 (`base01_16`) | Keep | Small-set implication or independent property; no automatic suppression |

### 17th Power (`pow17`)

| Implied badge | Decision | Reason |
|---|---|---|
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |

### 18th Power (`pow18`)

| Implied badge | Decision | Reason |
|---|---|---|
| 2nd Power (`pow2`) | Covered | Existing explicit supersession |
| 3rd Power (`pow3`) | Covered | Existing explicit supersession |
| 6th Power (`pow6`) | Covered | Existing explicit supersession |
| 9th Power (`pow9`) | Covered | Existing explicit supersession |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 4 0/1 (`base01_4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 8 0/1 (`base01_8`) | Keep | Small-set implication or independent property; no automatic suppression |

### 19th Power (`pow19`)

| Implied badge | Decision | Reason |
|---|---|---|
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |

### Ouroboros (`ouro`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Powerful Number (`powerful`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |

### Power of Two (`base2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Terminating Decimal (`terminating`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Supersede | Selected same-witness or mathematical specialization |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Supersede | Selected same-witness or mathematical specialization |

### Power of Three (`base3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |
| Ternary 0/1 (`tern01`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Power of Five (`base5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Terminating Decimal (`terminating`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 5 0/1 (`base01_5`) | Keep | Small-set implication or independent property; no automatic suppression |

### Power of Seven (`base7`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 7 0/1 (`base01_7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Power of Ten (`base10`)

| Implied badge | Decision | Reason |
|---|---|---|
| Hydrogen (1) (`el1`) | Keep | Small-set implication or independent property; no automatic suppression |
| Low Ball (`lowball`) | Keep | Small-set implication or independent property; no automatic suppression |
| Binary Soul (`binary`) | Keep | Small-set implication or independent property; no automatic suppression |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Happy Number (`happy`) | Keep | Small-set implication or independent property; no automatic suppression |
| Harshad Number (`harshad`) | Keep | Small-set implication or independent property; no automatic suppression |
| Terminating Decimal (`terminating`) | Keep | Small-set implication or independent property; no automatic suppression |
| Cubic Digits (`cubedig`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square Digits (`sqdig`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dark Mode (`darkmode`) | Keep | Small-set implication or independent property; no automatic suppression |

### Lucas Number (`lucas`)

| Implied badge | Decision | Reason |
|---|---|---|
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Factorial (`factorial`)

| Implied badge | Decision | Reason |
|---|---|---|
| Harshad Number (`harshad`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Humble Number (`humble`) | Keep | Small-set implication or independent property; no automatic suppression |

### Primorial (`primorial`)

| Implied badge | Decision | Reason |
|---|---|---|
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |

### Pronic Number (`pronic`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |

### Hexagonal (`hexa`)

| Implied badge | Decision | Reason |
|---|---|---|
| Triangular (`tri`) | Supersede | Selected same-witness or mathematical specialization |

### Taxicab (`taxi`)

| Implied badge | Decision | Reason |
|---|---|---|
| Sum of Cubes (`cubesum`) | Supersede | Selected same-witness or mathematical specialization |

### Factorion (`factorion`)

| Implied badge | Decision | Reason |
|---|---|---|
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Prime Number (`prime`)

| Implied badge | Decision | Reason |
|---|---|---|
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Mersenne Prime (`mersenne`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Prime Number (`prime`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Binary Palindrome (`binpal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Palindrome (`basepal3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Repdigit (`baserep`) | Keep | Small-set implication or independent property; no automatic suppression |
| Binary Echo (`binecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Fermat Prime (`fermat`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Prime Number (`prime`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Binary Palindrome (`binpal`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Palindrome (`basepal3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Wilson Prime (`wilson`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Prime Number (`prime`) | Covered | Existing series |
| Sexy Prime (`sexy`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Twin Prime (`twin`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Cousin Prime (`cousin`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Sexy Prime (`sexy`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Safe Prime (`safe`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Sophie Germain Prime (`sophie`)

| Implied badge | Decision | Reason |
|---|---|---|
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Cunningham Chain (3) (`cunn3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Sophie Germain Prime (`sophie`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Cunningham Chain (4) (`cunn4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Sophie Germain Prime (`sophie`) | Covered | Existing series |
| Cunningham Chain (3) (`cunn3`) | Covered | Existing series |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Emirp (`emirp`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Palindromic Prime (`palprime`)

| Implied badge | Decision | Reason |
|---|---|---|
| Palindrome (`pal`) | Supersede | Selected same-witness or mathematical specialization |
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Full Reptend Prime (`reptend`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Number (`prime`) | Supersede | Selected same-witness or mathematical specialization |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Twin Sandwich (`twinsand`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |

### Terminating Decimal (`terminating`)

| Implied badge | Decision | Reason |
|---|---|---|
| Humble Number (`humble`) | Supersede | Selected same-witness or mathematical specialization |

### Prime Power (`ppower`)

| Implied badge | Decision | Reason |
|---|---|---|
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Powerful Number (`powerful`) | Supersede | Selected same-witness or mathematical specialization |

### Sphenic (`sphenic`)

| Implied badge | Decision | Reason |
|---|---|---|
| Square-Free (`sqfree`) | Supersede | Selected same-witness or mathematical specialization |

### Highly Abundant (`veryabundant`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Abundant (`abundant`) | Covered | Existing series |

### Perfect Number (`perfect`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Triangular (`tri`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hexagonal (`hexa`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Harmonic Divisor Number (`harmonicdivisor`) | Supersede | Selected same-witness or mathematical specialization |

### Y2K (`y2k`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Trips (`run3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Deep Void (`void2`) | Keep | Independent property or incidental implication; retain separate EP |
| Deep Void (3) (`void3`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Y2K (`y2kx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Four Digits (`len4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Low Ball (`lowball`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Firefly (`firefly`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Three of a Kind (`kind3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Trips (`run3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Slopes (`slopes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Clean (`clean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deep Void (`void2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Century (`century`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deep Void (3) (`void3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Millennium (`millennium`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Terminating Decimal (`terminating`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Y2K (`y2k`) | Covered | Existing series |
| Odd One Out (`oddone`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Almost Palindrome (`almostpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Almost Echo (`almostecho`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Half Divisor (`halfdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sum of Cubes (`cubesum`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twice Squared (`sqtwice`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Powerful Number (`powerful`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dark Mode (`darkmode`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Roman Mirror (`romanmirror`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 7 Palindrome (`palbase7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 9 Palindrome (`palbase9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (4) (`basepal4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (5) (`basepal5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Missing I (`missingvowel`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Missing E (`missinge`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Missing Both (`missingboth`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Moon Landing (`moon`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |
| Nice (`nice`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Moon Landing (`moonx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Four Digits (`len4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Eleven (`div11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nice (`nice`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Moon Landing (`moon`) | Covered | Existing series |
| Almost Echo (`almostecho`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Fahrenheit 451 (`f451`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Independent property or incidental implication; retain separate EP |
| Area 51 (`a51`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Fahrenheit 451 (`f451x`)

| Implied badge | Decision | Reason |
|---|---|---|
| Three Digits (`len3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Eleven (`div11`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Boron (5) (`el5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Perfect Ten (`tenner`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mountain (`mountain`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mesa (`mesa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fahrenheit 451 (`f451`) | Covered | Existing series |
| Area 51 (`a51`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Almost Palindrome (`almostpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Totient Square (`totsq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Exact Area 51 (`a51x`)

| Implied badge | Decision | Reason |
|---|---|---|
| Two Digits (`len2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Boron (5) (`el5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Maximum Liftoff (`liftoffextreme`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Duality (`duality`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Zipper (`zipper`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Decay (`dec`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Slopes (`slopes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pentagonal (`penta`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Semiprime (`semi`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Area 51 (`a51`) | Covered | Existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Readable Bytes (`readablebytes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trimorphic Number (`trimorphic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 Palindrome (`palbase4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hex Palindrome (`hexpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hex Repdigit (`hexrep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Up Up Down Down (`konami`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Two Pair (`ctwopair`) | Keep | Independent property or incidental implication; retain separate EP |

### Konami Code (`konamix`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Flush (`flush`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Quartet (`quartet`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Two Pair (`twopair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Two Pair (`ctwopair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Framed Pair (`framedpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Canyon (`canyon`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Happy Number (`happy`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Up Up Down Down (`konami`) | Covered | Existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Tenacious (`per5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Icosahedral Number (`icosahedral`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Speed of Light (`lightspeed`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Two Pair (`twopair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Framed Pair (`framedpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Three of a Kind (`kind3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Full House (`fullhouse`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mirror Bookends (`mirrorbook`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sandwich (`sandwich`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Almost Palindrome (`almostpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Root Climber (`aper3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Twice Squared (`sqtwice`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sum of 4th Powers (`powersum4`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Avogadro (`avo`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Avogadro (`avox`)

| Implied badge | Decision | Reason |
|---|---|---|
| Ghost (`ghost`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Avogadro (`avo`) | Covered | Existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Absolute Zero (`abs0`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Absolute Zero (`abs0x`)

| Implied badge | Decision | Reason |
|---|---|---|
| Three Digits (`len3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (Divisible) (`div7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Baker’s Dozen (`div13`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Gap One (`gapone`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mountain (`mountain`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mesa (`mesa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sphenic (`sphenic`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Absolute Zero (`abs0`) | Covered | Existing series |
| Almost Palindrome (`almostpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Digits (`primedig`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Binary Palindrome (`binpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibbinary (`fibbin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Totient Square (`totsq`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 Palindrome (`palbase4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 9 Palindrome (`palbase9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hex Palindrome (`hexpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hex Repdigit (`hexrep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (4) (`basepal4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (5) (`basepal5`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ternary 0/1 (`tern01`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 4 0/1 (`base01_4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base 16 0/1 (`base01_16`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Repdigit Factor (`repdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Boiling Point (`boil`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### Double Staircase (`dstair`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Balanced (`balanced`) | Keep | Independent property or incidental implication; retain separate EP |
| Echo (`echo`) | Covered | Existing series |
| Grounded (`grounded`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Rhyme (`rhyme`) | Covered | Existing series |
| Square Product (`sqprod`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |

### Sandwich (`sandwich`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Cyclic Shift (`cshift`)

| Implied badge | Decision | Reason |
|---|---|---|
| Balanced (`balanced`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |

### Rotational (`rotdiv`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Nine (`div9`) | Keep | Small-set implication or independent property; no automatic suppression |
| Eleven (`div11`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Complement (`complement`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Nine (`div9`) | Keep | Independent property or incidental implication; retain separate EP |

### Odd One Out (`oddone`)

| Implied badge | Decision | Reason |
|---|---|---|
| Duality (`duality`) | Supersede | Selected same-witness or mathematical specialization |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Almost Echo (`almostecho`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Prime Digits (`primedig`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |

### Composite Digits (`compdig`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |

### Two Triples (`twotriples`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Duality (`duality`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Supersede | Selected same-witness or mathematical specialization |
| Two Pair (`twopair`) | Supersede | Selected same-witness or mathematical specialization |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Full House (`fullhouse`) | Supersede | Selected same-witness or mathematical specialization |

### Heavy Metal (`heavymetal`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Nine (`div9`) | Keep | Small-set implication or independent property; no automatic suppression |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Flush (`flush`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Three of a Kind (`kind3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Harshad Number (`harshad`) | Keep | Small-set implication or independent property; no automatic suppression |
| Abundant (`abundant`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |

### Square Product (`sqprod`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |

### Persistent (`per3`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |

### Tenacious (`per5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Persistent (`per3`) | Covered | Existing series |

### Relentless (`per7`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Persistent (`per3`) | Covered | Existing series |
| Tenacious (`per5`) | Covered | Existing series |

### Primitive Pythagorean (`primitivepyth`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Covered | Existing series |

### Highly Composite (`hcn`)

| Implied badge | Decision | Reason |
|---|---|---|
| Harshad Number (`harshad`) | Keep | Independent property or incidental implication; retain separate EP |
| Practical Number (`practical`) | Supersede | Selected same-witness or mathematical specialization |

### Superabundant (`super`)

| Implied badge | Decision | Reason |
|---|---|---|
| Harshad Number (`harshad`) | Keep | Independent property or incidental implication; retain separate EP |
| Highly Composite (`hcn`) | Supersede | Selected same-witness or mathematical specialization |
| Practical Number (`practical`) | Supersede | Selected same-witness or mathematical specialization |

### Weird Number (`weird`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Abundant (`abundant`) | Supersede | Selected same-witness or mathematical specialization |

### Carmichael Number (`carmichael`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Euler Pseudoprime (`euler2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Square-Free (`sqfree`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Reverse Divisible (`revdiv`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Nine (`div9`) | Keep | Small-set implication or independent property; no automatic suppression |
| Eleven (`div11`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hydrogen (1) (`el1`) | Keep | Small-set implication or independent property; no automatic suppression |
| Oxygen (8) (`el8`) | Keep | Small-set implication or independent property; no automatic suppression |
| Liftoff (`liftoff`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Twice Squared (`sqtwice`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pythagorean (`pyth`) | Supersede | Selected same-witness or mathematical specialization |

### Rough Number (`rough`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Exact Hex Word (`hexwordx`)

| Implied badge | Decision | Reason |
|---|---|---|
| Hex Words (`hexwords`) | Covered | Existing series |

### Five-Letter Hex Word (`hexword5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hex Words (`hexwords`) | Covered | Existing series |
| Exact Hex Word (`hexwordx`) | Covered | Existing series |

### Meaningful Bytes (`meaningfulbytes`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Independent property or incidental implication; retain separate EP |
| Readable Bytes (`readablebytes`) | Covered | Existing series |

### Light Mode (`lightmode`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Prime Mosaic (`primemosaic`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Double Identity (`doubleidentity`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |

### Average (`average`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Nine (`div9`) | Keep | Independent property or incidental implication; retain separate EP |

### Digit Symphony (`digitsymphony`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |

### Multilingual (`multilingual`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| All-Letter Hex (`hexalpha`) | Supersede | Selected same-witness or mathematical specialization |

### Binary Rainbow (`binaryrainbow`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |

### Colorless (`colorless`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Lucky Seven (Divisible) (`div7`) | Keep | Independent property or incidental implication; retain separate EP |
| Baker’s Dozen (`div13`) | Keep | Independent property or incidental implication; retain separate EP |

### Pure Hue (`purehue`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |

### Binary Inferno (`binaryinferno`)

| Implied badge | Decision | Reason |
|---|---|---|
| Binary Blaze (`binaryblaze`) | Covered | Existing series |

### Unicode Soul (`unicodesoul`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Independent property or incidental implication; retain separate EP |

### Roman Mirror (`romanmirror`)

| Implied badge | Decision | Reason |
|---|---|---|
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |

### Digit Quine (`digitquine`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Low Ball (`lowball`) | Keep | Small-set implication or independent property; no automatic suppression |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Liftoff (`liftoff`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Clean (`clean`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Digit Divisor (`digdiv`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dark Mode (`darkmode`) | Keep | Small-set implication or independent property; no automatic suppression |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |
| Missing I (`missingvowel`) | Keep | Small-set implication or independent property; no automatic suppression |

### Disarium (`disarium`)

| Implied badge | Decision | Reason |
|---|---|---|
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |

### Munchausen (`munchausen`)

| Implied badge | Decision | Reason |
|---|---|---|
| Four Digits (`len4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Odd (`odd`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Beryllium (4) (`el4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Boron (5) (`el5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Trinity (`trinity`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hills (`hills`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dunes (`dunes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mini Scramble (`miniscr`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (`con2`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Semi-Clean (`semiclean`) | Keep | Small-set implication or independent property; no automatic suppression |
| Harshad Number (`harshad`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sphenic (`sphenic`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Almost Echo (`almostecho`) | Keep | Small-set implication or independent property; no automatic suppression |
| Binary Palindrome (`binpal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Two-Digit Consecutive Numbers (`con2two`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Polydivisible (5) (`polydiv5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Polydivisible (4) (`polydiv4`) | Covered | Existing series |

### Polydivisible (6) (`polydiv6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Abundant (`abundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Polydivisible (4) (`polydiv4`) | Covered | Existing series |
| Polydivisible (5) (`polydiv5`) | Covered | Existing series |

### Kaprekar Fixed Point (`kaprekarfixed`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Nine (`div9`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Two Contiguous Triples (`ctwotriples`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Duality (`duality`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Covered | Existing series |
| Contiguous Pair (`cpair`) | Covered | Existing series |
| Two Pair (`twopair`) | Covered | Existing series |
| Contiguous Two Pair (`ctwopair`) | Covered | Existing series |
| Three of a Kind (`kind3`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Trips (`run3`) | Supersede | Selected same-witness or mathematical specialization |
| Full House (`fullhouse`) | Supersede | Selected same-witness or mathematical specialization |
| Contiguous Full House (`cfullhouse`) | Supersede | Selected same-witness or mathematical specialization |
| Hopscotch (`hop2`) | Supersede | Selected same-witness or mathematical specialization |
| Paired Bookends (`pairedbook`) | Keep | Independent property or incidental implication; retain separate EP |
| Sum Pairs (`sumpairs`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Triples (`twotriples`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |

### No Scope (`noscope`)

| Implied badge | Decision | Reason |
|---|---|---|
| Three Digits (`len3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Three (`div3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Divisible by Nine (`div9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dozen (`div12`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Every Digit Divisible by 3 (`digitsdiv3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ghost (`ghost`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Feather (`feather`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Trinity (`trinity`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mountain (`mountain`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mesa (`mesa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hills (`hills`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Clean (`clean`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Harshad Number (`harshad`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Abundant (`abundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Highly Abundant (`veryabundant`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Almost Palindrome (`almostpal`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Highly Composite (`hcn`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Superabundant (`super`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Practical Number (`practical`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Digit Divisor (`digdiv`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Humble Number (`humble`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Juggler (`juggler`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Full Circle (`fullcircle`) | Covered | Existing series |
| Xbox (`xbox`) | Covered | Existing series |
| All-Number Hex (`hexnums`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (`basepal3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Repdigit (`baserep`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Base-N Palindrome (4) (`basepal4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Ternary 0/1 (`tern01`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Full Circle (`fullcircle`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Three (`div3`) | Keep | Independent property or incidental implication; retain separate EP |
| Divisible by Nine (`div9`) | Keep | Independent property or incidental implication; retain separate EP |
| Dozen (`div12`) | Keep | Independent property or incidental implication; retain separate EP |
| Liftoff (`liftoff`) | Keep | Independent property or incidental implication; retain separate EP |
| Clean (`clean`) | Keep | Independent property or incidental implication; retain separate EP |
| Abundant (`abundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Highly Abundant (`veryabundant`) | Keep | Independent property or incidental implication; retain separate EP |
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Independent property or incidental implication; retain separate EP |

### Two-Digit Consecutive Numbers (`con2two`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Supersede | Selected same-witness or mathematical specialization |
| 2 Consecutive Numbers (Contains) (`con2c`) | Covered | Existing series |

### Star Number (`starnumber`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Independent property or incidental implication; retain separate EP |
| Deficient (`deficient`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Dodecahedral Number (`dodecahedral`)

| Implied badge | Decision | Reason |
|---|---|---|
| Tetrahedral (`tetra`) | Supersede | Selected same-witness or mathematical specialization |

### Subfactorial (`subfactorial`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Harmonic Divisor Number (`harmonicdivisor`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Practical Number (`practical`) | Keep | Independent property or incidental implication; retain separate EP |

### Zuckerman Number (`zuckerman`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Digit Divisor (`digdiv`) | Supersede | Selected same-witness or mathematical specialization |

### 32-bit Limit Slice (5) (`limit325`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |

### 32-bit Limit (`limit32`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 32-bit Limit Slice (5) (`limit325`) | Covered | Existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Anti-Fallacy Slice (5) (`antifallacy5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sequence (3) (`seq3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mini Scramble (`miniscr`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| 3 Consecutive Numbers (Contains) (`con3c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Six-Seven (`s67`) | Keep | Small-set implication or independent property; no automatic suppression |

### Anti-Fallacy (`antifallacy`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Oxygen (8) (`el8`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sequence (3) (`seq3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mini Scramble (`miniscr`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 3 Consecutive Numbers (Contains) (`con3c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Six-Seven (`s67`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Prime Number (`prime`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Cousin Prime (`cousin`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square Product (`sqprod`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Rough Number (`rough`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Anti-Fallacy Slice (5) (`antifallacy5`) | Covered | Existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Fibonacci Slice (4) (`fibslice4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Sequence (3) (`seq3`) | Keep | Independent property or incidental implication; retain separate EP |
| Mini Scramble (`miniscr`) | Keep | Independent property or incidental implication; retain separate EP |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Independent property or incidental implication; retain separate EP |
| 3 Consecutive Numbers (Contains) (`con3c`) | Keep | Independent property or incidental implication; retain separate EP |

### Fibonacci Slice (5) (`fibslice5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sequence (3) (`seq3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Mini Scramble (`miniscr`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| 3 Consecutive Numbers (Contains) (`con3c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibonacci Slice (4) (`fibslice4`) | Covered | Existing series |

### Fibonacci (`fibslice`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Grounded (`grounded`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Snake Eyes (`snake`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Steps (`steps`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Sequence (3) (`seq3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mini Scramble (`miniscr`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 3 Consecutive Numbers (Contains) (`con3c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Chain (`fibchain`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fibonacci Slice (4) (`fibslice4`) | Covered | Existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Gamma Slice (5) (`gamma5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Framed Pair (`framedpair`) | Keep | Small-set implication or independent property; no automatic suppression |

### Gamma (`gamma`)

| Implied badge | Decision | Reason |
|---|---|---|
| Odd (`odd`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Quartet (`quartet`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Framed Pair (`framedpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Gamma Slice (5) (`gamma5`) | Covered | Existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Gravitational Slice (4) (`grav4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Independent property or incidental implication; retain separate EP |
| Six-Seven (`s67`) | Keep | Independent property or incidental implication; retain separate EP |

### Gravitational Slice (5) (`grav5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Six-Seven (`s67`) | Keep | Small-set implication or independent property; no automatic suppression |
| Gravitational Slice (4) (`grav4`) | Covered | Existing series |

### Gravitational (`grav`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Beryllium (4) (`el4`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nitrogen (7) (`el7`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Liftoff (`liftoff`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Neighbors (`neighbors`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Mesa (`mesa`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Six-Seven (`s67`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Gravitational Slice (4) (`grav4`) | Covered | Existing series |

### ln(2) Slice (4) (`ln24`)

| Implied badge | Decision | Reason |
|---|---|---|
| Nice (`nice`) | Keep | Independent property or incidental implication; retain separate EP |

### ln(2) Slice (5) (`ln25`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pi Slice (3) (`pi3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Nice (`nice`) | Keep | Small-set implication or independent property; no automatic suppression |
| ln(2) Slice (4) (`ln24`) | Covered | Existing series |

### ln(2) (`ln2`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hydrogen (1) (`el1`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Lithium (3) (`el3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Carbon (6) (`el6`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Fluorine (9) (`el9`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Heterogeneous (`hetero`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Nice (`nice`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Square-Free (`sqfree`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Deficient (`deficient`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Persistent (`per3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| ln(2) Slice (4) (`ln24`) | Covered | Existing series |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Exact-number exception: retain distinct awards outside existing series |

### Planck Slice (4) (`planck4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Contiguous Pair (`cpair`) | Keep | Independent property or incidental implication; retain separate EP |
| Three of a Kind (`kind3`) | Keep | Independent property or incidental implication; retain separate EP |
| Hopscotch (`hop2`) | Keep | Independent property or incidental implication; retain separate EP |

### Planck Slice (5) (`planck5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Three of a Kind (`kind3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Planck Slice (4) (`planck4`) | Covered | Existing series |

### Planck (`planck`)

| Implied badge | Decision | Reason |
|---|---|---|
| Helium (2) (`el2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pair (`pair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Contiguous Pair (`cpair`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Three of a Kind (`kind3`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Hopscotch (`hop2`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Dunes (`dunes`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Pythagorean (`pyth`) | Keep | Exact-number exception: retain distinct awards outside existing series |
| Planck Slice (4) (`planck4`) | Covered | Existing series |

### Reverse Engineer (`reverseengineer`)

| Implied badge | Decision | Reason |
|---|---|---|
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Nine (`div9`) | Keep | Small-set implication or independent property; no automatic suppression |
| Eleven (`div11`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hydrogen (1) (`el1`) | Keep | Small-set implication or independent property; no automatic suppression |
| Oxygen (8) (`el8`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2 Consecutive Numbers (Contains) (`con2c`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Primary Pseudoperfect (`primarypseudo`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Hex Repdigit (`hexrep`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pythagorean (`pyth`) | Keep | Independent property or incidental implication; retain separate EP |
| Hex Palindrome (`hexpal`) | Covered | Existing series |
| Base-N Palindrome (`basepal3`) | Covered | Existing explicit supersession |
| Base-N Repdigit (`baserep`) | Covered | Existing explicit supersession |

### Base-N Repdigit (`baserep`)

| Implied badge | Decision | Reason |
|---|---|---|
| Base-N Palindrome (`basepal3`) | Covered | Existing series |

### Base-N Palindrome (4) (`basepal4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Base-N Palindrome (`basepal3`) | Covered | Existing series |

### Base-N Palindrome (5) (`basepal5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Base-N Palindrome (`basepal3`) | Covered | Existing series |
| Base-N Palindrome (4) (`basepal4`) | Covered | Existing series |

### Base-N Palindrome (6) (`basepal6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Base-N Palindrome (`basepal3`) | Covered | Existing series |
| Base-N Palindrome (4) (`basepal4`) | Covered | Existing series |
| Base-N Palindrome (5) (`basepal5`) | Covered | Existing series |

### Base-N Palindrome (7) (`basepal7`)

| Implied badge | Decision | Reason |
|---|---|---|
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Palindrome (`basepal3`) | Covered | Existing series |
| Base-N Repdigit (`baserep`) | Covered | Existing series |
| Base-N Palindrome (4) (`basepal4`) | Covered | Existing series |
| Base-N Palindrome (5) (`basepal5`) | Covered | Existing series |
| Base-N Palindrome (6) (`basepal6`) | Covered | Existing series |

### Base 4 0/1 (`base01_4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Fibbinary (`fibbin`) | Covered | Existing series |
| All-Number Hex (`hexnums`) | Covered | Existing series |

### Base 8 0/1 (`base01_8`)

| Implied badge | Decision | Reason |
|---|---|---|
| Fibbinary (`fibbin`) | Covered | Existing series |
| All-Number Hex (`hexnums`) | Covered | Existing series |

### Base 9 0/1 (`base01_9`)

| Implied badge | Decision | Reason |
|---|---|---|
| Ternary 0/1 (`tern01`) | Covered | Existing series |

### Base 16 0/1 (`base01_16`)

| Implied badge | Decision | Reason |
|---|---|---|
| Fibbinary (`fibbin`) | Covered | Existing series |
| All-Number Hex (`hexnums`) | Covered | Existing series |
| Base 4 0/1 (`base01_4`) | Covered | Existing series |

### Repdigit Factor (`repdigitfactor`)

| Implied badge | Decision | Reason |
|---|---|---|
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Covered | Existing series |

### Unearthed Fossil (`unearthedfossil`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Liftoff (`liftoff`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Clean (`clean`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deep Void (`void2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Century (`century`) | Keep | Small-set implication or independent property; no automatic suppression |
| 2nd Power (`pow2`) | Supersede | Selected same-witness or mathematical specialization |
| Abundant (`abundant`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Powerful Number (`powerful`) | Keep | Small-set implication or independent property; no automatic suppression |
| Non-Repdigit Factor (`notrepdigitfactor`) | Keep | Small-set implication or independent property; no automatic suppression |

### Sum of 6th Powers (`powersum6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Sum of Cubes (`cubesum`) | Supersede | Selected same-witness or mathematical specialization |

### Sum of 8th Powers (`powersum8`)

| Implied badge | Decision | Reason |
|---|---|---|
| Sum of 4th Powers (`powersum4`) | Covered | Existing series |

### Sum of 9th Powers (`powersum9`)

| Implied badge | Decision | Reason |
|---|---|---|
| Sum of Cubes (`cubesum`) | Supersede | Selected same-witness or mathematical specialization |

### Sum of 10th Powers (`powersum10`)

| Implied badge | Decision | Reason |
|---|---|---|
| Sum of 5th Powers (`powersum5`) | Covered | Existing series |

### Sum of 11th Powers (`powersum11`)

| Implied badge | Decision | Reason |
|---|---|---|
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |

### Sum of 12th Powers (`powersum12`)

| Implied badge | Decision | Reason |
|---|---|---|
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum of Cubes (`cubesum`) | Supersede | Selected same-witness or mathematical specialization |
| Sum of 4th Powers (`powersum4`) | Covered | Existing series |
| Sum of 6th Powers (`powersum6`) | Covered | Existing series |

### Sum of 13th Powers (`powersum13`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hydrogen (1) (`el1`) | Keep | Small-set implication or independent property; no automatic suppression |
| Lithium (3) (`el3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Oxygen (8) (`el8`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Heterogeneous (`hetero`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hills (`hills`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dunes (`dunes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Persistent (`per3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |

### Sum of 14th Powers (`powersum14`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Lithium (3) (`el3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Carbon (6) (`el6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Oxygen (8) (`el8`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Heterogeneous (`hetero`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hills (`hills`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dunes (`dunes`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| Totient Square (`totsq`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum of 7th Powers (`powersum7`) | Covered | Existing series |

### Sum of 15th Powers (`powersum15`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Lithium (3) (`el3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum of Cubes (`cubesum`) | Supersede | Selected same-witness or mathematical specialization |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum of 5th Powers (`powersum5`) | Covered | Existing series |

### Sum of 16th Powers (`powersum16`)

| Implied badge | Decision | Reason |
|---|---|---|
| Lucky Seven (`lucky7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Lithium (3) (`el3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Nitrogen (7) (`el7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Gap One (`gapone`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| Totient Square (`totsq`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum of 4th Powers (`powersum4`) | Covered | Existing series |
| Sum of 8th Powers (`powersum8`) | Covered | Existing series |

### Sum of 17th Powers (`powersum17`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Quartet (`quartet`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Two Pair (`twopair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |

### Sum of 18th Powers (`powersum18`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Beryllium (4) (`el4`) | Keep | Small-set implication or independent property; no automatic suppression |
| Boron (5) (`el5`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Neighbors (`neighbors`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Hopscotch (`hop2`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Fibbinary (`fibbin`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum of Cubes (`cubesum`) | Supersede | Selected same-witness or mathematical specialization |
| Totient Square (`totsq`) | Keep | Small-set implication or independent property; no automatic suppression |
| All-Number Hex (`hexnums`) | Keep | Small-set implication or independent property; no automatic suppression |
| Sum of 6th Powers (`powersum6`) | Covered | Existing series |
| Sum of 9th Powers (`powersum9`) | Covered | Existing series |

### Base 4 Staircase (`basestep4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Three Digits (`len3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Divisible by Three (`div3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dozen (`div12`) | Keep | Small-set implication or independent property; no automatic suppression |
| Void (`void`) | Keep | Small-set implication or independent property; no automatic suppression |
| Oxygen (8) (`el8`) | Keep | Small-set implication or independent property; no automatic suppression |
| Flush (`flush`) | Keep | Small-set implication or independent property; no automatic suppression |
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |
| Grounded (`grounded`) | Keep | Small-set implication or independent property; no automatic suppression |
| Duality (`duality`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pair (`pair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Contiguous Pair (`cpair`) | Keep | Small-set implication or independent property; no automatic suppression |
| Steps (`steps`) | Keep | Small-set implication or independent property; no automatic suppression |
| Harshad Number (`harshad`) | Keep | Small-set implication or independent property; no automatic suppression |
| Twin Sandwich (`twinsand`) | Keep | Small-set implication or independent property; no automatic suppression |
| Abundant (`abundant`) | Keep | Small-set implication or independent property; no automatic suppression |
| Odd One Out (`oddone`) | Keep | Small-set implication or independent property; no automatic suppression |
| Almost Palindrome (`almostpal`) | Keep | Small-set implication or independent property; no automatic suppression |
| Practical Number (`practical`) | Keep | Small-set implication or independent property; no automatic suppression |
| Dark Mode (`darkmode`) | Keep | Small-set implication or independent property; no automatic suppression |
| Juggler (`juggler`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base 7 Palindrome (`palbase7`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Palindrome (`basepal3`) | Keep | Small-set implication or independent property; no automatic suppression |
| Base-N Repdigit (`baserep`) | Keep | Small-set implication or independent property; no automatic suppression |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Small-set implication or independent property; no automatic suppression |

### Base 5 Staircase (`basestep5`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Small-set implication or independent property; no automatic suppression |
| Heterogeneous (`hetero`) | Keep | Small-set implication or independent property; no automatic suppression |
| Square-Free (`sqfree`) | Keep | Small-set implication or independent property; no automatic suppression |
| Deficient (`deficient`) | Keep | Small-set implication or independent property; no automatic suppression |
| Pythagorean (`pyth`) | Keep | Small-set implication or independent property; no automatic suppression |

### Base 9 Staircase (`basestep9`)

| Implied badge | Decision | Reason |
|---|---|---|
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |

### Missing E (`missinge`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |

### Missing Both (`missingboth`)

| Implied badge | Decision | Reason |
|---|---|---|
| Even (`even`) | Keep | Independent property or incidental implication; retain separate EP |
| Low Ball (`lowball`) | Keep | Independent property or incidental implication; retain separate EP |
| Flush (`flush`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Missing I (`missingvowel`) | Covered | Existing series |
| Missing E (`missinge`) | Covered | Existing series |

### No Repeats (`norepeats`)

| Implied badge | Decision | Reason |
|---|---|---|
| Feather (`feather`) | Keep | Small-set implication or independent property; no automatic suppression |

### Long Name (`longname`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |

### Prime Permutations (`primepermutations`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |

### Prime Assembly (`primeassembly`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Permutations (`primepermutations`) | Covered | Existing series |

### Prime Convention (`primeconvention`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Hydrogen (1) (`el1`) | Keep | Independent property or incidental implication; retain separate EP |
| Lithium (3) (`el3`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Heterogeneous (`hetero`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Permutations (`primepermutations`) | Covered | Existing series |
| Prime Assembly (`primeassembly`) | Covered | Existing series |

### Prime Legion (`primelegion`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Hydrogen (1) (`el1`) | Keep | Independent property or incidental implication; retain separate EP |
| Lithium (3) (`el3`) | Keep | Independent property or incidental implication; retain separate EP |
| Nitrogen (7) (`el7`) | Keep | Independent property or incidental implication; retain separate EP |
| Fluorine (9) (`el9`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Heterogeneous (`hetero`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Permutations (`primepermutations`) | Covered | Existing series |
| Prime Assembly (`primeassembly`) | Covered | Existing series |
| Prime Convention (`primeconvention`) | Covered | Existing series |

### Prime Supreme (`primesupreme`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Hydrogen (1) (`el1`) | Keep | Independent property or incidental implication; retain separate EP |
| Helium (2) (`el2`) | Keep | Independent property or incidental implication; retain separate EP |
| Lithium (3) (`el3`) | Keep | Independent property or incidental implication; retain separate EP |
| Beryllium (4) (`el4`) | Keep | Independent property or incidental implication; retain separate EP |
| Nitrogen (7) (`el7`) | Keep | Independent property or incidental implication; retain separate EP |
| Fluorine (9) (`el9`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Heterogeneous (`hetero`) | Keep | Independent property or incidental implication; retain separate EP |
| Persistent (`per3`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Permutations (`primepermutations`) | Covered | Existing series |
| Prime Assembly (`primeassembly`) | Covered | Existing series |
| Prime Convention (`primeconvention`) | Covered | Existing series |
| Prime Legion (`primelegion`) | Covered | Existing series |

### 4th Power Anagram (`poweranagram4`)

| Implied badge | Decision | Reason |
|---|---|---|
| Square Anagram (`squareanagram`) | Covered | Existing series |

### 6th Power Anagram (`poweranagram6`)

| Implied badge | Decision | Reason |
|---|---|---|
| Square Anagram (`squareanagram`) | Covered | Existing series |
| Cube Anagram (`cubeanagram`) | Covered | Existing series |

### 7th Power Anagram (`poweranagram7`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |

### 8th Power Anagram (`poweranagram8`)

| Implied badge | Decision | Reason |
|---|---|---|
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Anagram (`squareanagram`) | Covered | Existing series |
| 4th Power Anagram (`poweranagram4`) | Covered | Existing series |

### 9th Power Anagram (`poweranagram9`)

| Implied badge | Decision | Reason |
|---|---|---|
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Hydrogen (1) (`el1`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Cube Anagram (`cubeanagram`) | Covered | Existing series |

### 10th Power Anagram (`poweranagram10`)

| Implied badge | Decision | Reason |
|---|---|---|
| Ghost (`ghost`) | Keep | Independent property or incidental implication; retain separate EP |
| Beryllium (4) (`el4`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Quartet (`quartet`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Anagram (`squareanagram`) | Covered | Existing series |
| 5th Power Anagram (`poweranagram5`) | Covered | Existing series |

### 11th Power Anagram (`poweranagram11`)

| Implied badge | Decision | Reason |
|---|---|---|
| Beryllium (4) (`el4`) | Keep | Independent property or incidental implication; retain separate EP |

### 12th Power Anagram (`poweranagram12`)

| Implied badge | Decision | Reason |
|---|---|---|
| Quartet (`quartet`) | Keep | Independent property or incidental implication; retain separate EP |
| Happy Number (`happy`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Anagram (`squareanagram`) | Covered | Existing series |
| Cube Anagram (`cubeanagram`) | Covered | Existing series |
| 4th Power Anagram (`poweranagram4`) | Covered | Existing series |
| 6th Power Anagram (`poweranagram6`) | Covered | Existing series |

### 13th Power Anagram (`poweranagram13`)

| Implied badge | Decision | Reason |
|---|---|---|
| Four Digits (`len4`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Hydrogen (1) (`el1`) | Keep | Independent property or incidental implication; retain separate EP |
| Helium (2) (`el2`) | Keep | Independent property or incidental implication; retain separate EP |
| Oxygen (8) (`el8`) | Keep | Independent property or incidental implication; retain separate EP |
| Fluorine (9) (`el9`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Quartet (`quartet`) | Keep | Independent property or incidental implication; retain separate EP |
| Heterogeneous (`hetero`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Product (`sqprod`) | Keep | Independent property or incidental implication; retain separate EP |
| Persistent (`per3`) | Keep | Independent property or incidental implication; retain separate EP |

### 14th Power Anagram (`poweranagram14`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Hydrogen (1) (`el1`) | Keep | Independent property or incidental implication; retain separate EP |
| Lithium (3) (`el3`) | Keep | Independent property or incidental implication; retain separate EP |
| Beryllium (4) (`el4`) | Keep | Independent property or incidental implication; retain separate EP |
| Carbon (6) (`el6`) | Keep | Independent property or incidental implication; retain separate EP |
| Oxygen (8) (`el8`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Heterogeneous (`hetero`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Product (`sqprod`) | Keep | Independent property or incidental implication; retain separate EP |
| Persistent (`per3`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Anagram (`squareanagram`) | Covered | Existing series |
| 7th Power Anagram (`poweranagram7`) | Covered | Existing series |

### 15th Power Anagram (`poweranagram15`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Independent property or incidental implication; retain separate EP |
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Helium (2) (`el2`) | Keep | Independent property or incidental implication; retain separate EP |
| Lithium (3) (`el3`) | Keep | Independent property or incidental implication; retain separate EP |
| Carbon (6) (`el6`) | Keep | Independent property or incidental implication; retain separate EP |
| Nitrogen (7) (`el7`) | Keep | Independent property or incidental implication; retain separate EP |
| Oxygen (8) (`el8`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Heterogeneous (`hetero`) | Keep | Independent property or incidental implication; retain separate EP |
| Cube Anagram (`cubeanagram`) | Covered | Existing series |
| 5th Power Anagram (`poweranagram5`) | Covered | Existing series |

### 16th Power Anagram (`poweranagram16`)

| Implied badge | Decision | Reason |
|---|---|---|
| Five Digits (`len5`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Lithium (3) (`el3`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Trinity (`trinity`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Repdigit Factor (Any Length) (`repdigitunlimited`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Anagram (`squareanagram`) | Covered | Existing series |
| 4th Power Anagram (`poweranagram4`) | Covered | Existing series |
| 8th Power Anagram (`poweranagram8`) | Covered | Existing series |

### 17th Power Anagram (`poweranagram17`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Lucky Seven (`lucky7`) | Keep | Independent property or incidental implication; retain separate EP |
| Ghost (`ghost`) | Keep | Independent property or incidental implication; retain separate EP |
| Helium (2) (`el2`) | Keep | Independent property or incidental implication; retain separate EP |
| Lithium (3) (`el3`) | Keep | Independent property or incidental implication; retain separate EP |
| Nitrogen (7) (`el7`) | Keep | Independent property or incidental implication; retain separate EP |
| Feather (`feather`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Snake Eyes (`snake`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Prime Permutations (`primepermutations`) | Keep | Independent property or incidental implication; retain separate EP |

### 18th Power Anagram (`poweranagram18`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Hydrogen (1) (`el1`) | Keep | Independent property or incidental implication; retain separate EP |
| Carbon (6) (`el6`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Quartet (`quartet`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Persistent (`per3`) | Keep | Independent property or incidental implication; retain separate EP |
| Tenacious (`per5`) | Keep | Independent property or incidental implication; retain separate EP |
| Root Climber (`aper3`) | Keep | Independent property or incidental implication; retain separate EP |
| Square Anagram (`squareanagram`) | Covered | Existing series |
| Cube Anagram (`cubeanagram`) | Covered | Existing series |
| 6th Power Anagram (`poweranagram6`) | Covered | Existing series |
| 9th Power Anagram (`poweranagram9`) | Covered | Existing series |

### 19th Power Anagram (`poweranagram19`)

| Implied badge | Decision | Reason |
|---|---|---|
| Six Digits (`len6`) | Keep | Independent property or incidental implication; retain separate EP |
| Void (`void`) | Keep | Independent property or incidental implication; retain separate EP |
| Beryllium (4) (`el4`) | Keep | Independent property or incidental implication; retain separate EP |
| Boron (5) (`el5`) | Keep | Independent property or incidental implication; retain separate EP |
| Neighbors (`neighbors`) | Keep | Independent property or incidental implication; retain separate EP |
| Quartet (`quartet`) | Keep | Independent property or incidental implication; retain separate EP |
| Pair (`pair`) | Keep | Independent property or incidental implication; retain separate EP |
| Two Pair (`twopair`) | Keep | Independent property or incidental implication; retain separate EP |
| Root Climber (`aper3`) | Keep | Independent property or incidental implication; retain separate EP |

