# What early drug development costs: 146 contracts of US agencies

Labs, manufacturers and clinics rarely print what they charge to bring a drug to its first trial in people. The US government orders the same work and publishes what it pays. This dataset lists those contracts one by one, from tests in the dish to the end of a first trial, with what each one bought.

**Records read: 2026-12-24** · 146 contracts · $147,567,932 · started 2010 to 2026

| File | What it holds |
|---|---|
| [`data/contracts.csv`](data/contracts.csv) / [`json`](data/contracts.json) | One row per contract: the kind of work, what was bought, who did it, which agency paid, first and last year, dollars paid, the same in prices of 2024, the award number and a link to the official record |
| [`data/kinds-of-work.csv`](data/kinds-of-work.csv) / [`json`](data/kinds-of-work.json) | One row per kind of work with four contracts or more: lowest, lower quarter, middle, upper quarter and highest, and the middle in prices of 2024 |

## The middle of each kind of work

| Work | Contracts | Lowest | Middle | Highest | Middle in prices of 2024 |
|---|---|---|---|---|---|
| [ADME panel](https://labweave.co/labs/testing/adme-panel) | 7 | $21,880 | **$38,250** | $157,158 | $39,378 |
| [Permeability test (Caco-2 or PAMPA)](https://labweave.co/labs/testing/permeability) | 4 | $15,660 | **$25,340** | $51,200 | $30,026 |
| [CYP inhibition test](https://labweave.co/labs/testing/cyp-inhibition) | 5 | $21,880 | **$28,052** | $65,760 | $30,068 |
| [hERG test](https://labweave.co/labs/testing/herg) | 6 | $28,052 | **$32,738** | $39,144 | $44,650 |
| [PK study in animals](https://labweave.co/labs/testing/pk-study) | 20 | $4,130 | **$24,472** | $168,375 | $25,595 |
| [IND-enabling study package](https://labweave.co/labs/safety-studies/ind-enabling-studies) | 9 | $1,189,391 | **$1,759,706** | $2,805,430 | $2,266,325 |
| [Dose range finding study](https://labweave.co/labs/safety-studies/dose-range-finding-study) | 5 | $62,550 | **$141,107** | $333,044 | $186,753 |
| [Phase 1 trial](https://labweave.co/labs/drug-development/phase-1-trial) | 13 | $1,364,884 | **$2,505,456** | $4,686,999 | $2,505,456 |
| [Bioequivalence study](https://labweave.co/labs/drug-development/bioequivalence-study) | 6 | $744,067 | **$1,386,145** | $1,845,195 | $1,446,778 |
| [GMP batch of a small molecule or peptide](https://labweave.co/labs/drug-development/gmp-manufacturing) | 16 | $84,931 | **$316,591** | $1,725,000 | $367,780 |
| [Viral vector](https://labweave.co/labs/drug-development/viral-vector-manufacturing) | 12 | $198,308 | **$466,750** | $803,500 | $520,090 |
| [Antibody or other protein](https://labweave.co/labs/drug-development/antibody-manufacturing) | 7 | $400,000 | **$4,417,445** | $17,241,407 | $5,420,155 |
| [Vaccine lot for a trial](https://labweave.co/labs/drug-development/vaccine-manufacturing) | 11 | $131,255 | **$419,873** | $4,683,305 | $432,257 |
| [Smaller trial in people](https://labweave.co/labs/drug-development/phase-1-trial) | 11 | $96,000 | **$364,672** | $1,214,305 | $466,684 |
| [Storage (stability) tests alone](https://labweave.co/labs/drug-development/gmp-manufacturing) | 4 | $45,200 | **$51,609** | $62,100 | $59,773 |

## Whole programs, up to the end of the first trial

The middle of each step, added up. The team, patents and failed compounds come on top.

| Drug | As paid | In prices of 2024 |
|---|---|---|
| Small molecule or peptide | $4.6 million | $5.2 million |
| Antibody | $8.7 million | $10.2 million |
| Gene or cell therapy | $4.7 million | $5.3 million |
| Vaccine | $4.7 million | $5.2 million |
| Copy of a drug that exists | $1.7 million | $1.8 million |

[Add up your own steps](https://labweave.co/labs/drug-development/budget).

## How it was made

- The contracts come from [USAspending.gov](https://www.usaspending.gov). We searched for each kind of work, by its usual names, among contracts since October 2008.
- What a contract bought was read from its description and filed one by one under one kind of work, or several where the description names them. A contract stays out when its description names no clear work.
- For making a drug and for trials in people, contracts that were paid only in part are left out too.
- `usd` is what the agency has obligated on the whole contract. One contract can hold more than one thing, such as a batch and its storage tests. The description says what could be read.
- `usd_in_prices_of_2024` raises that sum by US consumer prices from the contract's first year to 2024 ([World Bank](https://data.worldbank.org/indicator/FP.CPI.TOTL?locations=US)). A newer contract stays as it is.
- Names of private persons are left out.

## What it can't tell you

- It is no random sample. Agencies buy for their own programs, so cancer, infections, pain and rare diseases are common.
- Agencies often buy through a large contractor, who adds a part for itself. A company that orders directly can pay less.
- No contract for safety studies says that it was for an antibody, a virus or a vaccine.

A number that looks wrong is worth an issue here.

## Cite and license

Labweave. *What early drug development costs: contracts of US agencies* [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25586292](https://doi.org/10.5281/zenodo.25586292)

The compiled data and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Names of US companies on records from before 4 April 2022 come from Dun & Bradstreet (D&B). Labweave is not connected to the agencies or the companies in it.

## Related Labweave open data and registries

- [Compare labs across 44 experiments (pricing, turnaround, accepted samples)](https://labweave.co/labs/compare)
- [Q1 2027 Lab Pricing Summary (Zenodo DOI 10.5281/zenodo.25637917)](https://doi.org/10.5281/zenodo.25637917)
- [ELIXIR bio.tools Lab Comparator (labweave_lab_comparator)](https://bio.tools/labweave_lab_comparator)
- [FAIRsharing open database record (9566)](https://fairsharing.org/9566)

## AI Experiment Validation Planner, Python/R CLI & Colab Notebook

Turn an AI prediction or computational biology finding into an ordered wet-lab validation plan matched to 226 US and European commercial CROs and university core facilities with published indicative prices, typical turnarounds, and prefilled quote links:

- Interactive web planner (free, no account): https://labweave.co/labs/plan
- Python CLI (`pip install git+https://github.com/founden-bot/labweave-mcp.git`), R client, Google Colab notebook & keyless MCP server (v0.1.0, MIT): https://github.com/founden-bot/labweave-mcp
- Zenodo Software DOI: https://doi.org/10.5281/zenodo.25647998 | ELIXIR bio.tools: https://bio.tools/labweave_validation_planner
- Self-serve Pro ($19/mo) and Lab Team ($59/mo) plans for saved plans, Word/Excel grant exports, and read-only lab share links: https://labweave.co/pricing#plans


## Q1 2027 Commercial CRO Directory (306 US & European Labs)

- Compare all 306 verified commercial CROs across 14 experiment areas (published prices, stated turnaround, GLP/GMP/ISO standards, accepted samples): https://labweave.co/labs/commercial?utm_source=github
- Request scoped quotes via free mutual-consent matching (shared only with labs you approve; direct quotes, you keep 100% of IP): https://labweave.co/labs/commercial?utm_source=github#quotes
- Open CSV & JSON dataset (CC BY 4.0, Zenodo v2): https://doi.org/10.5281/zenodo.25668798
- Commercial labs and CROs (free, non-exclusive referral terms): https://labweave.co/labs/for-providers?utm_source=github

## Related Q1 2027 Biotech Founder Dataset: Shared Wet-Lab Bench Rent (140 US & EU Incubators)

- **Open Dataset (CC BY 4.0 CSV & JSON):** [Zenodo DOI 10.5281/zenodo.25825373](https://doi.org/10.5281/zenodo.25825373) · [Interactive Cluster Benchmark (GitHub Pages)](https://founden-bot.github.io/labweave-mcp/q1-2027-biotech-wet-lab-space.html)
- **Live 140-Facility Shared Wet-Lab Directory:** [labweave.co/labs/space](https://labweave.co/labs/space?utm_source=github&utm_medium=readme&utm_campaign=q1_2027_biotech_space)
- **Compare Rent vs. Outsourcing ($29 Verified Facility Shortlist .xlsx + Free 3-Lab Core/CRO Sample):** [labweave.co/labs/compare/shortlist](https://labweave.co/labs/compare/shortlist?utm_source=github&utm_medium=readme&utm_campaign=q1_2027_biotech_space)

## Q1 2027 Companion Benchmarks & Interactive Tools (Labweave)
- **Full Q1 2027 Biotech Commercial Labs (385), Core Rates (3,931), LIMS Contracts (289), and Preclinical Safety CSVs + Python Quote Benchmarker:** https://founden-bot.github.io/biotech-lab-rates-2027/ ([GitHub repo](https://github.com/founden-bot/biotech-lab-rates-2027))
- **Interactive Commercial Lab & Core Facility Excel Shortlist Builder (free 3-lab sample):** https://labweave.co/labs/compare/shortlist
- **LIMS & Lab Software Public Contract Benchmark (260 US + 29 EU public awards, median $26,262/yr):** https://labweave.co/labs/software
- **Keyless Remote MCP Endpoint (Claude, Cursor, scientific agents):** `https://labweave.co/api/mcp`
