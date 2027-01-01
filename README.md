# Virginia legislature: 2026, 1st Special Session, raw scrapes (archived)

**Archived. Nothing runs here.** This repo holds the raw output of Govbot's daily OpenStates scrapes of this
finished session, 2026-12-07 to 2026-12-31, after the session had ended. It is not the data most
people want: **for the bills and votes, use [`govbot-archive/va-2026s1`](https://github.com/govbot-archive/va-2026s1)**, which was formatted from
these scrapes. Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/va-2026s1/blob/HEAD/PROVENANCE.md) says
how they were run, formatted and checked.

## What this repo is
- The scrapes: 25 daily runs, 2026-12-07 to 2026-12-31, on GitHub-hosted runners: OpenStates'
  `va` scraper, `csv_bills`. The last, run [52967105175](https://github.com/govbot-archive/va-2026s1-scraper/actions/runs/52967105175), wrote commit [`edeafc5f`](https://github.com/govbot-archive/va-2026s1-scraper/tree/edeafc5f42bb8587dced5480e37346ddf43bd6fc); nothing was scraped after it.
- The data repo's record from before 2026-12-06 was copied from `govbot-history/va-legislation-data`, not built from this repo.
- It was `govbot-openstates-scrapers/va-2026s1-scraper` until 2027-01-01, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/va/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrapes (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
