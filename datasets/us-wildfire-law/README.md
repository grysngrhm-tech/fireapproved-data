# US Wildfire Law Registry — Construction Codes, Defensible Space, Insurance & Authorities

Typed, primary-cited statutory and regulatory tables compiled directly from
FireApproved's normalized legal and review collections across **51 US states**
(JSON & data-mirror contract **`v2.0.0`**, `schemaVersion: 2`):

- **93 wildfire construction-code applications** (`construction-applications.{csv,jsonl}`) — adopted building codes, state/local WUI overlays, normalized component requirements, and typed local retrofit/amendment triggers.
- **89 defensible-space & fuel-modification laws** (`defensible-space.{csv,jsonl}`) — vegetation clearance bands, point-of-sale inspection mandates, and cross-parcel clearance duties, kept strictly separate from construction codes.
- **43 state wildfire insurance programs** (`insurance-programs.{csv,jsonl}`) — statutory mitigation-credit frameworks, residual markets (FAIR Plans), hardening grants, and disclosure mandates (strictly wildfire peril; non-wildfire wind, hurricane, and flood programs are excluded).
- **31 regional & fire-district authorities** (`authorities.{csv,jsonl}`) — overlapping fire protection districts, regional planning agencies, and national scenic area commissions whose boundaries span county or state lines.
- **460 local & authority planting-law assertions** (`local-plant-law.{csv,jsonl}`) — municipal prohibited-flammable-plant lists and regional agency landscape compliance lists (`grain: "place"` and `grain: "authority"`).
- **159 G6 jurisdiction dimension review receipts** (`jurisdiction-reviews.{csv,jsonl}`) — primary-sourced `sourced-none` determinations documenting states reviewed with no statewide code, planting law, credit framework, or fire residual pool.
- **153 WUI building-component requirements** (`wui-requirements.{csv,jsonl}`) — primary-cited construction requirements across CWUIC, IWUIC (2018/2021/2024), Colorado CWRC 2025, Oregon ORSC R327, local WUI codes, and IBHS Wildfire Prepared Home, resolving every `requirementIds[]` foreign key in `construction-applications.jsonl`.

Unlike the rulemaking tracker in [`datasets/us-wui-ordinances/`](../us-wui-ordinances/),
every row here models a normalized statutory or regulatory instrument with
explicit scope predicates, effective dates, primary official citations, and
verification dates (`lastVerified`). Proposals and pending legislation never
appear in these tables.

- **Canonical briefings:** https://fireapproved.com/places/ (state & local place briefings) · https://fireapproved.com/insure/ (wildfire insurance programs)
- **Methodology:** https://fireapproved.com/methodology/
- **Contract version:** `v2.0.0` (`schemaVersion: 2`, snapshot `v2026.12.18`)

## Files

| File | Rows | What it is |
|---|---|---|
| `construction-applications.csv` | 93 | Flat table of adopted and local-option wildfire construction-code applications, geographic scopes, effective dates, requirement counts, typed local amendment counts, and primary official citations. |
| `construction-applications.jsonl` | 93 | Lossless per-application records preserving full `requirementIds[]`, `requirementScopes[]`, `requirementCrosswalk[]`, `projectTriggers[]`, typed `localAmendments[]`, and `supportingSources[]`. |
| `defensible-space.csv` | 89 | Flat table of statutory defensible-space and hazardous-vegetation clearance laws, applicability triggers, clearance zone bands, enforcement agencies, and cross-parcel duty flags. |
| `defensible-space.jsonl` | 89 | Lossless per-law records preserving structured `zones[]` distance bands and conditions, `crossParcelDuty`, `triggers[]`, and `supportingSources[]`. |
| `insurance-programs.csv` | 43 | Flat table of state wildfire insurance frameworks, residual markets, hardening grants, and disclosure mandates with statute citations, measure counts, and appeal-rights flags. |
| `insurance-programs.jsonl` | 43 | Lossless per-program records preserving structured `measures[]`, statutory `appealRights`, and full `sources[]` arrays. |
| `authorities.csv` | 31 | Flat table of overlapping fire protection districts, regional agencies, and scenic commissions with overlapped `placeIds` and official boundary map URLs. |
| `authorities.jsonl` | 31 | Lossless per-authority records preserving `placeIds[]`, `boundary`, and full `sources[]`. |
| `local-plant-law.csv` | 460 | Flat table of local jurisdiction (`place`) and regional agency (`authority`) planting-law assertions (prohibited flammable plants and statutory landscape lists). |
| `local-plant-law.jsonl` | 460 | Lossless per-assertion planting-law records preserving `regulatoryConditions[]`, `sourceDesignation`, `associatedReferences[]`, and `taxonProjection`. |
| `jurisdiction-reviews.csv` | 159 | Flat table of G6 jurisdiction review receipts documenting primary-sourced `sourced-none` determinations per law dimension. |
| `jurisdiction-reviews.jsonl` | 159 | Lossless per-review receipts preserving full `sources[]` citation arrays and canonical place URLs. |
| `wui-requirements.csv` | 153 | Flat table of normalized WUI building-component requirements, code/standard instruments, assembly categories, quoted thresholds, and primary source citations. |
| `wui-requirements.jsonl` | 153 | Lossless per-requirement records preserving structured `constraints[]`, `appliesToCategories[]`, `relatedStandards[]`, and full `source` citations. |
| `explore-us-wildfire-law.ipynb` | — | Starter Jupyter notebook demonstrating 51-state coverage analysis, typed remodel trigger queries, authority overlays, local plant bans, and WUI requirement joins. |
| `croissant.json` | — | MLCommons Croissant 1.1 metadata describing all seven CSV RecordSets, column data types, foreign-key joins to `authorities.authorityId`, and SHA-256 file digests. |

