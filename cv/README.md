# cv

Three Typst CVs (academic, casual, ATS) driven by a single YAML source of
truth. The YAML lives at the repo root in `../data/` and is shared with the
Gatsby site.

## Layout

```
common/loaders.typ # shared YAML loader + variant-filter helpers
fonts/             # shared font pool (Linux Libertine, IBM Plex Sans,
                   # JetBrains Mono, Font Awesome 6)
variants/
  academic/        # serif, Linux Libertine, 8 pages. main.typ + renderers.typ
  casual/          # dark, IBM Plex Sans + JetBrains Mono, 2 pages.
  ats/             # plain single column, 3 pages. Machine-readable first,
                   # but readable too — see the spacing ladder in its
                   # renderers.typ.
```

## Build

```sh
just            # build all three (default)
just academic   # academic CV only
just casual     # casual CV only
just ats        # ATS CV only
just casual-no-contact  # casual CV with no contact details or links (Upwork)
just watch-academic
just watch-casual
just watch-ats
just clean
```

Requires `typst` (>= 0.15) and `just` on PATH.

Outputs go to `../public/cv/`, the same folder the `pnpm build:cv*` scripts
write to, so `just` and `pnpm` never leave two different copies of a CV:

- `Oshan-Mudannayake-CV-Academic.pdf` (academic)
- `Oshan-Mudannayake-CV.pdf` (casual)
- `Oshan-Mudannayake-CV-Plain.pdf` (ATS) and its plain-text twin `Oshan-Mudannayake-CV-Plain.txt`
- `Oshan-Mudannayake-CV-Upwork.pdf` (only from `just casual-no-contact`; CI never
  builds it, so it is never deployed)

`just clean` deletes that folder.

The names carry Oshan's name because the uploaded file's name is what a recruiter sees, and the ATS variant is `Plain` rather than `ATS` for the same reason. Renaming one breaks its `ivantha.com/cv/` URL, which GitHub Pages cannot redirect.

## Fonts

Every face a variant uses must live in `fonts/`. CI builds on a bare Ubuntu
runner with no system fonts installed, so anything referenced but not vendored
falls back silently — the PDF still builds, it just comes out in the wrong
typeface. All vendored faces are OFL.

To check a change hasn't introduced a system-font dependency, build the way CI
effectively does and confirm it still looks right:

```sh
typst compile --root .. --font-path fonts --ignore-system-fonts variants/casual/main.typ /tmp/check.pdf
```

## SSOT conventions

Every entry in a `../data/*.yaml` list that can appear in either CV carries an
`include_in` tag:

```yaml
- include_in: [academic, casual]   # shown in both
- include_in: [academic]           # academic-only
- include_in: [casual]             # casual-only
```

`common/loaders.typ#load-yaml-list(path, variant)` filters on this tag.

When a field differs between variants, the bare key is the default and a
`_academic` / `_casual` suffix overrides it:

```yaml
role: "Senior Data Science Engineer"
location_academic: "Sri Lanka"
location_casual:   "Colombo"
```

Renderers fetch overridable fields via `field(item, key, variant)`.

Typst markup inside YAML strings (e.g. `#super[th]`, `_italic_`) is parsed by
the `md()` helper in each variant's `renderers.typ` — except in the ATS variant,
whose `plain()` helper strips it instead. A superscript is a separate text run
at its own baseline, and extraction splits the word around it.

### The ATS variant does not have its own tag

`ats` is deliberately **not** an `include_in` value. `variants/ats/main.typ`
sets `variant = "casual"` and renders the casual CV's content through a
machine-readable renderer, so it inherits every casual tag and `_casual`
override automatically and cannot drift from the industry CV. Tag an entry
`casual` and it appears in both. There is nothing to keep in sync, and
`../src/content.config.ts` needs no third enum member.

## Data files

