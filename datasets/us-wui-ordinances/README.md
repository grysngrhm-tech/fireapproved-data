# US Wildland-Urban Interface (WUI) ordinances & code tracker

Primary-cited tracking dataset of **125 state and local
wildfire building-code, defensible-space, Zone 0, and hazard-mapping ordinances**
across **25 US states** and
**76 local jurisdictions**
(counties, cities, and fire districts), compiled by
[FireApproved.com](https://fireapproved.com/places/).

Every record cites its official statute, ordinance, municipal code chapter,
state rulemaking docket, or Community Wildfire Protection Plan (CWPP) with an
explicit verification date (`lastChecked`). Active ordinances, adopted rules
pending a future effective date, and pending proposals are strictly separated via
the `stage` field so proposals never contaminate active-code determinations.

> **Looking for normalized statutory tables?** As of contract `v2.0.0`,
> structured construction-code applications, defensible-space laws, state wildfire
> insurance programs, and special-district authorities live in their own typed
> dataset: [`datasets/us-wildfire-law/`](../us-wildfire-law/). This folder stays
> strictly focused on the rulemaking and ordinance lifecycle tracker.

- **Canonical pages:** https://fireapproved.com/places/ (state & local place briefings,
  each with a JSON twin at `/places/{state}.json` or `/places/{state}/{local}.json`)
- **Methodology:** https://fireapproved.com/methodology/
- **Records (`v2.0.0` / `v2026.12.18`):** 125 ordinances
  across 25 states and 76 local jurisdictions.
