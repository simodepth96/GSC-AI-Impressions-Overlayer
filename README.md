# GSC Generative AI vs Non-AI Overlay

A JavaScript bookmarklet for Google Search Console that copies the **Generative AI** report's **clicks, impressions and CTR** onto the main **Search results** performance chart and calculates **non-AI** (classic) performance by subtracting AI from the standard totals, without double-counting.

| View | Meaning |
| --- | --- |
| **Standard Search** | The normal Search results report. It **already includes** AI activity. |
| **Generative AI** | The Generative AI report (AI Overviews and AI Mode grouped together). A subset of standard. |
| **Non-AI** | Standard minus Generative AI, per day. |

> **Status: experimental.** Google doesn't expose the Generative AI report through the Search Analytics API or the BigQuery export, so the bookmarklet reads Search Console's own chart and hover tooltips on screen.

![AI Overlayer Demo](/ai-overlayer-demos.png)
## What it does

- Captures **clicks, impressions and CTR** from **Performance → Search results → Generative AI** (and the previous period when Compare is on).
- Reads the **exact daily values** from Search Console's own hover tooltip, on both reports, instead of estimating them from the chart (see [Exact values](#exact-values)).
- Draws the AI lines on the main **Search results** chart at true values:
  - AI impressions: **grey line**
  - AI clicks: **dark blue-grey line**
  - AI CTR: **pink line**
  - Previous period: same colours, **dashed and lighter**
- Calculates **non-AI** per day:
  - Non-AI clicks = standard clicks − AI clicks
  - Non-AI impressions = standard impressions − AI impressions
  - Non-AI CTR = non-AI clicks ÷ non-AI impressions (CTR and position are **never subtracted directly**)
- Shows a **hover tooltip** with two blocks: Generative AI, and Non-AI. Search Console's own tooltip already shows the standard figures, so they're not repeated.
- Optionally draws non-AI as **teal dashed lines** (**Non-AI lines** toggle, off by default).
- Shows **period totals** in the panel (standard, AI, derived non-AI) from the report's top-level tiles.
- The panel can be **minimised** with the **–** button while you analyse.

AI clicks are already counted inside standard totals. The overlay plots them as separate lines and **never adds them on top**.

## Requirements

- A Search Console property in **English** (add `?hl=en` to the URL) with the **Generative AI report**. Google rolled it out to all sites on 31 August 2026; data starts from **18 May 2026**.
- A **web** search type. The overlay is hidden for Image, Video and News.
- The chart must be **scrolled into view** while the bookmarklet reads values.

## Installation

Install it as a **bookmark**, not by pasting into the address bar.

1. Open [`bookmarklet.txt`](bookmarklet.txt), select all and copy. It should start with `javascript:(function`.
2. Bookmark any page (Ctrl/Cmd+D), then open the bookmark manager (Ctrl/Cmd+Shift+O).
3. Right-click the new bookmark → **Edit**.
4. Name it, for example `GSC AI overlay`, and paste the code into the **URL** field.

## Usage

### 1. Capture the Generative AI data

1. Go to **Performance → Search results → Generative AI**.
2. Set the date range, Compare option and filters you want. They **must match** the main report: dates, property, and any Page, Query, Country, Device or Search appearance filter.
3. Scroll the chart into view and click the bookmarklet. It switches on Total clicks, Total impressions and Average CTR if needed, captures the chart, then **reads the exact value for each day** from the hover tooltip. Progress shows as *"Reading exact values 23/92..."*. Leave the mouse alone until it finishes.
4. The panel reports the result, for example *"Generative AI report: exact values read for 92/92 days."*

### 2. View the overlay on the main report

1. Open **Performance → Search results**. Don't reload the page.
2. Keep **Total clicks** and **Total impressions** switched on (the bookmarklet turns them on if it can; otherwise use **Turn on missing metrics now**). The bookmarklet reads the exact standard value for each day the same way.
3. The AI lines appear. Hover the chart to see AI and non-AI values for that day.

### Hover tooltip

