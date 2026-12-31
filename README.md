<p align="center"><img src="icon-192.png" width="120" alt="Study Journal icon"></p>

# Study Journal
An offline-first study planner that runs in the browser and installs like an app.

## Features
- Daily checklist with live progress
- Learning tracker with CSV import and export
- Study timer and Pomodoro, with a revision schedule
- Planner, library, tests, screen-time log and graphs
- Themes with light and dark mode; menu in English or Bangla
- Backup and restore

## Publish with GitHub Pages
1. Create a repository and upload everything in this folder.
2. Open Settings > Pages, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open the link GitHub shows, then choose **Install app** or **Add to Home screen**.

## Run locally
`python3 -m http.server`, then open http://localhost:8000

## Privacy
Records stay in your browser. Clearing site data erases them, so download backups.

## License
MIT


## Classic Academic Luxury dashboard update

This release refines the dashboard with the existing maroon, ivory and antique-gold identity.
The Subject area is presented as **Learning** throughout the interface. The dashboard includes
an animated daily checklist progress indicator, weekly-goal and upcoming-revision widgets,
and a learning-science panel with DOI-linked research references.

The learning-science notes summarize published research on progress monitoring, retrieval
practice, spaced practice and sleep-dependent memory consolidation. They are educational
summaries, not claims that this app itself has been clinically or experimentally validated.

The service-worker cache was versioned to `study-journal-v4` and now precaches the maskable
app icon so an installed copy can update cleanly and retain the full icon set offline.
