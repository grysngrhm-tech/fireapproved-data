# ORSC R327 local adoption (legacy subset)

> **Graduated to [`us-wildfire-law`](../us-wildfire-law/) and [`us-wui-ordinances`](../us-wui-ordinances/).**
> This 5-row Oregon subset is retained here for link stability; use
> [`datasets/us-wildfire-law/`](../us-wildfire-law/) for normalized statutory
> construction-code and defensible-space tables, and
> [`datasets/us-wui-ordinances/`](../us-wui-ordinances/) for the full
> **125-ordinance** national US WUI tracker.

- **Canonical page:** https://fireapproved.com/data/r327-adoption/
- **Records:** 5 municipalities.
- **Files:** `r327-adoption.csv`, `r327-adoption.json`.
- **License:** CC BY 4.0 — see the repository [LICENSE](../../LICENSE.md).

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
