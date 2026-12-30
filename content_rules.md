# Content Structure (內容結構)

This document describes the organizational structure of the **Barren Rock Artchive (無用石 Barren Rock)** repository, as derived from the existing entries. Use it as the reference when adding, renaming, or migrating content.

## 1. Repository-level files

| File | Purpose |
|---|---|
| `README.md` | Project intro / build status ("building in progress"). Public-facing landing text. |
| `ABOUT.md` | Bilingual mission statement — the "美學 Aesthetics" and "無用石 Barren Rock" sections explaining the archive's name and critical stance. Currently Traditional Chinese only. |
| `CONTENT.md` | Master index of **all archived entries** — a year-grouped tree, newest year and newest entry first, each entry linking to its GitHub path with a one-line info summary underneath (see §9). Acts as the table of contents for the whole archive. |
| `content_rules.md` | This file — documents the structure/conventions so new entries stay consistent. |
| `text_template.md` | Canonical Markdown template for writing a **new** entry body (see §4). |
| `Artchive/` | Directory holding every dated entry, grouped by year (see §2, §7). |

## 2. Entry folder naming convention

Each critique/exhibition/journal entry lives inside `Artchive/<YYYY>/`, in its own folder:

```
Artchive/YYYY/YYYY-MM-DD - <Title>/
```

- **Date prefix**: full publish date, `YYYY-MM-DD` (day precision, not month-level).
- **Title**: original title only — no suffix. Exhibition type (solo/group), attribution to a guest critic, or artist name are recorded in the entry's front matter / metadata block, not in the folder name.
- Monthly notes round-ups (`筆記合集`) are discontinued as a bundled format going forward — see §6.

## 3. Files inside each entry folder

| File | Required? | Purpose |
|---|---|---|
| `text-tc.md` | Yes | Traditional Chinese (often Cantonese vernacular) version — the primary/original text. |
| `text-en.md` | Yes | English counterpart. For externally-sourced/archived posts this is often identical Chinese content with an English `title` in front matter (not yet translated) — a placeholder rather than a full translation. |
| `img/banner.jpg\|png`, `img/img1.jpg\|png`, `img/img2.jpg\|png`, ... | Optional | Images referenced from the body text, matching the `./img/banner.jpg`, `./img/img1.jpg` paths used in `text_template.md`. Only present when the piece embeds images; capped at 1920px on the long edge to keep the repo lightweight (see §8). |

`<folder name> - pub at YYYY-MM-DD.pdf` (archival PDF snapshot of the published piece) is no longer part of the convention — all 9 were removed for file size (see §8).

## 4. Front matter & body schema

### 4.1 Legacy entries (older front-matter schema)

Applies to entries carrying the older, simpler front-matter/body shape that predates the `text_template.md` schema (§4.2) — the files are now named `text-tc.md`/`text-en.md` like everything else (§3), but their front matter and body still follow this older shape. This is **not a clean date cutoff**: only about 22 of 55 `text-tc.md` files actually carry the legacy YAML front matter (`title`/`date`/`original_url`), scattered across years rather than confined to "before 2026" — it correlates more with whether an entry was migrated out of an old monthly compilation than with its publish date (see §8).

Body structure:
1. `# Title` (H1, matches front-matter title)
2. Metadata block: `展覽 Exhibition`, `策展人 Curator` (if any), `藝術家 Artist(s)`, `日期 Date` — plain text pairs, artist names listed in ascending last-name order, one per line.
3. For dead/external links: a short archival note ("*This article was originally published on ..., but the link is currently returning a 404 ... metadata has been preserved here for archival integrity.*") in place of full body text.
4. For full-text entries: `## Subheading` sections, body paragraphs, inline `![image](./img/imgN.jpg)` followed by an italic/plain caption line, and a `參考 Reference` section with linked citations at the end where applicable.
5. Monthly notes compilations (`筆記合集`, now fully split — see §6) used to repeat a mini metadata block (`展覽/電影 Exhibition or Film`, `藝術家/導演 Artist/Director`, `地點 Venue`, `日期 Date`) followed by a `## **Bolded sub-title**` and a short review, once per exhibition/film covered that month. Each split-out entry keeps that same legacy-schema shape, now under `Exh`/`Film`/`ExhPeriod`/`Venue`/`Artists`/`Directors` (§4.2) instead.

### 4.2 New/current format (`text_template.md`)