- **Published copies:** [Zenodo](https://doi.org/10.5281/zenodo.25277511) · [Hugging Face](https://huggingface.co/datasets/fireapproved/us-wui-ordinances) · [Kaggle](https://www.kaggle.com/datasets/fireapproved/us-wui-ordinances)

## Files

| File | What it is |
|---|---|
| `us-wui-ordinances.csv` | **Start here.** Flat table of all 125 tracked WUI ordinances with lifecycle stage, effective date, Zone 0 / fence rule, primary official source URL, and canonical FireApproved place URL. |
| `us-wui-ordinances.jsonl` | Lossless per-ordinance JSON records preserving all attached primary source citations (`sources[]`) and linked FireApproved requirement/guide references (`keyRequirements[]`). |
| `croissant.json` | MLCommons Croissant 1.1 metadata describing all CSV columns. |

## Columns — `us-wui-ordinances.csv`

| Column | Meaning |
|---|---|
| `ruleId` | Stable identifier for the tracked ordinance or rulemaking record |
| `placeId`, `parentPlaceId` | Normalized FireApproved jurisdiction id and parent state id |
| `regionGroup` | Regional grouping (`pacific-northwest`, `california`, `southwest`, `mountain-west`, `colorado-front-range`, `south-east`, etc.) |
| `jurisdictionName`, `jurisdictionKind` | Jurisdiction name and level (`state`, `county`, `city`, `fire-district`) |
| `title`, `ordinanceOrRef` | Ordinance title and official statute, code chapter, or ordinance number |
| `domain` | Regulatory domain (`building-code`, `defensible-space`, `zoning-map`, `insurance-disclosure`, etc.) |
| `stage`, `statusLabel` | Lifecycle stage (`active`, `adopted-pending-effective`, `proposed`, etc.) and short status label |
| `effectiveDate`, `nextMilestone` | Enacted effective date (ISO `YYYY-MM-DD`) and upcoming rulemaking milestone, where applicable |
| `zone0FenceRule` | Cited 0–5 foot Zone 0 perimeter or noncombustible fence rule, where enacted |
| `plainEnglishSummary` | Primary-sourced plain-language summary of scope and applicability triggers |
| `primarySourceTitle`, `primarySourcePublisher`, `primarySourceUrl` | First official primary source document, issuing authority, and URL |
| `sourceCount` | Total count of primary source citations preserved in `us-wui-ordinances.jsonl` |
| `lastChecked` | ISO date the official ordinance status was last verified |
| `placePage` | Canonical place briefing on FireApproved.com |

## What this is not

- **Not legal advice or a permit determination.** Local amendments, fire-district
  overlays, and parcel-level hazard maps govern; confirm with the authority
  having jurisdiction (AHJ) before permitting or specifying.
- **Not a claim that unlisted municipalities have no wildfire rules.** Every
  local row is earned by a verified primary source document.

**Citation:** FireApproved.com (2026). *US Wildland-Urban Interface (WUI) ordinances & code tracker*
(Version 2.0.0 / 2026.12.18) [Data set]. https://doi.org/10.5281/zenodo.25277511 — CC BY 4.0.

- **License:** CC BY 4.0 — see the repository [LICENSE](../../LICENSE.md).

The live site is the source of truth. This mirror is rebuilt from the primary
content collections by `scripts/build-data-mirror.mjs` in the fireapproved-com repository.

<!-- about:start -->

## About FireApproved.com

**Every wildfire plant list contradicts the next one, and almost none of them
say why.** One extension bulletin calls a shrub fire-resistant, the next calls
it a hazard, and neither shows its work.

[**FireApproved.com**](https://fireapproved.com) is where you find out what is
actually behind the advice. Look up a plant and you see every source that
rated it, the exact words each one used, when it was published — and where
they disagree, laid side by side instead of averaged into one anonymous
verdict you have to take on faith.

It covers the whole decision, not just the planting list:

- 📍 **[Places](https://fireapproved.com/places/)** — start with where you are.
  Briefings for all 51 US states/DC plus 119 local jurisdictions and 31 regional
  or fire-district authorities covering what adopted codes
  [actually say](https://fireapproved.com/requirements/) (153 primary-cited WUI
  requirements) alongside 125 tracked state and local WUI ordinances.
- 🌿 **[Plants](https://fireapproved.com/plants/)** — thousands of taxa with
  every cited rating, browsable [by genus](https://fireapproved.com/plants/genus/)
  or [by the source that rated it](https://fireapproved.com/plants/source/),
  grouped for a place on [Grow](https://fireapproved.com/grow/), paired with
  [Swap My Yard](https://fireapproved.com/grow/swap/) replacements and a free
  [embeddable plant lookup](https://fireapproved.com/embed/plant-check/) for
  Firewise committees.
- 🏠 **[Materials](https://fireapproved.com/materials/)** — the
  [vents](https://fireapproved.com/build/vents/), siding, decking, windows and
  roofing in our [curated catalog](https://fireapproved.com/materials/catalog/)
  that are actually listed and tested, with
  [standards](https://fireapproved.com/standards/) ([IWUIC](https://fireapproved.com/standards/iwuic/),
  [CAL FIRE BML](https://fireapproved.com/standards/cal-fire-bml/)) behind them
  and a [lapse log](https://fireapproved.com/materials/lapse-log/) for listings
  that have expired. [Build](https://fireapproved.com/build/) walks the house by
  assembly.
- 📚 **[Learn](https://fireapproved.com/learn/)** — plain-language answers,
  from [where to start](https://fireapproved.com/guides/hardening-ladder/) to
  [how to read a plant page](https://fireapproved.com/guides/how-to-read-a-plant-page/),
  with a [glossary](https://fireapproved.com/glossary/) for the terms the codes
  use and [the full guide index](https://fireapproved.com/guides/).
- 🔎 **[Findings](https://fireapproved.com/findings/)** — the places where a
  test result or a jurisdiction contradicts what everyone repeats.

**Start here:** [fireapproved.com](https://fireapproved.com) ·
[where you are](https://fireapproved.com/places/) ·
[the plant directory](https://fireapproved.com/plants/) ·
[the materials directory](https://fireapproved.com/materials/) ·
[how this is built](https://fireapproved.com/methodology/)

### Why this data is worth citing

The site issues no rating of its own. Every status is computed from cited
evidence by a published rule, and four properties make that reproducible:

1. **Every verdict keeps the source's own words** — its phrasing, its edition,
   and the date the document was read, not a label invented later.
2. **Classifications are computed, never hand-assigned.** See
   [the methodology](https://fireapproved.com/methodology/).
3. **Evidence deduplicates by lineage, not by row.** A rater who republishes
   the same finding in five places counts once, so a widely-copied opinion
   cannot outvote a laboratory result.
4. **Conflicts are preserved, not averaged.** When sources disagree the record
   says so and shows both sides.

The source registry ships alongside the evidence, so you can recompute or
re-weigh every classification yourself rather than trusting ours.

The live site is the source of truth and is always current. Machine-readable
entry points: [llms.txt](https://fireapproved.com/llms.txt) ·
[llms-full.txt](https://fireapproved.com/llms-full.txt) ·
[every page has a JSON twin](https://fireapproved.com/data/) (the `.json`
replaces the trailing slash).

*FireApproved is a citation directory. It is not a listing body, an insurer,
or a building official — verify at the source before you specify.*

<!-- about:end -->
