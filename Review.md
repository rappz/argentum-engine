## Scope

Adds 2,504 distinct card definitions for 41 Commander products, with one implementation per card name and printing records for reprints. Commander Anthology and Commander Anthology Volume II reuse existing definitions. The two 2027 previews remain incomplete and are excluded from completion totals. Eighth Edition also gains its printed Giant Badger so the catalog distinguishes the card from the token Greensleeves creates. The 11,295 set entries cover standard-size cards, including basic lands. The 90 Planechase cards and 40 Archenemy schemes use separate games and are outside this change.

## Review guide

- The first commit registers products and reprints. The following commits add cards in release groups along with scenario tests. Shared fixes cover attack history, trigger context, temporary casting permissions, mana payments, tokens and multiplayer choices.
- Set Completion gains 12 product listings and updated Star Trek Commander data. The client shows new counters and enforces minimum card types and single-source counter costs.
- For the generated coverage resources, use `git diff --histogram` to see the twelve additions and the Star Trek Commander refresh. The other existing rows are unchanged.
- The AI changes cover timing, target choice and evaluating sequences of effects. The reading baseline stays unchanged.
- Updated first-party ratings for 112 cards in NCC, NEC and PZ2. Seven reuse existing ratings and the other 105 are estimates based on the project's Limited scale.
- The reference game's recorded actions include the new foretell price option. Removing only the 14 default-valued fields from the replay reproduced the old action stream digest. The outcome stayed the same. The historical saved-game tests also check new fields against explicit values while retaining the old fixtures.

<details>
<summary>Coverage by set</summary>

| Set | Product | Registered names | New definitions¹ |
| --- | --- | ---: | ---: |
| CMA | Commander Anthology | 289 | 0 |
| CM2 | Commander Anthology Volume II | 279 | 0 |
| ZNC | Zendikar Rising Commander | 140 | 6 |
| CMR | Commander Legends | 531 | 133 |
| KHC | Kaldheim Commander | 119 | 12 |
| AFC | Forgotten Realms Commander | 275 | 63 |
| MIC | Midnight Hunt Commander | 149 | 30 |
| VOC | Crimson Vow Commander | 150 | 36 |
| NEC | Neon Dynasty Commander | 139 | 27 |
| NCC | New Capenna Commander | 350 | 85 |
| CLB | Commander Legends: Battle for Baldur's Gate | 651 | 299 |
| DMC | Dominaria United Commander | 192 | 46 |
| 40K | Warhammer 40,000 Commander | 286 | 162 |
| BRC | The Brothers' War Commander | 176 | 28 |
| SCD | Starter Commander Decks | 337 | 1 |
| ONC | Phyrexia: All Will Be One Commander | 144 | 23 |
| MOC | March of the Machine Commander | 338 | 66 |
| LTC | Tales of Middle-earth Commander | 341 | 85 |
| CMM | Commander Masters | 737 | 67 |
| WOC | Wilds of Eldraine Commander | 143 | 27 |
| WHO | Doctor Who | 318 | 190 |
| LCC | The Lost Caverns of Ixalan Commander | 313 | 44 |
| MKC | Murders at Karlov Manor Commander | 304 | 49 |
| PIP | Fallout | 336 | 0 |
| OTC | Outlaws of Thunder Junction Commander | 306 | 44 |
| M3C | Modern Horizons 3 Commander | 320 | 64 |
| BLC | Bloomburrow Commander | 312 | 0 |
| DSC | Duskmourn: House of Horror Commander | 306 | 37 |
| FDC | Foundations Commander | 317 | 1 |
| DRC | Aetherdrift Commander | 163 | 18 |
| TDC | Tarkir: Dragonstorm Commander | 373 | 25 |
| FIC | Final Fantasy Commander | 339 | 102 |
| EOC | Edge of Eternities Commander | 171 | 15 |
| ECC | Lorwyn Eclipsed Commander | 153 | 26 |
| SOC | Secrets of Strixhaven Commander | 375 | 62 |
| MSC | Marvel Super Heroes Commander | 616 | 383 |
| FRC | Reality Fracture Commander | 87 | 16 |
| MBC | Mystery Booster Commander Edition | 80 | 70 |
| TRC | Star Trek Commander | 336 | 159 |
| NAC | Nauctis: The Sunken Realm Commander (preview) | 3 | 2 |
| MDC | Darkhold Destiny Commander (preview) | 1 | 1 |
| | **Total** | **11,295** | **2,504** |

¹ A shared card counts once, under the first product in this list that needed it. Its definition lives with its earliest supported printing.

</details>

## Verification

- Rebased onto `21d130b59`, including #5378 and #5380. The branch reuses upstream’s Mindless Automaton and its Commander reprints.
- After rebasing, 708 distinct JVM checks passed across the targeted runs, including reruns of all 11 updated snapshot comparisons and the AI reading audit. The tests exercise equal-price casting choices, offering, evoke, replicate, zone changes and attack history. All nine eras and the game server compiled. The client production build, 1,690 Vitest tests and `git diff --check` passed.
- Before rebasing, `just loop-gate` passed across all nine eras, SDK, tooling, rules engine, AI, game server, card validation and TypeScript. The XML reports show 46,272 passed, 23 skipped and zero failures. I used two Gradle workers and extended test timeouts after a corpus-wide check exceeded 120 seconds.
- The gym server packaged successfully before rebasing. The full gate was left to CI after the rebase.
- A Scryfall comparison found all 11,295 in-scope entries and no missing reprints or duplicate definitions for the 2,504 additions.
- Two separate backlog checks still report existing discrepancies on main. The Star Trek base set (TRK) has stale counts, and several implementation checklists are out of sync. I left unrelated checklists untouched.

