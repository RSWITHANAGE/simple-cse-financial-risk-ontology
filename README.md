# cse-financial-risk-ontology

> A formal OWL 2 knowledge base modelling financial risk relationships between CSE-listed stocks, sectors, and risk factors — with automated reasoning via HermiT.

---

## Overview

This ontology encodes the structure of financial risk on the **Colombo Stock Exchange (CSE)** as a machine-readable OWL 2 knowledge base. It models named stocks (ComBank, HNB, Dialog), their risk exposures (Market, Liquidity, Credit), sector memberships (Banking, Telecom), and price-based classifications — then uses a Description Logic reasoner to automatically classify individuals into defined categories without manual labelling.

Built and validated in **Protégé 5.x** with the **HermiT 1.4** reasoner.

---

## Ontology IRI

```
http://www.cse.lk/ontologies/simple
```

---

## Class Hierarchy

```
owl:Thing
└── Stock
│   ├── NamedStock
│   │   ├── ComBankStock
│   │   ├── HNBStock
│   │   └── DialogStock
│   ├── RiskyStock          ← Defined (equivalent class)
│   ├── NonRiskyStock       ← Defined (complement of RiskyStock)
│   ├── SafeStock           ← Defined (allValuesFrom)
│   ├── HighPriceStock      ← Defined (datatype restriction ≥ 500 LKR)
│   ├── DiversifiedStock    ← Defined (minCardinality 2 risks)
│   └── SriLankanStock      ← Defined (hasValue SriLanka)
├── RiskFactor  [disjoint with Stock, Sector]
│   ├── MarketRisk
│   ├── LiquidityRisk
│   └── CreditRisk
├── Sector  [disjoint with Stock, RiskFactor]
│   ├── BankingSector
│   └── TelecomSector
├── RiskLevel  (value partition: HighRisk | MediumRisk | LowRisk)
└── Country
```

---

## Object Properties

| Property | Domain → Range | Characteristics |
|---|---|---|
| `hasRisk` | Stock → RiskFactor | inverse of `isRiskOf` |
| `hasSector` | Stock → Sector | Functional, inverse of `isSectorOf` |
| `hasRiskLevel` | RiskFactor → RiskLevel | Functional |
| `isCorrelatedWith` | Stock → Stock | Symmetric |
| `outranks` | Stock → Stock | Asymmetric, Irreflexive |
| `hasCountryOfOrigin` | Stock → Country | — |

## Data Properties

| Property | Domain | Range |
|---|---|---|
| `hasPrice` | Stock | `xsd:decimal` (Functional) |

---

## Defined (Equivalent) Classes

These classes have **necessary and sufficient conditions** — the reasoner automatically classifies individuals into them:

| Class | Equivalent Expression | What it catches |
|---|---|---|
| `RiskyStock` | `Stock ∩ hasRisk some MarketRisk` | All stocks with market risk |
| `NonRiskyStock` | `Stock ∩ ¬RiskyStock` | Complement class |
| `SafeStock` | `Stock ∩ hasRisk only (LiquidityRisk ∪ CreditRisk)` | No market risk allowed |
| `HighPriceStock` | `Stock ∩ hasPrice some decimal[≥ 500]` | Stocks priced ≥ 500 LKR |
| `DiversifiedStock` | `Stock ∩ hasRisk min 2` | At least 2 distinct risk types |
| `SriLankanStock` | `Stock ∩ hasCountryOfOrigin value SriLanka` | Origin = Sri Lanka |

---

## Named Individuals

| Individual | Type | Price (LKR) | Inferred Classes |
|---|---|---|---|
| `ExampleComBank` | `ComBankStock` | 98.50 | RiskyStock, DiversifiedStock, SriLankanStock |
| `ExampleComBankV` | `ComBankStock` | 100.00 | RiskyStock, DiversifiedStock, SriLankanStock |
| `ExampleHNB` | `HNBStock` | 680.00 | RiskyStock, DiversifiedStock, HighPriceStock, SriLankanStock |
| `ExampleDialog` | `DialogStock` | 12.40 | RiskyStock, SriLankanStock |
| `SriLanka` | `Country` | — | — |

All four stock individuals are declared `owl:AllDifferent`.

---

## Disjoint Class Groups

- `ComBankStock`, `HNBStock`, `DialogStock` — mutually exclusive named stocks
- `CreditRisk`, `LiquidityRisk`, `MarketRisk` — mutually exclusive risk types
- `HighRisk`, `MediumRisk`, `LowRisk` — mutually exclusive risk levels
- `Stock`, `RiskFactor`, `Sector` — top-level disjoint branches

---

## Reasoner Inference Examples

**ExampleHNB** (HNBStock, price = 680.00, risks = CreditRisk + MarketRisk):
- ✅ Inferred as `RiskyStock` — has MarketRisk
- ✅ Inferred as `DiversifiedStock` — has ≥ 2 risk types
- ✅ Inferred as `HighPriceStock` — price ≥ 500 LKR
- ✅ Inferred as `SriLankanStock` — origin = SriLanka
- ❌ Not `SafeStock` — MarketRisk is present

**ExampleDialog** (DialogStock, price = 12.40, risks = MarketRisk only):
- ✅ Inferred as `RiskyStock`
- ❌ Not `DiversifiedStock` — only 1 risk type
- ❌ Not `HighPriceStock` — price < 500 LKR

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Protégé 5.x | Ontology authoring & visualisation |
| OWL 2 DL | Ontology language |
| HermiT 1.4 | OWL reasoner (consistency + classification) |
| Pellet | Alternative reasoner for validation |
| RDF/XML | Serialisation format |

---

## How to Open

1. Download and install [Protégé 5.x](https://protege.stanford.edu/)
2. `File → Open` → select the `.owl` file
3. Go to the **Reasoner** menu → select **HermiT**
4. Click **Start Reasoner** (`Ctrl+R`)
5. Browse the **Inferred Class Hierarchy** panel to see auto-classifications

---

## Key OWL Features Demonstrated

- ✅ Primitive classes with `someValuesFrom` and `allValuesFrom` restrictions
- ✅ Defined (equivalent) classes triggering automated classification
- ✅ Complement class (`NonRiskyStock = Stock AND NOT RiskyStock`)
- ✅ Datatype restriction on a data property (`hasPrice ≥ 500`)
- ✅ Value partition (`RiskLevel = HighRisk ∪ MediumRisk ∪ LowRisk`)
- ✅ `hasValue` restriction (`SriLankanStock`)
- ✅ Property characteristics: Functional, Symmetric, Asymmetric, Irreflexive, Inverse
- ✅ `owl:AllDisjointClasses` and `owl:AllDifferent` declarations

---

## Author

**RS Withanage** 
