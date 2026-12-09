# ivantha.github.io

Source for [ivantha.com](https://ivantha.com) — a personal site that's
also the single source of truth for my CV. The site is rendered with
Astro; the CV (academic, casual, and ATS variants) is rendered with
Typst. All consume the YAML data in `data/`.

## Quickstart

```sh
pnpm install
pnpm dev              # http://localhost:4321
```

To build everything (PDFs + site):

```sh
pnpm build            # runs build:cv, then astro build
```

To rebuild just the CVs:

```sh
pnpm build:cv         # produces public/cv/Oshan-Mudannayake-CV{,-Academic,-Plain}.pdf + Oshan-Mudannayake-CV-Plain.txt
pnpm build:cv:academic
pnpm build:cv:casual
pnpm build:cv:ats
pnpm check:cv:ats     # assert the ATS PDF survives text extraction
pnpm build:cv:no-contact  # public/cv/Oshan-Mudannayake-CV-Upwork.pdf, for Upwork
```

The **ATS variant** is a deliberately plain single-column rendering of the
casual CV, for job-application forms that machine-parse an upload. It ships
alongside a plain-text twin (`Oshan-Mudannayake-CV-Plain.txt`) for forms that ask you to paste
instead. It is published at `/cv/Oshan-Mudannayake-CV-Plain.pdf` but linked from nowhere — the
casual CV remains the one the site shows. See `cv/README.md` for why it exists
and how to verify it.

The **no-contact copy** is the casual CV built with `--input contact=false`: the
header keeps only the location (no email, phone, site or profile links) and
every link sets as plain text, because Upwork forbids off-platform contact
details in proposal attachments. It sits in `public/cv/` beside the others but is
never deployed: CI runs `pnpm build`, which doesn't build it, so it only exists
locally. Rebuild it when the CV changes.

Every CV build, `pnpm` or `just`, writes to `public/cv/` (gitignored) and
nowhere else, so there is only ever one copy of each CV to open.

Requires `typst >= 0.15` for the CV build (0.13 mis-encodes "C++" in the PDF text layer). The site itself needs Node
22+ (24 recommended; see `.nvmrc`) and pnpm 10+.

To regenerate the social-share card (`public/og.png`, 1200×630) after
changing the name, tagline, or research interests:

```sh
pnpm build:og
```

This is deliberately *not* part of `pnpm build` — the card is committed,
so the deploy doesn't need `sharp` to render text on CI.

## Editing CV content

All CV data lives in `data/*.yaml`. Pick the file that matches the
section you want to change:

| File | Drives |
|------|--------|
| `personal.yaml` | name, contact, taglines, profile links |
| `education.yaml` | degrees |
| `experience.yaml` | jobs (split research / professional) |
| `publications.yaml` | published + under-review papers |
| `preprints.yaml`, `under-review.yaml`, `in-preparation.yaml` | preprints, under-review (academic CV only), in preparation (academic CV + website) |
| `projects.yaml` | portfolio projects |
| `research.yaml` | research projects (website only — see below) |
| `skills.yaml` | technical skills (casual + ATS CVs) |
| `awards.yaml` | achievements / honours |
| `certifications.yaml` | course / specialization certs |
| `talks.yaml`, `workshops.yaml` | talks (poster/oral/invited), workshops attended |
| `mentoring.yaml`, `volunteering.yaml`, `open-source.yaml`, `scholarships.yaml` | other CV sections |

**Website-only data.** `research.yaml` backs the `/research` page and nothing
else. The Typst CVs build their research section by filtering `experience.yaml`
on `category: research`, so editing `research.yaml` never changes either PDF and
needs no `pnpm build:cv`. Entries group under `status: ongoing | completed` and
render in file order.

**Variant filtering.** Each YAML entry may carry `include_in: [academic, casual]`
to control which CV variant it appears in. Missing tag = visible
everywhere; `include_in: []` (empty list) = hidden from both.

There is no `ats` tag: that variant sets `variant = "casual"` and renders the
casual CV's content through a different renderer, so anything tagged `casual`
appears in the ATS outputs too.

The website renders the union of academic + casual entries. To hide an
entry from the website without changing the CVs, you'd need to add a
`web` literal — currently unused.

**Variant-scoped fields.** Where a value differs between CV variants,
suffix it with `_academic` or `_casual`:

```yaml
role: "Senior Data Science Engineer"   # default
role_casual: "Senior DSE"               # casual override
```

**Linking certificates and papers.** Some YAML entries support an
optional `pdf_url:` to link a local file (e.g. cert PDFs in
`public/certificates/` or paper PDFs in `public/papers/`). Used by the
website to render `[PDF]` / `[Certificate]` links; ignored by Typst.

After any YAML edit, rerun `pnpm build:cv` (or `cd cv && just`) to
refresh the PDFs.

## Static layout

```
public/
├── cv/                  # built Oshan-Mudannayake-CV-Academic.pdf + Oshan-Mudannayake-CV.pdf (gitignored)
├── papers/              # research paper PDFs
├── posters/             # research / talk posters
├── certificates/        # course + competition certificate PDFs
├── og.png               # social-share card (pnpm build:og)
└── robots.txt
```

`sitemap-index.xml` and `rss.xml` are generated at build time by
`@astrojs/sitemap` and `src/pages/rss.xml.ts` respectively.

## CI / deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which:

1. Sets up Node 24 and Typst 0.15.1.
2. Runs `pnpm install --frozen-lockfile` and `pnpm run build` (which
   chains `build:cv` → `astro build`).
3. Uploads `dist/` and deploys to GitHub Pages.

The CNAME is in `public/CNAME` (`ivantha.com`).

## Repository history

The CV used to live in a separate local-only repo. It came in on
2026-05-06 through `git subtree add --squash --prefix=cv`, so its own
history is not here, only one commit holding its state at `f62e9db`.
`main` was made linear on 2026-09-24, which turned that subtree merge
into an ordinary commit. See `cv/README.md` for Typst-side details.