Legacy top-of-file YAML front matter (`title`/`date`/`original_url`, §4.1) is kept as-is for provenance when present. Exhibition/film/performance/etc. metadata itself lives in a fenced ` ```json ` block right after the `# Title`, so it renders cleanly on GitHub and can be parsed directly by the website build. (Until 2026-12-30 these were YAML-style blocks with TC and EN joined in one string; every entry has been converted.) All fields are optional — include only what's known. **The venue field name depends on content type** (confirmed across the archive, not a typo):

Exhibition — venue field is `Space`:

```json
{
  "Exh": { "tc": "ExhTC", "sc": "ExhSC", "en": "ExhEN" },
  "ExhPeriod": "ExhStartDate - ExhEndDate",
  "Space": { "tc": "SpaceTC", "sc": "SpaceSC", "en": "SpaceEN" },
  "Artists": [
    { "tc": "Artist1TC", "sc": "Artist1SC", "en": "Artist1EN" },
    { "tc": "Artist2TC", "sc": "Artist2SC", "en": "Artist2EN" }
  ],
  "Curators": [
    { "tc": "Curator1TC", "sc": "Curator1SC", "en": "Curator1EN" }
  ]
}
```

Film:

```json
{
  "Film": { "tc": "FilmTC", "sc": "FilmSC", "en": "FilmEN" },
  "FilmYear": "FilmYear",
  "Directors": [
    { "tc": "Director1TC", "sc": "Director1SC", "en": "Director1EN" }
  ]
}
```

Performance / music show — venue field is `Venue`:

```json
{
  "Perf": { "tc": "PerfTC", "sc": "PerfSC", "en": "PerfEN" },
  "Venue": { "tc": "VenueTC", "sc": "VenueSC", "en": "VenueEN" },
  "PerfDay": "PerfDay",
  "Artists": [
    { "tc": "Artist1TC", "sc": "Artist1SC", "en": "Artist1EN" }
  ]
}
```

Design piece:

```json
{
  "DesignItem": { "tc": "DesignItemTC", "sc": "DesignItemSC", "en": "DesignItemEN" },
  "DesignYear": "DesignYear",
  "Designers": [
    { "tc": "Designer1TC", "sc": "Designer1SC", "en": "Designer1EN" }
  ]
}
```

**Language rules for the JSON values:**

- Every name (titles, spaces/venues, people, artworks) is an object with up to three keys, matching the file suffixes: `tc` (Traditional Chinese), `sc` (Simplified Chinese), `en` (English, or the original Latin-script name). People and other list fields are arrays of these objects.
- Leave out a language that has no known name — no empty strings, and never invent a translation. `sc` is a character conversion of `tc`, so the two always appear together.
- When the website needs a language that is missing, fall back: TC page `tc` → `en`; SC page `sc` → `en`; EN page `en` → `tc`.
- Dates and years (`ExhPeriod`, `FilmYear`, `PerfDay`, `DesignYear`, `AlbumYear`) are plain strings, the same in every language.
- All `text-*.md` files of one entry carry all the languages, not just their own.
- It must be valid JSON: `\"` for a double quote inside a value, no comma after the last item, no comments.

