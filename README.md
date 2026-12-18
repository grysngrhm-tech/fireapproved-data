# FireApproved.com — public CC BY 4.0 data mirrors

Structured primary-sourced datasets from **[FireApproved.com](https://fireapproved.com)**, a
citation directory for wildfire-resistant construction and plants. Every status,
rating, and regulatory requirement links to the primary document it came from;
classifications are computed from cited evidence by a published rule, never
hand-assigned.

This mirror publishes our primary-sourced scientific and statutory citation
datasets under **CC BY 4.0**. Interactive decision tools
([Swap My Yard](https://fireapproved.com/grow/swap/), curated consumer/pro
[Materials Catalog](https://fireapproved.com/materials/catalog/), verified
photographs, architectural/botanical exhibits, and record essays) live
exclusively on [fireapproved.com](https://fireapproved.com).

## Datasets (contract `v2.0.0`, snapshot `v2026.12.18`)

> **JSON Contract v2 (`schemaVersion: 2`, G2 & G9):** As of `v2.0.0`,
> the mirror splits statutory law records from the rulemaking tracker:
> [`datasets/us-wildfire-law/`](datasets/us-wildfire-law/) publishes typed CSV, JSONL, and Croissant tables
> generated directly from FireApproved's primary law collections (`construction-applications`, `defensible-space`,
> `insurance-programs`, `authorities`, `local-plant-law`, `jurisdiction-reviews`, and `wui-requirements`), while [`datasets/us-wui-ordinances/`](datasets/us-wui-ordinances/)
> remains strictly focused on the state & local WUI rulemaking and ordinance tracker. On fireapproved.com,
> `/data/place-index.json`, `/data/applications.json`, and `/materials/{id}.json` follow `schemaVersion: 2`.

| Dataset | Scope | Canonical on FireApproved | Mirrors |
|---|---|---|---|
| [Plants flammability evidence](datasets/plants-evidence/) | 3,848 taxa, 30,242 evidence rows, 219 primary sources, 430 USFS FEIS species (1,081 assertions), 1,302 maintenance assertions. Source documents dated 1968–2026-12-18. | https://fireapproved.com/plants/ | [Zenodo](https://doi.org/10.5281/zenodo.22099745) · [Hugging Face](https://huggingface.co/datasets/fireapproved/plants-evidence) · [Kaggle](https://www.kaggle.com/datasets/fireapproved/plants-evidence) |
| [US wildfire law registry](datasets/us-wildfire-law/) | Seven typed statutory & regulatory tables across 51 states: 93 construction-code applications, 89 defensible-space laws, 43 wildfire insurance programs, 31 regional/fire-district authorities, 460 local/authority planting-law assertions, 159 G6 jurisdiction review receipts, and 153 WUI building-component requirements. | https://fireapproved.com/places/ | [Zenodo](https://doi.org/10.5281/zenodo.25397711) · [Kaggle](https://www.kaggle.com/datasets/fireapproved/us-wildfire-law) · [Hugging Face](https://huggingface.co/datasets/fireapproved/us-wildfire-law) |
| [US WUI ordinances & code tracker](datasets/us-wui-ordinances/) | 125 primary-cited state & local WUI building-code, defensible-space, and hazard-mapping ordinance tracker records across 25 states and 76 local jurisdictions. | https://fireapproved.com/places/ | [Zenodo](https://doi.org/10.5281/zenodo.25277511) · [Hugging Face](https://huggingface.co/datasets/fireapproved/us-wui-ordinances) · [Kaggle](https://www.kaggle.com/datasets/fireapproved/us-wui-ordinances) |
| [OSFM BML WUI category censuses](datasets/osfm-bml-censuses/) | 276 listings across 16 OSFM category codes. California listings issued 2026-03-19 through 2026-08-19, frozen 2026-08-25. | https://fireapproved.com/data/ | [Zenodo](https://doi.org/10.5281/zenodo.22099755) · [Hugging Face](https://huggingface.co/datasets/fireapproved/osfm-bml-censuses) · [Kaggle](https://www.kaggle.com/datasets/fireapproved/osfm-bml-censuses) |
| [ORSC R327 local adoption (legacy)](datasets/r327-adoption/) | 5 Oregon municipalities (superseded as a standalone publication by `us-wildfire-law` and `us-wui-ordinances`). | https://fireapproved.com/data/r327-adoption/ | GitHub mirror only |

## Methodology & License

- **Methodology:** https://fireapproved.com/methodology/
- **Data license:** CC BY 4.0 — see [LICENSE.md](LICENSE.md). Editorial essays,
  site design, curated retail shopping metadata, and photographs are all rights
  reserved and are not included in this mirror.
- **Machine-readable catalogs:** [datapackage.json](datapackage.json)
  (Frictionless), [dataset.jsonld](dataset.jsonld) (Schema.org),
  [CITATION.cff](CITATION.cff), plus per-dataset `croissant.json` (MLCommons
  Croissant 1.1).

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
