# GSC Generative AI vs Non-AI Overlay

A JavaScript bookmarklet for Google Search Console that copies the **Generative AI** report's **clicks, impressions and CTR** onto the main **Search results** performance chart, and calculates an estimated **non-AI** (classic) performance line by subtracting AI from the standard totals.

Search Console reports generative AI activity (AI Overviews and AI Mode) in a separate report, so you can't see it next to your total performance. This bookmarklet copies the lines from one report to the other and shows three views side by side, without double-counting:

| View | Meaning |
| --- | --- |
| **Standard Search** | The normal Search results report. **Already includes** AI activity. |
| **Generative AI** | The Generative AI report (AI Overviews and AI Mode grouped together). A subset of standard. |
| **Non-AI (derived estimate)** | Standard minus Generative AI. |

> **Status: experimental.** Google doesn't expose the Generative AI report through the Search Analytics API or the BigQuery export, so this bookmarklet reads the chart as it is drawn on screen.

## What it does

- Captures **clicks, impressions and CTR** from **Performance → Search results → Generative AI**, including the **previous period** when Compare is on.
- Draws them on the main **Search results** chart, at true values on the chart's own axes:
  - AI impressions: **grey line** (the original styling)
  - AI clicks: **dark blue-grey line**
  - AI CTR: **pink line**
  - Previous period: the same colours, **dashed and lighter**
- Calculates **non-AI** values per day:
  - Non-AI clicks = standard clicks − AI clicks
  - Non-AI impressions = standard impressions − AI impressions
  - Non-AI CTR = non-AI clicks ÷ non-AI impressions (CTR and position are **never subtracted directly**)
- Shows a **hover tooltip** with three labelled blocks: Standard Search, Generative AI, and Non-AI (derived estimate), plus previous-period values where available. A dot marks the hovered day on each AI line.
- Optionally draws the non-AI estimate as **teal dashed lines** (**Non-AI lines** toggle, off by default).
- Shows **period totals** in the panel (standard, AI and derived non-AI) taken from the report's top-level tiles, not from query-level data.
- Redraws itself when you resize the window or change the chart.

AI clicks are already counted inside standard totals. The overlay plots them as separate lines and **never adds them on top**.

![The main Search results performance report in year-over-year Compare mode, where the AI lines are drawn](Screenshot%202026-12-02%20154045.png)

## Requirements

- A Search Console property in **English** (add `?hl=en` to the URL) that has the **Generative AI report**. Google rolled it out to all sites on 31 August 2026. Data starts from **18 May 2026**.
- A **web** search type. The Generative AI report doesn't cover Image, Video or News, so the overlay is hidden for those.

## Installation

Install it as a **bookmark**, not by pasting into the address bar.

1. Open [`bookmarklet.txt`](bookmarklet.txt), select all and copy. It should start with `javascript:(function`.
2. Bookmark any page (Ctrl/Cmd+D), then open the bookmark manager (Ctrl/Cmd+Shift+O).
3. Right-click the new bookmark → **Edit**.
4. Name it, for example `GSC AI overlay`, and paste the code into the **URL** field.

## Usage

### 1. Capture the Generative AI data

1. Go to **Performance → Search results → Generative AI**.
2. Set the date range, Compare option and filters you want. They **must match** what you'll use on the main report: dates, property, and any Page, Query, Country, Device or Search appearance filter.
3. Click the bookmarklet. It switches on the Total clicks, Total impressions and Average CTR metrics if they're off, then captures automatically.
4. The panel reports what it captured, for example *"Captured Generative AI clicks, impressions, CTR for 31/08/2026 - 30/11/2026 (92 days), including previous period. Filters: none."*

![The Generative AI features report in Search Console](generative-ai-report.png)

### 2. View the overlay on the main report

1. Open **Performance → Search results**. Don't reload the page.
2. Keep **Total clicks**, **Total impressions** and **Average CTR** switched on. The bookmarklet turns on any that are off. If it can't, use **Turn on missing metrics now**.
3. The AI lines appear on the chart. Hover over the chart to compare standard, AI and non-AI values for that day.


