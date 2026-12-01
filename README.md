# Recherche Tino

Daily watch of strategy consulting and corporate strategy offers (internships, graduate programmes, CDI/CDD, VIE) for Tino. Paris first, then Europe, then the world.

- Site: `index.html` (one page, no build step).
- Data: `data/jobs.json` (offers), `data/calendar.json` (recruitment campaigns and deadlines), `data/discover.json` (roles and paths to explore), `data/digest.json` (weekly summary), `data/meta.json` (last update times).
- Updates: a scheduled Claude task adds new offers every morning; another one, every Monday, refreshes the deadlines calendar, adds Discover ideas and writes the weekly digest. They only append; they never edit or delete an existing offer.
- Fit score (0-100) on every offer, computed in the page from role, location, contract and start date, your target list, your interests and freshness, minus watch-outs (experience, languages, work permit). Sectors never change the score. "Best for me" is the default sort; tap a score to see the breakdown.
- Applications tab: track each application by stage (Saved → Preparing → Applied → Online test → Interview → Final round → Offer / Rejected / Withdrawn), with a next step, a date, notes and history. Anything due within 3 days, applications with no news for 14 days and saved offers closing within 10 days show under "Your next steps". Saved in the browser and, when the vault key has Contents read & write access, synced to `applications.json` in the private repo recherche-tino-contacts. Backup download/restore included.
- Prep sheet on every offer: score breakdown, employer facts (from the firm profile), the usual process for that type of employer, case themes, your 3 most relevant stories, questions to ask, a checklist with your notes, and a ready-made deep-prep request for Claude.
