# FH6 Japan Progression Tracker

A lightweight campaign companion for a custom decade-based Forza Horizon Japan route list. Track completion across **86 events** in five tiers, from 1960s classics through modern hypercars.

**Live site:** [https://ns-1456.github.io/FH6-Progression-Website/](https://ns-1456.github.io/FH6-Progression-Website/)

## Features

- Check off events as you complete them
- Global and per-tier progress bars
- Search and filter by event type
- Expand/collapse tiers; mark or clear an entire tier at once
- **Auto-save** to browser local storage
- **Export / import** progress as JSON (backup or move between devices)
- Reset campaign data

## Usage

Open `index.html` in any modern browser, or use the GitHub Pages link above. Progress is stored locally under the key `fh6_japan_campaign_v1`.

### Backup your progress

1. Click **Export** to download a JSON file.
2. To restore, click **Import** and select that file.

## Local development

No build step required — serve the folder with any static file server, or open `index.html` directly:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Campaign structure

| Tier | Era | Class cap | Events |
|------|-----|-----------|--------|
| 1 | 1960s–1970s | C (600) | 15 |
| 2 | 1980s | B (700) | 17 |
| 3 | 1990s | A (800) | 18 |
| 4 | 2000s–2010s | S1 (900) | 22 |
| 5 | 2020s+ | S2 (998) | 14 |

## License

Personal project — use and adapt freely.
