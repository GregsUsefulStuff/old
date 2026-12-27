# Wing Watch: Lakewood, Wisconsin

A bird-themed dashboard of new, rare, and out-of-season wildlife within 20 miles of Lakewood (Oconto County, WI),
updated twice a day from iNaturalist and eBird. Hosted free on GitHub Pages.

Tabs: Birds, Mammals, Reptiles & amphibians, Fish, Insects & spiders. No plants.

## Set it up

1. Create a new GitHub repo and upload everything in this folder, **including the hidden `.github` folder**.
   If `.github/workflows/update.yml` didn't upload (Finder hides it), use *Add file -> Create new file*, type
   `.github/workflows/update.yml` as the name, and paste in the contents of `SETUP-workflow-update.yml`.
   Check that `scripts/fetch.py`, `config.json`, `docs/index.html`, `docs/favicon.svg`, and `docs/data.json` all show up in the repo.
2. Add your eBird API key (https://ebird.org/api/keygen) as a repo secret named `EBIRD_API_KEY`
   (*Settings -> Secrets and variables -> Actions*). Paste it without pressing Enter afterwards.
3. *Settings -> Actions -> General -> Workflow permissions -> Read and write permissions.*
4. *Settings -> Pages -> Build from branch -> `main` / `/docs`.*
5. *Actions -> Update sightings -> Run workflow.* The first run builds the baselines and takes several minutes.

## How "unusual" is decided

The last 14 days of sightings are compared with 8 years of research-grade iNaturalist records in the same circle.

| Flag | Meaning |
|---|---|
| First here! | no baseline record |
| Rare visitor | 2 or fewer baseline records |
| Off-season | usually here (5+ records) but none at this time of year |
| eBird rarity | eBird's own "notable" list (birds only) |

Lakewood is a quiet corner for iNaturalist, so expect a lot of "First here!" flags on ordinary species,
especially for insects, until the baseline fills in. eBird's rarity list is the most reliable signal for birds.
If it's too noisy, raise `rare_threshold`, lengthen `baseline_years`, or shorten `window_days` in `config.json`.

Everything (location, radius, groups) is in `config.json`.
