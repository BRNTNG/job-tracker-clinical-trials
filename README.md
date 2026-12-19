# Job Tracker — Clinical Trial roles

Duplicate of [BRNTNG/job-tracker-real-estate](https://brntng.github.io/job-tracker-real-estate/)
with the same parameters, sources and automation — but for **clinical trial /
clinical operations roles only**, and at **all levels** (the real estate
tracker is junior/associate only; Brian chose all levels for this one on
2026-12-19, since Clinical Trial Manager roles are usually mid-senior).

Live site (once pushed and GitHub Pages is enabled):
https://brntng.github.io/job-tracker-clinical-trials/

## What it tracks

- **Roles (clinical trial only):** clinical trial manager (incl. senior),
  clinical trial associate / coordinator / specialist, clinical research
  associate / coordinator, clinical operations manager / associate /
  coordinator, director clinical operations, clinical project manager,
  clinical study manager, study start-up. Not general pharma roles
  (sales, market access, regulatory, etc.).
- **Where:** Toronto / GTA for location searches (explicit GTA municipality
  filter) + remote Canada for the remote queries
- **Level:** all levels — no LinkedIn experience-level filter and no
  senior-title filter
- **Relevance filter (2026-12-19):** LinkedIn/Job Bank search is loose
  (Job Bank's RSS largely ignores the search string), so a title/company
  relevance filter keeps only clinical trial / clinical research /
  clinical operations roles — plus generic trial-function titles (project
  management, quality, data, safety) at CRO/clinical-research employers.
  Food service, spa, dental, nursing, patient-care, pharmacy,
  medical-affairs, regulatory, sales and generic project roles are
  dropped, as are care-delivery/insurance "clinical operations" titles;
  hospital research titles (research coordinator/ethics) still count.
  Stored listings that fail the filter are pruned on every run. First
  audit: 35 of 108 live listings kept.
- **Sources:** LinkedIn (guest), federal Job Bank, We Work Remotely, Dice —
  same fetch functions as the real estate tracker
- **Queries:** 18 LinkedIn (14 Toronto + 4 remote Canada), 6 Job Bank, 4 Dice
  — see `config.json` (the fallback `EMBEDDED_CONFIG` in `app.py` matches it exactly)
- **Categories:** Study Start-up / Site Activation, Clinical Trial
  Management, Clinical Operations, Clinical Research Associate / Monitoring,
  Clinical Project Management, Clinical Trial Coordination

## How it runs

- `app.py` fetches, dedupes by normalized title + company, stores in SQLite
  (`jobs.db`), prunes listings older than 90 days, renders `dashboard.html`
  and, with `JT_BUILD_PAGE=1`, builds the compact published `index.html`
  (max 200 listings, ~95k chars).
- GitHub Actions (`.github/workflows/update-jobs.yml`) runs twice a day on the
  Toronto AM/PM slot gate — cron `0 4,5,16,17 * * *` UTC, gated by
  `last_slot.txt` — and commits `index.html`, `dashboard.html`, `jobs.db`
  and `last_slot.txt` back to the repo.
- Dashboard localStorage keys are `jt_ct_bookmarks` / `jt_ct_applied` /
  `jt_ct_notinterested`, so Saved / Applied / Not Interested marks do not
  collide with the other trackers on the same `brntng.github.io` origin.

## Run locally

```bash
JT_NO_PUBLISH=1 JT_BUILD_PAGE=1 python3 app.py   # fetch + store + render + build index.html
python3 app.py --render                          # only re-render dashboard.html
python3 -c "import app; open('index.html','w').write(app.build_page())"  # rebuild index.html from dashboard.html
```

## Setup for a new GitHub repo

1. Create `BRNTNG/job-tracker-clinical-trials`, push this directory as its root.
2. Enable GitHub Pages from the `main` branch / root.
3. The workflow needs only `contents: write` (already declared) — no secrets.