**AI Overlayer Demo** in full on the search results report 
![The Generative AI features report in Search Console](ai%20overlayer%20demo.png)


### Hover tooltip

| Block | Source |
| --- | --- |
| **Standard Search (includes AI)** | The native tooltip numbers when they can be read exactly, otherwise values read from the chart (labelled "from chart"). |
| **Generative AI (AI Overviews + AI Mode)** | Your captured Generative AI report data for that date. |
| **Non-AI (derived estimate\*)** | Standard minus AI, calculated per day. CTR is non-AI clicks ÷ non-AI impressions. |

Previous-period values appear as *(prev …)* when Compare is on in both reports.

### Panel buttons

| Button | What it does |
| --- | --- |
| **Overlay: ON/OFF** | Shows or hides the overlay. |
| **AI scale: true values / fit to chart** | Real values on the chart's axes, or AI lines stretched to the same peak as the standard line. The "fit" height is not a real value. The tooltip always shows true values. |
| **Non-AI lines: ON/OFF** | Draws the derived non-AI estimate as teal dashed lines. The tooltip always includes non-AI values. |
| **Page type: auto / forced** | Overrides detection of the Generative AI report vs Search results page if auto-detection is wrong. |
| **Turn on missing metrics now** | Clicks the Clicks, Impressions and CTR tiles that aren't showing on the chart. |
| **Capture this chart now (manual)** | Re-captures the current chart if automatic capture didn't run. |
| **Diagnostics (if it fails)** | Shows a text box describing what the script found: series, axes, dates, tiles, stored data, URL parameters and tooltip detection. Useful for bug reports. |
| **Clear captured data** | Deletes the saved capture. |
| **Close** | Removes the panel, lines and tooltip. Clicking the bookmarklet again does the same. |

The panel also shows **period totals** (standard, AI and derived non-AI) when the chart's date range exactly matches the captured range.

## How the numbers are matched

- **By date, not position.** Dates are read from the chart's x-axis (including `M/D/YY` labels) and each AI value is matched to the same day. Non-AI figures appear only for days present in both reports. The status line shows coverage, for example *"clicks 92/92"*.
- **Filters and property are checked.** The capture stores the property and any Page, Query, Country, Device or Search appearance filters from the URL. If they differ on the Search results page, the overlay is hidden with a message showing both sets, and a new capture with different filters replaces the old one.
- **Search type is checked.** Anything other than web hides the overlay.
- **Totals use the report tiles.** Period totals come from the top-level Total clicks, Total impressions and Average CTR tiles on both reports, not from query-level exports, which can differ because of anonymised queries.
- **Negative results are not shown.** If AI exceeds standard for a day by more than rounding noise, the non-AI value shows as *n/a*.

## Limitations

- **Reads the screen, not an API.** Changes to Google's markup can break it.
- **Chart-derived values are approximate.** Daily values are rebuilt from chart geometry, so small counts can be off by a few units. Exact numbers are used where the native tooltip shows plain figures (not abbreviated, like 1.2K).
- **Rounded period totals.** The tiles abbreviate values (for example "13.1M"), so period totals and their non-AI subtraction are rounded.
- **Non-AI is an estimate.** A query can trigger both an AI feature and a traditional result, so impressions can overlap and non-AI impressions may be understated. Clicks don't overlap in the same way. AI Overviews and AI Mode are grouped together and can't be separated.
- **Filters are read from the URL.** A filter held elsewhere in the page can't be detected, so check the captured filters shown in the status line.
- **Previous-period detection is best-effort.** Comparison lines are identified by dashed style or series name. Run Diagnostics if they don't appear.
- **Re-capture after changing dates or filters.** The overlay uses the most recent capture and tells you when the range or filters differ, but it can't know your intent.
- **No persistence across reloads.** After a full page reload, click the bookmarklet again. Your capture is still saved in the browser.
- **Generative AI is already inside the standard totals.** The report is a subset of your existing numbers, not an addition to them.
