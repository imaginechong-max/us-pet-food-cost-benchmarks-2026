# U.S. Pet Food Cost & Calorie Benchmarks (2026)

### Key Findings (December 2026)

Comparing dog and cat diets strictly on **cost per 1,000 kcal** and **NRC/WSAVA Resting Energy Requirement** (`RER = 70 × weight_kg^0.75`) removes marketing distortion across kibble, wet cans, and fresh-cooked delivery subscriptions. This open dataset covers **13 dog food options** and **15 cat food options** priced in USD as of December 2026.

- **Structured dataset:** [`benchmarks/pet-feeding-costs-2026.json`](benchmarks/pet-feeding-costs-2026.json)
- **Boundary notice:** Mathematical calorie and grocery budget reference only — **not veterinary medical advice or therapeutic diet guidance**. Individual metabolic needs vary by up to ±50%.

### NRC / WSAVA Energy Multipliers (MER = RER × Factor)

#### Dogs
| Life Stage / Activity | Multiplier |
| :--- | :---: |
| Puppy 0–4m | `3x` |
| Puppy 4–12m | `2x` |
| Neutered Adult | `1.6x` |
| Intact Adult | `1.8x` |
| Inactive / Prone | `1.3x` |
| Weight Loss | `1x` |
| Active / Working | `2.2x` |

#### Cats
| Life Stage / Activity | Multiplier |
| :--- | :---: |
| Kitten | `2.5x` |
| Indoor Neutered | `1.2x` |
| Intact Adult | `1.4x` |
| Inactive / Prone | `1x` |
| Weight Loss | `0.85x` |
| Active / Outdoor | `1.6x` |

### Canine Diet Cost Comparison (40-lb Reference Tier, USD/Month)

| Brand | Diet Type | $/1,000 kcal | 100% Monthly | 50% Half-Fresh | 25% Topper |
| :--- | :--- | :---: | :---: | :---: | :---: |
| The Farmer's Dog | fresh-cooked | $9.85 | $268 | $134 | $67 |
| Ollie (Fresh) | fresh-cooked | $7.01 | $207 | $114 | $57 |
| Spot & Tango (Fresh) | fresh-cooked | $7.60 | $215 | $112 | $58 |
| Spot & Tango (UnKibble) | air-dried | $4.50 | $135 | $70 | $36 |
| Nom Nom | fresh-cooked | $8.15 | $236 | $122 | $62 |
| Sundays for Dogs | air-dried | $7.25 | $216 | $112 | $57 |
| We Feed Raw | raw | $5.45 | $162 | $85 | $43 |
| Freshpet (Retail Rolls) | fresh-cooked | $5.25 | $162 | $82 | $42 |
| Maev | raw | $9.40 | $278 | $141 | $72 |
| Purina Pro Plan (Adult Dry) | kibble | $1.44 | $43 | — | — |
| Hill's Science Diet (Adult Dry) | kibble | $1.85 | $55 | — | — |
| Blue Buffalo (Life Protection) | kibble | $1.65 | $49 | — | — |
| Kirkland Signature (Costco Dry) | kibble | $0.58 | $17 | — | — |

### Feline Diet Cost Comparison (10-lb Reference Tier, USD/Month)

| Brand | Diet Type | $/1,000 kcal | 100% Monthly |
| :--- | :--- | :---: | :---: |
| Smalls | fresh-cooked | $17.50 | $115 |
| Raised Right Cat | fresh-cooked | $19.30 | $129 |
| Viva Raw Cat | raw | $11.40 | $76 |
| Freshpet Vital Cat | fresh-cooked | $10.10 | $68 |
| Nom Nom (Cat) | fresh-cooked | $0.00 | $0 |
| KatKin | fresh-cooked | $12.20 | $82 |
| Untamed | wet | $12.80 | $85 |
| Friskies Paté (5.5 oz Can) | wet | $5.59 | $37 |
| Fancy Feast Classic Paté (3 oz) | wet | $9.11 | $61 |
| Tiki Cat (2.8 oz Can) | wet | $20.53 | $137 |
| Weruva Classic (3 oz Can) | wet | $28.46 | $190 |
| Purina Pro Plan Wet (3 oz Can) | wet | $19.41 | $130 |
| Purina ONE (Cat Dry) | kibble | $1.50 | $10 |
| Purina Pro Plan (Cat Dry) | kibble | $2.35 | $16 |
| Hill's Science Diet (Cat Dry) | kibble | $2.80 | $19 |

### License & Reference

- **License:** CC BY 4.0
- **Interactive calorie & budget tool:** https://petfoodledger.com
- **Data feedback:** contact@petfoodledger.com