| File | Consumers | Notes |
|---|---|---|
| `personal.yaml`       | both | contact, taglines, profile list, casual sidebar blurbs; ATS uses `tagline_casual` as its headline |
| `education.yaml`      | both | academic retains extras + Maliyadeva HS |
| `experience.yaml`     | both | `category: professional\|research` splits academic sections |
| `projects.yaml`       | both | casual uses short `description`, academic uses `description_academic` |
| `skills.yaml`         | both | grouped by category; `category_casual` shortens labels for the casual CV's narrow column |
| `certifications.yaml` | both | `name_casual` override for Oracle entry |
| `awards.yaml`         | both | top-level map: `entries` + `awards_notes_academic` |
| `publications.yaml`   | both | top-level map: `items` + `equal_contribution_note`; structured authors |
| `preprints.yaml`      | academic | structured authors + optional `venue` and `doi_url`/`doi_label` link |
| `under-review.yaml`   | academic | structured authors + optional `venue` annotation |
| `in-preparation.yaml` | academic | same shape as `under-review.yaml`; drafts only, not plans |
| `scholarships.yaml`   | academic | optional `footnote:` per entry |
| `talks.yaml`          | academic | `type: poster\|oral\|invited` buckets |
| `workshops.yaml`      | academic | plain strings |
| `mentoring.yaml`      | academic | plain strings |
| `open-source.yaml`    | academic | `[label]` placeholders in `description` resolve via `links` sidecar |
| `volunteering.yaml`   | academic | plain strings |

## Adding or editing content

1. Find the right YAML file in `../data/`.
2. Edit or add the entry. If variant-scoped, set `include_in`. Tagging `casual`
   also puts the entry in the ATS CV — see above.
3. Run `just` to rebuild.

## Verifying the ATS variant

The ATS CV exists because the casual one does not survive text extraction: the
pdfminer/pypdf family reads OpenType kern offsets as word breaks, so IBM Plex
Sans shreds every word into fragments like `r esear cher`. `pdftotext` hides the
problem by reconstructing boundaries from font metrics, and nothing about it is
visible on screen — so it needs a test, not an eyeball:

```sh
pnpm build:cv:ats && pnpm check:cv:ats
```

`variants/ats/main.typ` sets `kerning: false`, which is what fixes it. Rerun the
check after touching the font, the size, or that flag. It is worth confirming
the check still has teeth as well:

```sh
python3 scripts/check-ats.py --expect-fail public/cv/Oshan-Mudannayake-CV.pdf
```

Measured 2026-12-10 (Typst 0.15.1, pypdf 6.19): the casual CV no longer shreds. Its
phrases extract intact, and the check fails it only on the Font Awesome glyphs in the
contact lines and the underscore fused to the surname. The ATS variant is still the one
to upload: those two failures remain, page 2's columns extract interleaved
(`SKILLS languages = Python ATLAS-RL`), and `kerning: false` keeps it safe if a font or
Typst change brings the shredding back. So the teeth check now passes on those two
failures, not on shredding.

The check also asserts that the page footer is glued to nothing on either side.
That footer exists only because of those two assertions — the casual variant's
prints flush against the next heading and extracts as `1 / 2PROJECTS`. If they
ever fire, remove the footer rather than the assertion.

### Two things not to do to this variant

**Don't add tracking to the section labels.** It is the obvious way to smarten
up bare uppercase headings, and `variants/casual/renderers.typ` does exactly
that. Here it extracts as `E X P E R I E N C E`, and section labels are what a
résumé parser segments a document on — so it would break the one thing the
variant exists for. It would also *pass* `check-ats.py`, whose shredding
heuristic only counts lowercase singletons.

**Don't change one spacing constant on its own.** They are a monotone ladder
(`sp-bind < lead-list < lead-body < sp-item < sp-entry < sp-section`), each
written as the baseline-to-baseline distance it should produce, and the ordering
is the whole point — the first cut of this variant had it inverted, with two
separate bullets sitting closer together than two lines of one sentence. The
reasoning and the per-constant instance counts are in `variants/ats/renderers.typ`.

### Keeping it to three pages

The document is budgeted to exactly three pages and has ~25pt of slack (measured 2026-12-10). Adding
content can tip it to four, which is not a failure but is a regression worth
noticing, so check after any `data/` change that lands in the casual CV:

```sh
for f in CV CV-Plain; do pdfinfo public/cv/Oshan-Mudannayake-$f.pdf | grep Pages; done
```

The casual CV has the same problem with a sharper edge: page 1 holds all of
experience before an unconditional page break, so an overflow doesn't flow, it
strands, and leaves page 2 mostly empty. It silently grew to four pages once
(fixed 2026-12-10). It should be two; the same check covers it. To win back
room, prefer dropping casual entries that repeat a role already listed (a
project that is also a bullet) and `text_casual` rewrites of bullets that wrap
by a word, over touching the spacing constants.
