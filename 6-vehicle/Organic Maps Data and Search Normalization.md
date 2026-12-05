---
tags: [cmu150, navigation, maps, reference]
---

# Organic Maps Data and Search Normalization

Where Organic Maps (OM) map files come from, which file sections the map engine needs, and how
OM folds text for search. Relevant to any OM-based navigation on the unit and to address
indexes built next to OM maps.

## Overview

- Map data is published per **map version** (a date number, `YYMMDD`, for example `261202`).
  Every file of one version is consistent; an engine build reads the versions whose sections it
  knows.
- Each region is one `.mwm` file. `World.mwm` and `WorldCoasts.mwm` are the overview maps.
- OM search compares **normalized** text: the same normalization must be applied to a query and to
  any key built from map names, or lookups miss.

## Reference

### Download paths

| What | Path |
|---|---|
| Region map | `https://cdn.organicmaps.app/maps/<version>/<Region>.mwm` |
| Mirror | `https://cdn-us1.organicmaps.app/maps/<version>/<Region>.mwm` |
| Region list | `countries.txt` in the engine data (JSON: hierarchy, file sizes, checksums; `v` = map version) |

Region names contain spaces (`Japan_Shikoku Region_Tokushima`); URL-encode them (`%20`).
A self-hosted server must keep the same layout, `maps/<version>/<file>.mwm`.

### Sections of a `.mwm`

A `.mwm` is a container of named sections. Those used by search and drawing include:

| Tag | Content |
|---|---|
| `header`, `version` | map header, version and date |
| `features`, `offs` | features and their offsets |
| `geom`, `trg` | line and area geometry |
| `idx` | geometry index |
| `sdx` | search index |
| `addr` | feature-to-street table (house numbers) |
| `postcodes`, `postcode_points` | postcodes |
| `cities_boundaries` | town boundaries |

### Map version 261203 and the `sdx2` search section

From map version `261203` the region files carry a new search section `sdx2` instead of `sdx`,
and no `addr` section. OM master of 2026-12-02 (data version `261110`) reads only `sdx` and
cannot read `261203` files. `261202` is the newest version that this master reads.

### Search normalization

Applied by OM (`search::NormalizeAndSimplifyString` and its tokenizer) to names and queries:

- lower case (Unicode case folding);
- combining marks removed after decomposition: `é`→`e`, `ü`→`u`, `ñ`→`n`;
- punctuation and spaces split words: `Rue de l'Alzette` → `rue de l alzette`;
- Hiragana folded to Katakana;
- `ł` folded to `l`.

Not folded by OM, and needed for matching in practice:

| Source | Fold |
|---|---|
| `ß` | `ss` |
| `þ`, `ð` | `th`, `d` |
| `ĳ` | `ij` |
| Arabic alef forms `آ أ إ ٱ` | `ا` |
| `ة` (teh marbuta) | `ه` |
| `ى`, Persian `ی` | `ي` |
| Persian `ک` | `ك` |
| `ـ` (tatweel) | removed |
| Hebrew final forms `ך ם ן ף ץ` | `כ מ נ פ צ` |

German names: OM turns `ö` into `o`, while users also type `oe`. Matching both needs a second
key built from the source name with `ä ö ü` → `ae oe ue` before normalization.

## Verified on

OM master of 2026-12-02 (data version `261110`); map files `261202` and `261203`
(Luxembourg, Japan Shikoku Tokushima).