- Exhibitions use `Space` (e.g. 大館賽馬會藝方 Tai Kwun JC Contemporary); performances use `Venue` (e.g. 大館 F Hall, Tai Kwun) — the two block shapes are genuinely different, not a naming slip.
- `ExhPeriod`/`PerfDay` aren't normalized to one date format in practice: dash ranges (`"2021-04-23 - 2021-08-01"`), dot ranges (`"2023.11.29 - 2023.12.12"`), and single dot-dates for one-day shows (`"2022.05.21"`) all appear.
- `Perf`/`PerfDay`/`Venue` are real and in active use (e.g. `2023-02-03 - 和光同塵`, `2021-10-31 - After Enso`), but every field beyond the type marker (`Perf`/`Exh`/`Film`/...) and `Artists` is optional — some `Perf` entries have no `Venue`/`PerfDay` at all.
- `DesignItem`/`DesignYear`/`Designers` are used (once so far: `2022-12-31 - 2022 年度我最喜愛展覽主視覺設計`). `Album`/`AlbumYear` are defined in `text_template.md` but not yet used by any entry.
- If a piece covers 2+ exhibitions/films/performances, add one separate ` ```json ` block per item immediately after the first — never merge them into one block/list (e.g. `2021-09-29 - 水泥城市` and `2023-12-31 - 墨洗／安全島` each carry two `Exh` blocks, each with its own `Curators`/`Space`).

Body (per `text_template.md`):
1. `# Title`
2. One (or more) info block(s) as above.
3. `---` divider, then a caption (H6) for the banner image immediately above it, then the banner image itself (`./img/banner.jpg`) — caption comes *before* the image it describes, not after.
4. Body organized under `### Subtitle N` headings — layout is flexible per piece. Every captioned image follows the same caption-then-image order; a caption may carry a footnote marker (`[^a1]`) for an artwork citation. Quotes use blockquote `>` with footnote markers (`[^1]`) for in-text citations.
5. Optional `---` divider followed directly by the footnote *definitions* — plain numeric (`[^1]: ...`) for in-text citations and `a`-prefixed (`[^a1]: ...`) for artwork captions, sitting together under the same divider with no subheading between them (only when any were used; the `a`-prefix exists purely so artwork-caption IDs never collide with citation IDs — it is not a separate section).
6. `---` + `#### 參考目錄 Reference List` — compulsory whenever there's any reading reference or artwork citation. In practice this is always **one flat numbered list** (`1.`, `2.`, ...) restating every footnote defined above, citations and artworks interleaved — there is no separate "作品 Artworks" heading/section on disk, despite what an earlier draft of this doc claimed. Artwork citations follow Harvard style: `藝術家（年份）。《藝術品名稱》。〔媒介〕。藝術空間，城市。` (TC/SC) or `Artist, A. (Year) *Title*. [Medium]. Venue, City.` (EN); omit the `〔媒介〕`/`[Medium]` bracket entirely when the medium isn't known rather than guessing.
7. Trailing `_` divider + `(pub.date)` line in `yyyy-mm-dd` format, with an optional `*notes` line after for personal post-notes.

Only reformat existing captions/citations into this footnote structure where the artwork/reference data is already present in the text (title, artist, year) — never fabricate a caption or citation for an image that was never captioned in the original.

This is a superset of the older archived-entry schema — new entries should follow `text_template.md`, saved as `text-tc.md`/`text-en.md` inside `Artchive/YYYY/YYYY-MM-DD - <Title>/` (§2), not the older `index-*.md` pattern.

### 4.3 Field display names (website labels)

Display labels for each info-block field, for use when building the website. **The field keys inside the entries never change**: every `text-tc.md`/`text-sc.md`/`text-en.md` keeps the English key in the first column, and the website swaps in the label for the page's language at render time.

| Field key | 繁體中文 (TC) | 简体中文 (SC) | English (EN) |
|---|---|---|---|
| `Exh` | 展覽 | 展览 | Exhibition |
| `ExhPeriod` | 展期 | 展期 | Exhibition Period |
| `Space` | 藝術空間 | 艺术空间 | Art Space |
| `Curators` | 策展人 | 策展人 | Curator(s) |
| `Film` | 電影 | 电影 | Film |
| `FilmYear` | 電影年份 | 电影年份 | Film Year |
| `Directors` | 導演 | 导演 | Director(s) |
| `Perf` | 演出 | 演出 | Performance |
| `PerfDay` | 演出日期 | 演出日期 | Performance Date |
| `Venue` | 場地 | 场地 | Venue |
| `Album` | 專輯 | 专辑 | Album |
| `AlbumYear` | 年份 | 年份 | Album Year |
| `DesignItem` | 作品 | 作品 | Design Work |
| `DesignYear` | 年份 | 年份 | Design Year |
| `Designers` | 設計師 | 设计师 | Designer(s) |
| `Artists` | 藝術家 | 艺术家 | Artist(s) |
| `Creators` | 創作 | 创作 | Creator(s) |
| `Author` | 作者 | 作者 | Author(s) |
| `Artwork` / `Artworks` | 藝術作品 | 艺术作品 | Artwork(s) |
| `Performance` | 演出 | 演出 | Performance |
| `Publication` | 出版物 | 出版物 | Publication |
| `Journal` | 期刊 | 期刊 | Journal |

When an entry introduces a new field key, add a row here.

## 5. Language policy

