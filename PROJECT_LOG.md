# PROJECT_LOG — HamilinHub

**Append-only.** Add new entries at the bottom; never edit or delete past lines (if something turns out wrong, add a new line saying so). Record key changes, decisions, gotchas, and things Hamish asked for. Format: `- YYYY-MM-DD — [change|request|decision|bug|todo] text`.

_Entries up to 2026-10-10 were backfilled from memory notes — dates are the ones recorded there. Little has been done in this repo since the initial build; the working tree was last seen on `feature/initial-scaffold`._

## Log

- 2026-08-09 — [change] Initial scaffold: static site with a live palette switcher covering the 8 explored directions; Star/Guide tiles link to the real domains, Cards/Lacmane are unlinked placeholders. Hero headline and tile copy left blank for Hamish to write.
- 2026-08-09 — [decision] hamilin.com is the canonical Hub domain; hamilinhub.com / .co.uk are vanity domains that redirect to it.
- 2026-08-10 — [change] Domains verified live (hamilin.com with valid HTTPS; .co.uk and vanity redirects working).
- 2026-08-09 — [decision] No `Co-Authored-By: Claude` trailer on any Hamilin commit — Hamish's explicit, standing request (applied retroactively to Hub and Guide's pushed commits at the time).
- 2026-08-10 — [todo] Open: favicon, "WIP" disclaimer and SEO pass still outstanding for the Hub.
- 2026-10-10 — [request] Hamish asked for an append-only PROJECT_LOG.md per repo. Created this file.
- 2026-11-19 — [change] AGENTS.md: added the 'Pre-push visual check' standing rule (all pages at phone/tablet/laptop/desktop sizes before any push) + CLAUDE.md pointer. Not committed.
- 2026-11-21 — [change] AGENTS.md (pre-push visual check rule) + CLAUDE.md pointer added; PROJECT_LOG.md committed for the first time. Pushing on feature/agents-md-prepush-check.
- 2026-12-20 — [request] Hamish: a free pipeline in every repo. Added GitHub Actions site checks (data, links, log, and every page at the 7 pre-push sizes), see AGENTS.md "Pipeline". GitHub rather than GitLab because the repos are on GitHub, where it is free, and GitLab needs a paid plan to run pipelines for GitHub repos.
- 2026-12-23 — [decision] Hamish: remove GitHub Actions entirely, because his GitHub usage page shows amounts against these repos. Removed the site checks (workflow, scripts, and the Pipeline section in AGENTS.md). Do not add pipelines again unless he asks. The pre-push visual check stays manual.