Join `construction-applications.authorityId` and `defensible-space.authorityId` to `authorities.authorityId` whenever `geographicScope` is `authority-area`.

## Columns — `construction-applications.csv`

| Column | Meaning |
|---|---|
| `applicationId` | Stable identifier for this wildfire construction-code application record |
| `placeId` | Normalized FireApproved jurisdiction identifier (state, county, or city node) |
| `jurisdictionName` | Human-readable name of the jurisdiction where this code application is filed |
| `authorityId` | Optional G8 special-district or regional authority slug; joins to authorities.authorityId when geographicScope is authority-area |
| `instrumentId` | Identifier of the underlying building code or model WUI standard |
| `title` | Title of the wildfire construction-code application |
| `status` | Legal lifecycle status (active, adopted, available-for-local-adoption, administrative) |
| `geographicScope` | Territorial reach (statewide, mapped-area, incorporated-boundary, unincorporated-county, authority-area, unknown) |
| `adoptedOn` | ISO YYYY-MM-DD adoption date, where established by primary source |
| `effectiveOn` | ISO YYYY-MM-DD effective date, where established by primary source |
| `requirementCoverage` | Degree of requirement normalization against FireApproved catalog semantics (none, partial, complete) |
| `requirementCount` | Count of joined normalized building-component requirements in requirementIds |
| `localAmendmentCount` | Count of typed local amendment rows (G7) attached in the JSONL twin |
| `unresolvedPredicates` | Pipe-separated parcel- or project-level conditions that require local verification (e.g. official-hazard-map, project-type) |
| `mapStatus` | Official hazard/boundary map status (linked-official-tool, declared-authority-wide, official-map-required-not-located) |
| `mapUrl` | URL of the linked official hazard or boundary map, where published |
| `scopeSummary` | Primary-sourced plain-language summary of applicability and scope |
| `primarySourceTitle` | Title of the primary official statute, ordinance, or code document |
| `primarySourcePublisher` | Issuing government agency, legislature, or building authority |
| `primarySourceUrl` | URL of the primary official source document |
| `supportingSourceCount` | Count of additional supporting primary source citations in the JSONL twin |
| `lastVerified` | ISO YYYY-MM-DD date the primary source record was last verified |
| `placePage` | Canonical place briefing page on FireApproved.com |

## Columns — `defensible-space.csv`

