# GSC Generative AI Impressions, Clicks & CTR Overlay

A JavaScript bookmarklet for Google Search Console that takes the impressions line from the **Generative AI** performance report and overlays it as a **grey line** on the main **Search results** performance chart.

Search Console reports generative AI impressions (AI Overviews and AI Mode) in a separate report, so you can't see them next to your total impressions. This bookmarklet copies the line from one report to the other, so you can see how much of your impression volume comes from generative AI features.

> **Status: experimental.** Google doesn't expose the Generative AI report data through the Search Analytics API or the BigQuery export, so this bookmarklet reads the chart as it is drawn on screen. 
>

## What it does

- Captures the impressions, Clicks & CTR linea from **Performance → Search results → Generative AI**.
- Draws it on the main **Performance → Search results** chart as:
  - Clicks: a **solid grey line**  for the current period
  - Impressions: a solid **yellow line** for the current period
  - CTR: a solid **pink line** for the current period
- Plots on the chart's Impressions, clicks and CTR axis at true values, or optionally scaled to match the peak of your impressions, CTR and clicks line.
- Redraws itself if you resize the window or change the chart.

Hover over the data points to compare AI metrics vs traditional metrics

![The main Search results performance report in year-over-year Compare mode, where the pink line is drawn](overlayer-clics-ai.png)

## Requirements

- A Search Console property in **English** (add ?hl=en in the URL bar) that has the **Generative AI report**. Google rolled it out to all sites on 31 August 2026. The data starts from **18 May 2026** and shows impressions, clicks and CTR from AI search.

## Installation

Install it as a **bookmark**, not by pasting into the address bar.

1. Open [`bookmarklet.txt`](bookmarklet.txt), select all and copy. It should start with `javascript:(function`.
2. Bookmark any page (Ctrl/Cmd+D), then open the bookmark manager (Ctrl/Cmd+Shift+O).
3. Right-click the new bookmark → **Edit**.
4. Name it, for example, `GSC AI overlay`.

## Usage

### 1. Capture the Generative AI data

1. In Search Console, go to **Performance → Search results → Generative AI**.
2. Set the date range, Compare option and filters you want. They must match what you'll use on the main report, including the dates, Search type, and any Page, Country or Device filter.
3. Wait for the chart to load, then click the bookmarklet.
4. A panel appears at the bottom right and reports what it captured, for example *"Captured 28 points (plus the dotted previous-period line)…"*.
![The Generative AI features report in Search Console, showing the impressions line the bookmarklet captures](generative-ai-report.png)

### 2. View the overlay on the main report

1. Open **Performance → Search results** from the left menu. Don't reload the page.
2. Keep **Total impressions**, **Total Clicks** and **CTR** ticked.
3. The grey, yellow and pink lines (and dashed previous-period line) appear on the chart.

Example of **AI CTR**
![The main Search results performance report in year-over-year Compare mode, where the pink line is drawn](searc-results-ctr.png)

Example of **AI Clicks**
![The main Search results performance report in year-over-year Compare mode, where the pink line is drawn](search-report-clicks.png)

Example of **AI Impressions**
![The main Search results performance report in year-over-year Compare mode, where the pink line is drawn](search-report-impressions.png)



### Panel buttons

| Button | What it does |
| --- | --- |
| **Overlay: ON/OFF** | Shows or hides the grey lines. |
| **Scale: true values / fit to chart** | Switches between real values on the Impressions, CTR, clicks axis and stretching the grey, pink and yellow lines to the same peak as your impressions line. The "fit" height is not a real value. |
| **Capture this chart now (manual)** | Re-captures the current chart by hand if automatic capture didn't run. |
| **Diagnostics (if it fails)** | Shows a text box describing what the script found on the chart. Useful for bug reports. |
| **Clear captured data** | Deletes the saved capture. |
| **Close** | Removes the panel and the lines. Clicking the bookmarklet again does the same. |


## Limitations

- **Reads the screen, not an API.** Changes to Google's markup can break it.
- **Date and filter matching is manual.** The overlay uses the most recent capture and doesn't check that your dates and filters match. If the number of points differs between the two charts, it aligns to the latest date and warns you, but a stale capture with the same number of days won't be flagged. Re-capture after changing dates or filters.
- **Assumes daily granularity** and the same end date on both reports, so points are matched by position, counting back from the latest date.
- **Rounded axis labels.** GSC rounds its labels (for example "13k"), so the grey line may be off by a few pixels.
- **Impressions only.** The Generative AI report has no click data.
- **No persistence across reloads.** After a full page reload, click the bookmarklet again. Your capture is still saved.
- **Generative AI is already inside total impressions.** The report is a subset of your existing impressions, not an addition to them.
