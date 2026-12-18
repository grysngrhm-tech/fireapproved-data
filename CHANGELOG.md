# Changelog

Snapshots of the structured data published by
[FireApproved.com](https://fireapproved.com). The live site is always the
source of truth; each entry here says what changed in the mirror.

Versions are dated snapshots (`YYYY.MM.DD`), matching `version` in
`datapackage.json` and `dataset.jsonld`.

## v2.1.0 (2026.12.18) — Core 4 Citation Pillars (`us-wildfire-law` 7-Table Expansion & Arc 4–5 Corpus)

Additive release under JSON & data-mirror contract **`v2.0.0`** (`schemaVersion: 2`),
graduating **`us-wildfire-law`** to our 4th external Citation Pillar with a new 7th
self-contained `wui-requirements` table and starter notebook alongside expanded
Arc 4 + Arc 5 statutory and plant-source coverage:

- **`us-wildfire-law` (Expanded 7 Typed Tables + Starter Notebook)** — Covers all
  `51` US states/DC and `119` earned local jurisdictions (`1,028` total rows across
  7 RFC-4180 CSV + lossless JSONL tables + validated MLCommons Croissant 1.1):
  - `construction-applications.{csv,jsonl}`: **`62 → 93`** (`+31` adopted county/city/FPD WUI construction codes across CA, CO, UT, NV, OR, MT, NM, AZ);
  - `defensible-space.{csv,jsonl}`: **`38 → 89`** (`+51` decoupled defensible-space & fuel-modification statutes);
  - `authorities.{csv,jsonl}`: **`10 → 31`** (`+21` G8 Fire Protection Districts & regional authorities);
  - `insurance-programs.{csv,jsonl}`: **`43`** wildfire insurance credit frameworks, FAIR Plans / residual markets, grants, and disclosures;
  - `local-plant-law.{csv,jsonl}`: **`341 → 460`** (`+119` rows adding Jackson County OR + Montecito FPD, Rancho Santa Fe FPD, Moraga-Orinda FD, and San Rafael FD authority-grain lists);
  - `jurisdiction-reviews.{csv,jsonl}`: **`159`** G6 primary-sourced `sourced-none` review receipts completing the `51/51 × 6` state floor;
  - **`wui-requirements.{csv,jsonl}` (NEW 7th table):** **`153`** primary-cited WUI building-component requirements across CWUIC, IWUIC (2018/2021/2024), Colorado CWRC 2025, Oregon ORSC R327, local WUI codes, and IBHS Wildfire Prepared Home — resolving every `requirementIds[]` foreign key in `construction-applications.jsonl`;
  - **`explore-us-wildfire-law.ipynb` (NEW):** Runnable starter Jupyter notebook demonstrating 51-state coverage, typed G7 remodel triggers, authority joins, local plant bans, and WUI requirements analysis.
- **`plants-evidence`** — Expanded primary source registry from **`210 → 219`** sources (`+9` local/FPD/botanical authorities including `rhs-plant-finder`, `jackson-county-or`, and 4 California FPD plant lists) across `3,848` taxa and `30,242` cited evidence rows.
- **`us-wui-ordinances`** — Strictly tracker-only (`125` primary-cited ordinances across `25` states and **`74 → 76`** earned local jurisdictions, with `recordId` links to `us-wildfire-law`).
- **`osfm-bml-censuses`** — Unchanged frozen `276`-listing / `16`-category CAL FIRE OSFM BML census with verified Croissant 1.1 digests.

## v2.0.0 (2026.12.18) — JSON v2 Contract & `us-wildfire-law` Statutory Dataset

Major data contract release (`DATA_CONTRACT_VERSION = "2.0.0"`, `schemaVersion: 2`)
introducing the typed national statutory dataset **`us-wildfire-law`** generated
directly from primary-cited YAML collections alongside refreshed `plants-evidence`,
tracker-only `us-wui-ordinances`, and `osfm-bml-censuses`:

- **`us-wildfire-law` (NEW v2.0.0)** — Six typed RFC-4180 CSV + ISO-date JSONL
  tables with an MLCommons Croissant 1.1 manifest covering all `51` states/DC and
  `81` local jurisdictions:
  - `construction-applications.{csv,jsonl}` (`62` building-code adoptions, including
    typed G7 local remodel/reroof/sale amendment triggers);
  - `defensible-space.{csv,jsonl}` (`38` decoupled defensible-space records with
    zone conditions and `crossParcelDuty` rules);
  - `insurance-programs.{csv,jsonl}` (`43` wildfire insurance credit frameworks,
    FAIR Plans/residual markets, disclosures, and grants);
  - `authorities.{csv,jsonl}` (`10` regional planning agency & fire-protection
    district overlays, including bi-state TRPA and Columbia River Gorge NSA);
  - `local-plant-law.{csv,jsonl}` (`341` place- and authority-grain local
    planting-law assertions across `6` local jurisdictions + `TRPA`);
  - `jurisdiction-reviews.{csv,jsonl}` (`159` explicit G6 `sourced-none`
    review receipts backing the `51/51 × 6` state floor).
- **`plants-evidence`** — Expanded to **`3,848` taxa**, **`30,242` evidence
  rows**, and **`210` registered primary sources** (adding CT/NM state lists,
  Malibu, San Diego, TRPA, and August 2026 LA County Fuel Modification Guidelines
  v4 & Palms v3).
- **`us-wui-ordinances`** — Strictly tracker-only (`125` ordinances across `25`
  states and `74` local jurisdictions, with `recordId` links to `us-wildfire-law`).
- **`osfm-bml-censuses`** — Retained as the pure `276`-listing / `16`-category
  CAL FIRE OSFM BML census with refreshed Croissant 1.1 digests.

## 2026.12.15 — Core 3 Citation Pillars

Refocused the public CC BY 4.0 mirrors around three high-authority,
primary-sourced scientific and statutory citation pillars — with evergreen
Zenodo Concept DOIs, validated MLCommons Croissant 1.1 manifests, and starter
Jupyter notebooks for every dataset:

- **`plants-evidence` (v2)** — [Concept DOI 10.5281/zenodo.22099745](https://doi.org/10.5281/zenodo.22099745)
  · [Hugging Face](https://huggingface.co/datasets/fireapproved/plants-evidence)
  · [Kaggle](https://www.kaggle.com/datasets/fireapproved/plants-evidence):
  Expanded to **3,848 taxa**, **30,240 flammability evidence rows** across
  **204 registered primary sources** (`90.7%` SHA-256 archived), plus two new
  flat companion tables: **`plants-feis.csv`** (`1,081` USFS FEIS fire-ecology
  assertions across `430` species) and **`plants-maintenance.csv`** (`1,302`
  source-attributed maintenance assertions across `1,058` plants). Strictly
  scoped `plants-evidence.jsonl` (`-25.4%`, `22.8 MB`) to taxonomy,
  flammability evidence & traits, FEIS, and maintenance; horticultural Swap My
  Yard traits, cultivar aliases, verified photographs, and record essays remain
  exclusively on FireApproved.com.
- **`us-wui-ordinances` (NEW v1)** — [Concept DOI 10.5281/zenodo.25277511](https://doi.org/10.5281/zenodo.25277511)
  · [Hugging Face](https://huggingface.co/datasets/fireapproved/us-wui-ordinances)
  · [Kaggle](https://www.kaggle.com/datasets/fireapproved/us-wui-ordinances):
  Graduated the 5-row Oregon R327 subset into a national tracker of **125
  primary-cited US state and local WUI building-code, defensible-space, Zone 0,
  and hazard-mapping ordinances** across `23` states and `50` local/regional
  jurisdictions (`us-wui-ordinances.csv` + lossless `us-wui-ordinances.jsonl`).
- **`osfm-bml-censuses`** — [Concept DOI 10.5281/zenodo.22099755](https://doi.org/10.5281/zenodo.22099755)
  · [Hugging Face](https://huggingface.co/datasets/fireapproved/osfm-bml-censuses)
  · [Kaggle](https://www.kaggle.com/datasets/fireapproved/osfm-bml-censuses):
  Retained as the pure frozen 276-listing / 16-category CAL FIRE OSFM census;
  refreshed Croissant 1.1, README, and added starter EDA notebook
  `explore-osfm-bml.ipynb`.
- **Hygiene:** Stripped deleted Wikidata Q-IDs (`Q141177673`/`Q141177780`),
  switched `CITATION.cff` and READMEs to evergreen Concept DOIs, and added
  reproducible starter notebooks across all three datasets.

## 2026.08.25 (published copies)

The two submitable datasets now have live registry records. The GitHub
release tag `v2026.08.25` remains the version pin; these URLs cite that
snapshot. `r327-adoption` is not minted standalone. Zenodo's
GitHub-release webhook was not enabled (that would have been a third
overlapping DOI).

- Plants: [10.5281/zenodo.22099746](https://doi.org/10.5281/zenodo.22099746)
  · [huggingface.co/datasets/fireapproved/plants-evidence](https://huggingface.co/datasets/fireapproved/plants-evidence)
  · [kaggle.com/datasets/fireapproved/plants-evidence](https://www.kaggle.com/datasets/fireapproved/plants-evidence)
- OSFM BML censuses:
  [10.5281/zenodo.22099756](https://doi.org/10.5281/zenodo.22099756)
  · [huggingface.co/datasets/fireapproved/osfm-bml-censuses](https://huggingface.co/datasets/fireapproved/osfm-bml-censuses)
  · [kaggle.com/datasets/fireapproved/osfm-bml-censuses](https://www.kaggle.com/datasets/fireapproved/osfm-bml-censuses)

## 2026.08.25

**The export became reproducible.** Previously the evidence rows attributed
every verdict to a source slug — `bardon-2005`, `apsvic` — and the mirror
shipped nothing explaining what those were. Since a classification is computed
from each source's `tier`, `evidenceKind` and `lineage`, none of which were
included, the README's claim that you could "recompute or re-weigh it
yourself" was not actually keepable. The source registry now ships, and it is.

Added:

- `datasets/plants-evidence/plant-sources.csv` and `.json` — all 112
  registered sources with publisher, region, tier, evidence kind, lineage,
  editions and scale notes. Join on `source`.
- `datasets/plants-evidence/plants-evidence.csv` — 26,878 evidence rows
  flattened into one loadable table, each carrying the plant's canonical URL.
  The `.jsonl` stays as the lossless twin.
- `datasets/osfm-bml-censuses/` — 276 OSFM Building Materials Listing entries
  across 16 category codes. The mirror previously carried only the 15-row 8165
  vent census, one of sixteen, so the materials half was effectively
  unpublished.
- `datapackage.json` (Frictionless) and `dataset.jsonld` (schema.org
  `DataCatalog`, which is what Google Dataset Search reads).
- `datasets/plants-evidence/croissant.json` and
  `datasets/osfm-bml-censuses/croissant.json` — Croissant 1.1, generated
  from `scripts/build-data-mirror.mjs` and validated with `mlcroissant
  validate --jsonld` (exit 0). Hugging Face and Kaggle read this format.
  `r327-adoption` has none; it is too thin for a standalone dataset page.
- `LICENSE` — the CC BY 4.0 legal code, fetched from
  creativecommons.org, so GitHub can detect the licence. `LICENSE.md`
  remains the human summary.
- Dataset README file tables now list `croissant.json`. `CITATION.cff`
  lead author is FireApproved.com (Grayson Graham remains as the person).
- A documented column reference for every field, including the two distinct
  meanings of `original`.

Changed:

- Plant records 2,123 → 3,801; evidence rows 5,008 → 26,878.
- The mirror is now rebuilt from the built site by
  `scripts/build-data-mirror.mjs` in the fireapproved-com repository, rather
  than assembled by hand.

Removed:

- `datasets/osfm-8165-vents/` — superseded by `osfm-bml-censuses`, which
  contains it. Nothing external referenced it.

## 2026.08.24

Initial mirror: `r327-adoption`, `osfm-8165-vents`, `plants-evidence`
(2,123 records / 5,008 evidence rows), CC BY 4.0.