| Column | Meaning |
|---|---|
| `defensibleSpaceId` | Stable identifier for this defensible-space or fuel-modification law record |
| `placeId` | Normalized FireApproved jurisdiction identifier (state, county, or city node) |
| `jurisdictionName` | Human-readable name of the jurisdiction where this defensible-space rule is filed |
| `authorityId` | Optional G8 special-district or regional authority slug; joins to authorities.authorityId when geographicScope is authority-area |
| `instrumentId` | Identifier of the underlying defensible-space statute, ordinance, or code chapter |
| `title` | Title of the defensible-space or hazardous-vegetation law |
| `status` | Legal lifecycle status (active, adopted, available-for-local-adoption) |
| `geographicScope` | Territorial reach (statewide, mapped-area, incorporated-boundary, unincorporated-county, authority-area, unknown) |
| `appliesTo` | Pipe-separated building/parcel lifecycle applicability categories (new-construction, existing-continuous, existing-on-trigger, existing-phased, point-of-sale) |
| `triggers` | Pipe-separated statutory triggers for compliance or inspection |
| `enforcementAgency` | Primary enforcing fire department, forestry agency, or county/city official |
| `zoneCount` | Count of structured distance/clearance zone bands preserved in the JSONL twin |
| `zoneBands` | Pipe-separated titles of the statutory clearance bands (e.g. Zone 0, 0-30 ft, 30-100 ft) |
| `hasCrossParcelDuty` | Whether the statute or ordinance imposes a cross-parcel or adjacent-owner clearance duty (G7) |
| `adoptedOn` | ISO YYYY-MM-DD adoption date, where established by primary source |
| `effectiveOn` | ISO YYYY-MM-DD effective date, where established by primary source |
| `unresolvedPredicates` | Pipe-separated parcel- or hazard-zone predicates requiring local verification |
| `mapStatus` | Official hazard/boundary map status, where applicable |
| `mapUrl` | URL of the linked official hazard or boundary map, where published |
| `scopeSummary` | Primary-sourced plain-language summary of defensible-space obligations |
| `primarySourceTitle` | Title of the primary official statute, ordinance, or regulation |
| `primarySourcePublisher` | Issuing government agency, legislature, or fire authority |
| `primarySourceUrl` | URL of the primary official source document |
| `supportingSourceCount` | Count of additional supporting primary source citations in the JSONL twin |
| `lastVerified` | ISO YYYY-MM-DD date the primary source record was last verified |
| `placePage` | Canonical place briefing page on FireApproved.com |

## Columns — `insurance-programs.csv`

| Column | Meaning |
|---|---|
| `programId` | Stable identifier for this state wildfire insurance program or statutory framework |
| `placeId` | Normalized two-letter state jurisdiction identifier (e.g. us-ca, us-co) |
| `jurisdictionName` | Human-readable US state name |
| `title` | Official name of the wildfire insurance program, statute, or regulatory framework |
| `kind` | Program classification (mitigation-credit-framework, residual-market, mitigation-grant, disclosure-mandate) |
| `peril` | Covered peril — strictly wildfire (non-wildfire wind, hurricane, and flood programs are excluded per G3) |
| `status` | Program status (active, enacted-pending-effective, rule-making) |
| `statuteOrRule` | Official statute, administrative code section, or regulatory rule citation |
| `effectiveOn` | ISO YYYY-MM-DD effective date, where established by statute or rule |
| `measureCount` | Count of structured statutory mitigation measures preserved in the JSONL twin |
| `hasAppealRights` | Whether statutory policyholder appeal or review rights are documented in the JSONL twin |
| `summary` | Primary-sourced plain-language summary of statutory scope and program structure |
| `primarySourceTitle` | Title of the primary official statute, regulation, or insurance department document |
| `primarySourcePublisher` | Issuing state legislature, insurance department, or statutory residual-market association |
| `primarySourceUrl` | URL of the primary official source document |
| `sourceCount` | Total number of primary source citations preserved in the JSONL twin |
| `lastVerified` | ISO YYYY-MM-DD date the primary source record was last verified |
| `placePage` | Canonical state briefing page on FireApproved.com |
| `insurePage` | Canonical FireApproved /insure/{state}/ briefing page (populated only for statutory mitigation-credit-framework records per G3) |

## Columns — `authorities.csv`

| Column | Meaning |
|---|---|
| `authorityId` | Stable identifier for this overlapping fire district, regional agency, or scenic commission (G8) |
| `name` | Official name of the authority or special district |
| `kind` | Authority classification (fire-protection-district, regional-planning-agency, national-scenic-area-commission, special-district) |
| `placeIds` | Pipe-separated FireApproved jurisdiction identifiers overlapped by this authority (may span state lines) |
| `placeCount` | Count of jurisdiction nodes overlapped by this authority |
| `boundarySourceTitle` | Title of the official document or GIS layer establishing the authority boundary |
| `boundarySourcePublisher` | Publisher of the boundary source |
| `boundarySourceUrl` | URL of the boundary source document |
| `officialMapUrl` | URL of the official interactive or downloadable district/agency boundary map, where published |
| `primarySourceTitle` | Title of the primary official authority source document |
| `primarySourcePublisher` | Publisher of the primary official authority source |
| `primarySourceUrl` | URL of the primary official authority source document |
| `sourceCount` | Total number of primary source citations attached in the JSONL twin |
| `lastVerified` | ISO YYYY-MM-DD date the authority record was last verified |

