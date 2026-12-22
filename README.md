# Global Distillation

**A public compendium of AI model distillation: how frontier intelligence is compressed, priced and contested.**

Live: **https://global-distillation.com**

Distillation moves capability from a large teacher model into a small, cheap student. It is
the quiet engine behind most models people actually pay for, the subject of an open dispute
between the largest labs, and a live regulatory question in three jurisdictions. This
dashboard tracks all of it from six perspectives, with a reference library of the methods
themselves.

Global Distillation is published by **AI-Hive**, its parent company. The mission and the
publisher are set out on the [About page](https://global-distillation.com/about). Contact:
**info@hpeteralesso.com**.

Every figure on the site carries a primary source. Numbers that could not be verified are
written as "undisclosed" rather than estimated.

## What is in it

| | |
|---|---|
| Distillation methods, each with its loss function and trade-offs | 27 |
| Models compared on quality, price, latency, context and licence | 74 |
| Papers catalogued, from Bucilă 2006 to 2026 | 46 |
| Policies, bills and rulings tracked across jurisdictions | 27 |
| Companies profiled, including their terms-of-service position | 18 |
| Tools and platforms, with 8 costed recipes | 27 |
| Dated events, 20 August 2006 to 21 December 2026 | 149 |
| Distinct primary sources cited (650 source entries across the eight files) | 491 |

Nine sections: **Overview**, **Academic**, **Financial**, **Political**, **Company**,
**Developer**, **Customer**, the method **Library**, and the **Timeline**, plus a **Compare**
builder for putting teacher and student models side by side, a **Methodology** page and an
**About** page.

### What changed on 22 December 2026

The research files had last been compiled on 3 and 4 September 2026. This revision adds the
record for the rest of the year: 19 dated events, each with its source.

The additions cover four threads. First, the United States government put the allegation in a
formal document: the joint NSA, CISA and FBI advisory AA26-251A of 8 September names six
China-based labs. Second, the scale grew: Anthropic's threat report of 10 September attributes
more than 151 million exchanges to a single campaign, which replaces 28.8 million as the largest
disclosed figure on the site. Third, the labs published measured defences, Anthropic on
12 October and OpenAI on 20 November, and reports followed that extraction had moved to other
models. Fourth, the legislation moved: the FY2027 defence bill that carried the BLADE Act failed
in the House, and its export-control titles then passed both chambers as S. 6088 on 20 and
21 December. That bill was unsigned on 22 December 2026. Three research papers and three market
events from the same period are also recorded.

`timeline.json`, `political.json`, `company.json`, `financial.json` and `academic.json` carry the
new date. `developer.json`, `customer.json` and `library.json` were not revised and keep their
September dates, so model prices and specifications are still as of September 2026.

## Who it is for

**If you are choosing a model to build on**, start at *Customer*. It compares 74 models on
benchmark quality, price per million tokens, latency, context window and licence, marks which
ones are publicly documented as distilled and from which teacher, and ends in a decision guide
for ten common use cases. *Compare* lets you put two to four of them side by side.

**If you are doing the distilling**, start at *Developer*. It covers the libraries, the managed
platforms, the open reasoning datasets, GPU requirements by student size, and eight step-by-step
recipes with realistic cost and time estimates. The *Library* explains the 27 methods behind
them: what signal crosses from teacher to student, whether you need logits or only text, and
what each approach costs you.

**If you are modelling the economics**, start at *Financial*. It carries the frontier-versus-small
price spread, documented training costs for distilled reasoning models, the January 2025 market
shock, and a total-cost-of-ownership model for self-hosting against paying an API.

**If you are writing policy or contracts**, start at *Political* and *Company*. Between them they
track the extraction accusations, export controls, the EU AI Act obligations, congressional
bills, the legal theories that decide whether distillation is theft, and which labs forbid it in
their terms of service.

**If you are doing research**, *Academic* holds the paper record and student-versus-teacher
benchmark retention, and every section's underlying JSON is published for reuse.

## Use the data directly

The site is generated from JSON files that are free to fetch, quote and cite with attribution.
The schema is documented in [`data/SCHEMA.md`](data/SCHEMA.md).

```bash
curl https://global-distillation.com/data/library.json    # 27 distillation methods
curl https://global-distillation.com/data/customer.json   # 74 models compared
curl https://global-distillation.com/data/live.json       # today's live signals
curl https://global-distillation.com/data/about.json      # publisher, mission and contact
```

`llms.txt` at the site root indexes every page and data file for language models and research
agents. Responses are served with `access-control-allow-origin: *`, so browser apps can read
them directly.

## Installation

### What you need

| Requirement | Version | Needed for |
|---|---|---|
| [Git](https://git-scm.com/downloads) | any recent | Cloning the repository |
| [Node.js](https://nodejs.org/) | **22 or newer** | The local server and every build script |
| Python | 3.9 or newer, standard library only | Optional: `scripts/seo_audit.py` and `scripts/gsc_report.py` |
| Chromium, installed through Playwright | installed by the step below | Optional: the smoke test and screenshots |

There is no build step, no bundler and no framework. The site is static HTML, ES modules and
plain CSS, and its three libraries (ECharts, KaTeX, Three.js) are vendored under `vendor/`, so
the pages run with no network access. Only the web fonts are loaded from Google Fonts.

Check the Node version first. If it prints anything below `v22`, install the current LTS from
nodejs.org before going on.

```bash
node --version
```

### macOS and Linux

```bash
git clone https://github.com/alessoh/global-distillation.git
cd global-distillation
npm install
npm start
```

Then open **http://localhost:4173**.

### Windows (PowerShell)

```powershell
git clone https://github.com/alessoh/global-distillation.git
cd global-distillation
npm install
npm start
```

Then open **http://localhost:4173**. Stop the server with `Ctrl+C`.

If you keep a conda environment for the project, activate it before the Python scripts. Node
does not need it, and conda does not have to supply Node as long as `node --version` reports 22
or newer.

```powershell
cd C:\Users\<you>\global-distillation
conda activate global-distillation
python scripts\seo_audit.py
```

To create that environment on a new machine, with Node included:

```powershell
conda create -n global-distillation -c conda-forge python=3.12 "nodejs>=22"
conda activate global-distillation
```

### Browse without installing anything

`npm install` pulls one package, Playwright, which is used only by the smoke test, the
screenshot helper and nothing else. To read the site locally without it, skip the install:

```bash
node scripts/serve.mjs          # serves http://localhost:4173
node scripts/serve.mjs 8080     # or choose a port
```

### Optional: the test browser

The smoke test and the screenshot helper need Chromium once:

```bash
npx playwright install chromium
npm start                        # in one terminal
npm run smoke                    # in another
```

### Check that the install worked

1. `npm start` prints the address and the home page loads with its charts.
2. http://localhost:4173/about shows the publisher, the mission and the contact address.
3. `npm run validate` ends with `All structured data valid.`
4. `python scripts/seo_audit.py` ends with `0 failure(s), 0 warning(s)`.

### Rebuild after editing data

The pages a search engine reads are generated from `data/*.json`. After changing any data file,
or `data/about.json`, regenerate them and validate:

```bash
npm run prerender
npm run gen-llms
npm run gen-schema
npm run validate
```

`npm run build:static` runs the same steps after first refreshing `data/live.json` from the
network, which is what the daily workflow does.

### Commands

| Command | What it does |
|---|---|
| `npm start` | Serve the site at http://localhost:4173 |
| `npm run update-data` | Refresh `data/live.json` from arXiv, Hugging Face, GitHub and Hacker News |
| `npm run smoke` | Walk every route and interaction, failing on any console error |
| `npm run prerender` | Write one crawlable static HTML page per route (including `/about`), the home page body and its description, and `sitemap.xml` |
| `npm run gen-llms` | Regenerate `llms.txt`, `llms-full.txt` and `data/answers.json` |
| `npm run gen-schema` | Refresh the JSON-LD graph in `index.html` and `assets/schema/*.json` |
| `npm run validate` | Check every JSON-LD block, canonical and Open Graph tag |
| `npm run build:static` | All of the above, in the order the daily workflow runs them |
| `npm run shot -- <url> <out.png> --full` | Screenshot a page for review |
| `python scripts/seo_audit.py` | Offline SEO and GEO audit of every route, the sitemap, `robots.txt` and the llms files |
| `python scripts/gsc_report.py <export.zip>` | Explain click-through from a Google Search Console export |


### Layout

```
index.html            app shell
assets/css/app.css    the whole design system
assets/js/            app.js (router) hero.js (Three.js) render.js library.js palette.js
data/*.json           one file per perspective, plus live.json; schema in data/SCHEMA.md
data/about.json       publisher, parent company, mission and contact for the About page
<route>/index.html    generated, crawlable copy of each route; do not edit by hand
scripts/              serve, update-data, prerender, gen-llms, gen-schema, validate, smoke, audit
vendor/               ECharts, KaTeX, Three; vendored, no CDN
DESIGN.md             tokens, components, chart style guide, accessibility bar
```

## Daily updates

The dashboard is static. Two things change: `data/live.json`, refreshed automatically once a
day, and the research files, revised by hand and dated individually.

- `scripts/update-data.mjs` (Node 22, no dependencies) fetches:
  - **arXiv**: total papers matching `"knowledge distillation"`, new papers in the last
    30 days, a per-year count since 2015, and the 12 most recent papers (one polite
    request every 3 s, per arXiv's API policy).
  - **Hugging Face**: number of models matching `distill`, the 15 most downloaded, and
    downloads/likes for a fixed list of tracked distilled and small models.
  - **GitHub**: stars, forks and last push for the main distillation, fine-tuning and
    inference repos (set `GITHUB_TOKEN` to raise the rate limit; optional).
  - **Hacker News**: the 20 latest stories about distillation via the Algolia API.
- Every source is isolated. If one fails, the error is listed in `live.json.errors` and the
  previous value is kept, so a flaky API never blanks the dashboard.
- `.github/workflows/daily-update.yml` runs at 06:17 UTC (and on demand via *Run workflow*)
  and commits `data/live.json` and the regenerated pages to `main` as `github-actions[bot]`
  when they changed.

Run it locally with `npm run update-data`.

## Deployment

`vercel.json` serves the site with no build step, caches `data/*.json` for 5 minutes in the
browser and an hour at the edge, and marks `vendor/` immutable.

Two deploy paths are supported and the daily workflow handles both:

1. **Vercel Git integration** (preferred, no secrets). Connect the repository in the Vercel
   dashboard and every push to `main` redeploys, including the daily data commit.
2. **Token deploy** (fallback, when the Git integration is not connected). Add repository
   secrets `VERCEL_TOKEN`, `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID` and the workflow deploys
   with the Vercel CLI. The org and project ids are in `.vercel/project.json`; create a token
   at https://vercel.com/account/tokens.

## About and contact

Global Distillation is a project of AI-Hive, its parent company. Its mission is to give anyone
who builds, buys, regulates or studies AI models one accurate, sourced and freely reusable
account of model distillation. The full statement is at https://global-distillation.com/about
and is edited in `data/about.json`.

Questions, corrections and licensing enquiries: **info@hpeteralesso.com**.

## Contributing a correction

Accuracy matters more here than features. If a figure is wrong, open an issue or a pull request
against the relevant `data/*.json` file with the corrected value and a primary source URL. The
same standard applies to every entry: a claim without a source does not go in, and a number that
cannot be verified is marked "undisclosed".

## Licence

MIT. See [LICENSE](LICENSE). Text and figures are free to reuse with attribution to Global
Distillation and to the original source of each figure, which is cited on the page.