- Primary language: Traditional Chinese, frequently written in Cantonese vernacular (口語) rather than formal written Chinese.
- English titles/terms are kept inline for foreign artist names, exhibition titles, and quoted English-language sources.
- Every entry is intended to ship as a bilingual pair (`-tc` / `-en`), but English translations lag behind — many `text-en.md` files currently just carry an English `title` with untranslated Chinese body text.
- A `text-sc.md` (Simplified Chinese) variant exists for at least one entry (`Artchive/2025/2025-06-05 - 三文鱼丶Salmon丶鲑（さけ）/`, alongside `text-tc.md` and `text-en.md`) — not just a hypothetical future option, but a real trilingual precedent worth following for entries where SC readership matters.

## 6. Content categories

1. **Exhibition/artwork reviews** — a single critique of one exhibition or artwork, solo or group, one folder per piece. Whether it's a solo or group show, and any guest authorship or artist attribution, lives in the front matter/metadata block (§4) rather than the folder name.
2. **Guest/attributed pieces** — written by, or focused on, a named critic or artist other than the archive's own voice; distinguished by metadata, not a folder suffix.
3. **Monthly notes compilations (discontinued, fully split)** — `YYYY.MM 筆記合集` was a running journal bundling short-form reviews (exhibitions, films, occasionally music/performance) written across a given month into one file. This format is retired: every historical compilation has been split into its own singular, dated entry (`Artchive/YYYY/YYYY-MM-DD - <Title>/text-tc.md`/`text-en.md`), and no `筆記合集` folders remain in the archive.

## 7. Directory tree

### 7.1 Generic pattern (target structure going forward)

```
BarrenRockArtchive/
├── README.md
├── ABOUT.md
├── CONTENT.md
├── content_rules.md
├── text_template.md
└── Artchive/
    ├── YYYY/
    │   ├── YYYY-MM-DD - <Title>/
    │   │   ├── text-tc.md
    │   │   ├── text-en.md
    │   │   └── img/                                     # optional; capped at 1920px long edge
    │   │       ├── banner.jpg|png
    │   │       ├── img1.jpg|png
    │   │       ├── img2.jpg|png
    │   │       └── ...
    │   └── YYYY-MM-DD - <Title>/
    │       └── ...
    └── YYYY/
        └── ...
```

### 7.2 Actual repository tree (current on-disk state, abridged)

All monthly `筆記合集` compilations have now been split into individual dated entries (§8). The archive currently has **59 entry folders** under `Artchive/` across 2021–2026 (2021: 25, 2022: 10, 2023: 18, 2024: 2, 2025: 2, 2026: 5, on-disk directory counts) — 55 of those have real text content; 4 of the 2026 folders are empty or placeholder (no file, or a 0-byte `text-tc.md`) and aren't real entries yet (see §8). Note `CONTENT.md`'s index table currently lags well behind this — see §8. Rather than re-listing every folder here (see `CONTENT.md` for the intended authoritative list with paths, once resynced), this shows the shape with a few representative entries per year:

```
.
├── ABOUT.md
├── CONTENT.md
├── content_rules.md
├── README.md
├── text_template.md
└── Artchive/
    ├── 2021/
    │   ├── 2021-07-21 - 墨城：當代城市塑造的⽔墨/
    │   │   └── text-tc.md
    │   ├── 2021-08-13 - Sam Gilliam/                # split out of the old 2021.08 筆記合集
    │   │   ├── text-en.md
    │   │   └── text-tc.md
    │   ├── 2021-08-20 - 演練未來？/
    │   │   ├── img/
    │   │   │   ├── banner.jpg, img1.jpg … img5.jpg  # capped at 1920px long edge
    │   │   ├── text-en.md
    │   │   └── text-tc.md
    │   └── ...
    ├── 2022/
    │   ├── 2022-01-04 - 遊樂場記，2021/
    │   │   ├── img/
    │   │   │   ├── banner.png, img1.png … img6.png
    │   │   ├── text-en.md
    │   │   └── text-tc.md
    │   ├── 2022-05-21 - 不能承受的輕/                 # split out of the old 2022.05 筆記合集
    │   │   └── text-tc.md                            # no English version was ever written for this one
    │   └── ...
    ├── 2023/
    │   ├── 2023-02-01 - seeing the inside of eyeballs/
    │   │   ├── img/
    │   │   │   ├── banner.jpg, img1.jpg … img9.jpg
    │   │   ├── text-en.md
    │   │   └── text-tc.md
    │   └── ...
    └── ... (2024, 2025, 2026)
```