## Columns — `local-plant-law.csv`

| Column | Meaning |
|---|---|
| `plant_id` | Stable FireApproved plant identifier matching the canonical /plants/{plant_id}/ slug |
| `scientific_name` | Botanical scientific name as filed in the FireApproved plant directory |
| `grain` | Geographic enforcement grain of the regulatory assertion (place or authority) |
| `place_ids` | Pipe-separated FireApproved jurisdiction identifiers where a place-grain planting rule applies |
| `authority_ids` | Pipe-separated G8 regional/special-district authority identifiers where an authority-grain planting rule applies |
| `status` | Regulatory planting status (e.g. prohibited, restricted, adopted-planting-list) |
| `authority` | Issuing municipality, county, or regional agency and ordinance/code citation |
| `source` | Registered plant-source slug for the primary ordinance or official plant list |
| `source_url` | Primary official URL of the ordinance, municipal code section, or adopted plant list |
| `conditions_summary` | Pipe-separated primary-sourced regulatory condition statements (setbacks, zones, permit triggers) |

## Columns — `jurisdiction-reviews.csv`

| Column | Meaning |
|---|---|
| `place_id` | Normalized FireApproved jurisdiction identifier (e.g. us-ak, us-wy) |
| `place_name` | Human-readable name of the reviewed jurisdiction |
| `dimension` | Reviewed geographic law dimension (building-code, defensible-space, planting-law, insurance-framework, residual-market, official-map) |
| `result` | Explicit review determination (sourced-none when primary sources confirm no statewide law or pool exists) |
| `summary` | Primary-sourced plain-language summary of the reviewed determination |
| `checked_on` | ISO YYYY-MM-DD date the primary sources for this review receipt were checked |
| `source_urls` | Pipe-separated official URLs consulted to establish this review determination |

## Columns — `wui-requirements.csv`

| Column | Meaning |
|---|---|
| `requirementId` | Stable FireApproved requirement identifier referenced by construction-applications requirementIds[] |
| `instrumentId` | Identifier of the underlying building code, WUI standard, or program (e.g. cwuic, iwuic-2024, cwrc-2025, ibhs-wph) |
| `kind` | Requirement classification (code, program, guidance) |
| `shortName` | Concise human-readable label for this building-component requirement |
| `title` | Full primary-sourced title and section citation of the WUI requirement |
| `jurisdiction` | Jurisdictional or standard scope label printed in the requirement record |
| `placeIds` | Pipe-separated FireApproved jurisdiction identifiers where this requirement applies directly (blank for model/national standards) |
| `appliesToCategories` | Pipe-separated building assembly categories governed by this requirement (e.g. roofing, siding, vents, decking, windows, doors, eaves, gutters, fencing, landscaping) |
| `relatedStandards` | Pipe-separated FireApproved standard slugs cited by this requirement (e.g. astm-e84, astm-e2886, sfm-12-7a-1, cwuic, iwuic) |
| `quotedText` | Verbatim quoted requirement language or key prescriptive threshold from the primary code or standard |
| `summary` | Plain-language primary-sourced summary of the requirement scope and compliance path |
| `sourceTitle` | Title of the primary official code, standard, or agency document cited |
| `sourcePublisher` | Publishing code body, state agency, or standards organization |
| `sourceUrl` | Canonical public URL of the cited code section or standard document |
| `lastVerified` | ISO YYYY-MM-DD date the requirement citation was last verified against the primary document |
| `requirementPage` | Canonical FireApproved requirements directory anchor URL for this requirement |

## What this is not

- **Not legal advice or a parcel-level permit determination.** Many rules carry
  explicit `unresolvedPredicates` (such as `official-hazard-map`, `project-type`,
  or `official-boundary`); confirm applicability with the authority having
  jurisdiction (AHJ) before permitting or specifying.
- **Not an insurance quote or coverage guarantee.** Insurance frameworks reflect
  cited statutes and administrative rules as of `lastVerified`; insurers and
  state insurance departments govern eligibility and underwriting.
- **Not a claim that unlisted municipalities have no wildfire rules.** Every
  local row is earned by a verified primary source document.

**Citation:** FireApproved.com (2026). *US Wildfire Law Registry — Construction Codes, Defensible Space, Insurance & Authorities*
(Version 2.0.0 / 2026.12.18) [Data set]. https://doi.org/10.5281/zenodo.25397711 — CC BY 4.0.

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