<details>
<summary>SDK surface and usage</summary>

The SDK surface baseline has 37 new entries. The SDK report flags SelectionRestriction.DistinctCardTypesAtLeast and TotalPowerAtLeast as sharing a shape. The first counts the union of card types and the second sums power.

Families with at least 10 leaves, largest first.

| Family | Leaves | Used by no card | Used by 1–2 cards | Share 1–2 | Leaves covering 90% of uses |
|---|---|---|---|---|---|
| `Effect` | 424 | 13 | 115 | 27% | 45 |
| `StaticAbility` | 236 | 0 | 88 | 37% | 32 |
| `EventPattern` | 122 | 5 | 36 | 29% | 16 |
| `CardPredicate` | 120 | 1 | 31 | 25% | 29 |
| `StatePredicate` | 119 | 1 | 40 | 33% | 41 |
| `Condition` | 113 | 4 | 37 | 32% | 15 |
| `DynamicAmount` | 71 | 0 | 14 | 19% | 10 |
| `ReplacementEffect` | 65 | 0 | 27 | 41% | 15 |
| `KeywordAbility` | 51 | 1 | 2 | 3% | 26 |
| `EffectTarget` | 39 | 2 | 6 | 15% | 6 |
| `ManaRestriction` | 39 | 2 | 16 | 41% | 21 |
| `Player` | 35 | 0 | 4 | 11% | 7 |
| `AbilityCost` | 33 | 0 | 9 | 27% | 4 |
| `Duration` | 32 | 4 | 12 | 37% | 7 |
| `CostReductionSource` | 29 | 1 | 14 | 48% | 1 |
| `EntityNumericProperty` | 24 | 1 | 9 | 37% | 4 |
| `CostAtom` | 23 | 0 | 4 | 17% | 5 |
| `CardSource` | 21 | 0 | 2 | 9% | 5 |
| `ProtectionScope` | 21 | 1 | 13 | 61% | 6 |
| `SpellCastPredicate` | 21 | 0 | 9 | 42% | 10 |
| `ControllerPredicate` | 18 | 4 | 3 | 16% | 5 |
| `AdditionalCost` | 16 | 0 | 4 | 25% | 1 |
| `ManaColorSet` | 13 | 1 | 6 | 46% | 6 |
| `CostModification` | 12 | 0 | 3 | 25% | 3 |
| `SelectionRestriction` | 12 | 0 | 5 | 41% | 7 |
| `ActivationRestriction` | 11 | 0 | 1 | 9% | 6 |
| `SuccessCriterion` | 11 | 1 | 3 | 27% | 5 |
| `TargetRequirement` | 11 | 1 | 0 | 0% | 3 |
| `AttackPredicate` | 10 | 0 | 4 | 40% | 5 |
| `IterationSpace` | 10 | 0 | 5 | 50% | 3 |
| `SpellCostTarget` | 10 | 0 | 3 | 30% | 3 |
| `WardCost` | 10 | 0 | 5 | 50% | 3 |

Across all families: 566 of 1935 leaves (29%) are used by 1–2 cards.

</details>

## Review notes

- The AI report still marks 148 new cards as partially understood. Those gaps fall in effect families already present in the audit.
- Name and printing coverage measures registration. Scenario tests exercise selected interactions. I did not play every card or run a live multiplayer match.
- Commander color choices for The Prismatic Piper, Faceless One, and Clara Oswald can be supplied by the engine or inferred from deck colors. There is no dedicated browser picker. The editor's color filter can hide legal cards under special deck rules.
- Please check simultaneous Rod of Absorption casts, the order of Hakbal's explores, Grell Philosopher copying externally granted abilities, and Forger's Foundry leaving play. The Fourth Doctor can count a historic play made through a different permission.
- Normal Commander play is the target. Planechase and Archenemy aren't implemented here. The two preview sets have only four known entries between them.

## Client checks

I opened What's New and exercised Winter's card-type minimum, skipping and submitting a legal selection in the running client. The decision came from a local fixture.

![Commander news](https://raw.githubusercontent.com/rappz/argentum-engine/acc9cc251b30ed58448f1585446c0d752013b066/Commander.png)

![Winter selection fixture](https://raw.githubusercontent.com/rappz/argentum-engine/acc9cc251b30ed58448f1585446c0d752013b066/Winter.png)

The counter check used the client’s GameCard component with sample data. Each badge was checked individually.

![Commander counter badges](https://raw.githubusercontent.com/rappz/argentum-engine/e0f2fda2d7d502fa8c4a0fc31433b840e5c13dd0/Counters.png)

Implemented with GPT 6.3 Astra High.