> This tree is illustrative, not exhaustive or byte-for-byte current — the archive keeps growing (new years, new entries, occasional `text-sc.md` for Simplified Chinese) faster than this doc is refreshed. See `CONTENT.md` for the authoritative, up-to-date list of every entry and its path.

## 9. CONTENT.md format

`CONTENT.md` is a year-grouped index, two lines per entry (this is the fourth format the file has used: a `├──`/`│` ASCII tree with a raw info line, then a one-table-per-year Markdown table, then a pipe-per-block/space-joined-fields variant, all retired 2026 in favor of this — each prior version was either hard to scan, wasted width on sparse entries, or didn't visually separate fields within a segment from the segments themselves). Rules:

- Group by year with a `### <year>` heading (not `##`), newest year first (`2026` at the top); within a year, newest entry first by its folder date prefix.
- Only real entries with actual text content are listed — empty/placeholder folders (see §8) are left out entirely, not shown as stubs.
- Each entry is exactly two lines, both ending in a trailing double-space (markdown line break), no blank line between entries:
  1. A **bold** markdown link: `**[text](url)**` — text = the entry's folder name (date prefix + title), target = its GitHub path (`https://github.com/barrenrockaesthetics/BarrenRockArtchive/tree/main/Artchive/<year>/<folder>`), percent-encoded so the link works despite spaces/CJK/punctuation in folder names.
  2. An **info line**, built as follows:
     - The entry contributes one *segment* per info block it has, in source order — a piece covering 2+ exhibitions/films/performances (§4.2) gets one segment per block. Each segment is wrapped in its own `| ... |`, and consecutive segments share their touching pipe (`| segA | segB |`, not `| segA || segB |`). A plain essay with no info block at all gets `N/A` instead of a pipe-wrapped line.
     - Within a segment, list fields by priority, **slash**-separated (`/`) — `/` separates fields within a segment, `|` separates segments from each other: (1) the block's title field (`Exh`/`Film`/`Perf`/`DesignItem`/`Album`); (2) `(Year)` parsed from its matching period field (`ExhPeriod`/`FilmYear`/`PerfDay`/`DesignYear`/`AlbumYear`), parenthesized; (3) every people field present, merged into one comma-joined list (`Artists`/`Curators`/`Directors`/`Designers`/`Creators`/`Author` — these are pooled together, not shown as separate slash-parts); (4) `Space` or `Venue`.
     - Skip any of the four that isn't available in that block — never fabricate a placeholder for a missing field.
     - A trailing "other" field (anything else in the block, e.g. `Artwork`, `Performance`) is added after the 4, only if the line still fits under the length cap below.
     - Cap the whole info line (pipes, slashes and all) at 80 characters; if it would run over, truncate and close with `...` (drop the trailing "other" field first, then hard-truncate the 4-field version if it's still too long).
  - If a block has no title field at all (no `Exh`/`Film`/`Perf`/`DesignItem`/`Album`) but does have a people or space field on its own (e.g. an `Artists`-only or `Venue`-only block), still surface those rather than treating the segment as empty.
- Names in the info line are written as `tc` then `en`, separated by a space (e.g. `墨城 Ink City`), or whichever one exists; `sc` is not shown.
- Keep it minimal — this is a scannable index, not a synopsis; don't add commentary beyond what the info block already says.

Example (from the real file):
```
### 2021
**[2021-07-21 - 墨城：當代城市塑造的⽔墨](https://github.com/barrenrockaesthetics/BarrenRockArtchive/tree/main/Artchive/2021/2021-07-21%20-%20...)**  
| 墨城 Ink City / (2021) / 大館賽馬會藝方 Tai Kwun JC Contemporary |  
```

Multi-block example:
```
**[2023-12-31 - 墨洗／安全島](https://github.com/barrenrockaesthetics/BarrenRockArtchive/tree/main/Artchive/2023/2023-12-31%20-%20...)**  
| 《墨洗》— 新水墨運動《努力再玩》 / (2023) / 凌中雲, 阿三 | 《安全島》— 未竟之狀 / (2023) / 凌中雲, Christine Lee / WURE |  
```

When adding a new entry, regenerate/append to `CONTENT.md` rather than hand-copying an old line's shape — field presence genuinely differs by content type (§4.2), and the `(Year)` in the info line always needs re-deriving from the period field, not copied from the folder's date prefix.