| Block | Source |
| --- | --- |
| **Generative AI (AI Overviews + AI Mode)** | Your captured Generative AI report values for that date. Labelled *"estimated from chart"* if not read exactly. |
| **Non-AI (exact: standard minus AI)** | Standard minus AI for that day, when both are exact. Otherwise labelled **Non-AI (estimate)**. |

Previous-period values appear as *(prev …)* when Compare is on in both reports.

## Exact values

The non-AI figure is only as accurate as its two inputs, so the bookmarklet reads both from Search Console's hover tooltips:

- **On the Generative AI report**, it hovers every day of the chart and records the tooltip's clicks and impressions.
- **On Search results**, it does the same for the standard clicks and impressions.
- **Date check:** a value is only used if the tooltip's date matches the day being read.
- **Hovering also teaches it.** Any day you hover yourself on either report is recorded exactly.
- **CTR is recalculated** from the exact clicks and impressions, not taken from the rounded tooltip CTR.

A day is labelled **exact** only when both the standard and AI values for that day were read from tooltips. Otherwise the tooltip says **estimate**, and the values come from the chart's geometry, which can be off by a few units.

The status line shows coverage, for example *"Exact values: standard 92/92 days, AI 92/92 days"*.

## Panel buttons

| Button | What it does |
| --- | --- |
| **– / +** | Minimises or expands the panel. |
| **Overlay: ON/OFF** | Shows or hides the overlay. |
| **AI scale: true values / fit to chart** | Real values on the chart's axes, or AI lines stretched to the standard line's peak. The tooltip always shows true values. |
| **Non-AI lines: ON/OFF** | Draws non-AI as teal dashed lines. The tooltip always includes non-AI values. |
| **Page type: auto / forced** | Overrides detection of the Generative AI report vs Search results page. |
| **Turn on missing metrics now** | Clicks the Clicks, Impressions and CTR tiles that aren't showing. |
| **Re-scan exact values** | Reads the exact daily values again. Use it after changing dates or filters. |
| **Probe tooltip (hover chart, wait 3s)** | Hover the chart for 3 seconds and it reports whether it can find and read Search Console's tooltip. Useful if exact values don't work. |
| **Capture this chart now (manual)** | Re-captures the chart if automatic capture didn't run. |
| **Diagnostics (if it fails)** | Shows what the script found: series, axes, dates, tiles, stored data, URL parameters. |
| **Clear captured data** | Deletes the saved capture. |
| **Close** | Removes the panel, lines and tooltip. |

The panel also shows **period totals** when the chart's date range exactly matches the captured range.

## How the numbers are matched

- **By date, not position.** Dates are read from the chart's x-axis (including `M/D/YY` labels). Non-AI appears only for days present in both reports.
- **Filters and property are checked.** The capture stores the property and any Page, Query, Country, Device or Search appearance filter from the URL. If they differ on Search results, the overlay is hidden with a message, and a new capture with different filters replaces the old one.
- **Search type is checked.** Anything other than web hides the overlay.
- **Totals use the report tiles**, not query-level exports, which can differ because of anonymised queries.
- **Negative results are not shown.** If AI exceeds standard for a day by more than rounding noise, non-AI shows *n/a*.

## Limitations

- **Reads the screen, not an API.** Changes to Google's markup can break it. If the tooltip can't be read automatically, values fall back to chart estimates (clearly labelled) until you hover days yourself. Use **Probe tooltip** to check.
- **Exact reading covers the current period.** Previous-period (Compare) values are still estimated from the chart.
- **Re-scan after changing dates or filters**, and keep the chart in view while it scans. The scan takes about half a second per day, so a long range takes a while.
- **Period totals are rounded.** The tiles abbreviate values (for example "13.1M"), so period totals and their subtraction are rounded. Daily non-AI values are not affected.
- **Impressions can overlap.** A query can trigger both an AI feature and a traditional result, so non-AI impressions may be understated even when the arithmetic is exact. AI Overviews and AI Mode are grouped together and can't be separated.
- **Filters are read from the URL.** A filter held elsewhere in the page can't be detected, so check the captured filters shown in the status line.
- **No persistence across full reloads.** Click the bookmarklet again; your capture is still saved in the browser, but exact standard values are re-read.
- **Generative AI is already inside the standard totals.** The report is a subset, not an addition.
