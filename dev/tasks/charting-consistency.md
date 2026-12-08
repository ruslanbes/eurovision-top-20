# Charting consistency (% of eligible episodes)

- **Task ID:** `charting-consistency`
- **Status:** backlog
- **Parent / blocked by:** —

## Problem

Ranking by appearances (`top20`) or `chart_points` favors videos that have had more time to chart. A 2025 video that charts every month cannot compete with Fairytale's years of appearances. There is currently no column that rewards a short, unbroken run.

A Reddit analysis of Jan-22 – Oct-26 charts ([r/eurovision, "The leaderboards"](https://www.reddit.com/r/eurovision/comments/1yebf8z/eurovision_monthly_top_20_youtube_charts_jan22/)) proposes the metric **Charting consistency**:

> Charting Consistency = No. of months charted / No. of months eligible to be charted.

In the post, a video is eligible from its release month. Its eligibility is capped at the start of the analysis window.

## Goal

The Videos (`/`) and Songs (`/songs/`) tables show a **% of eligible episodes** column for the selected `[begin, end]` window. The column can be sorted, including via `sort=` in the URL.

## Definition (proposed)

For a row (video or song) and window `[begin, end]`:

- **first appearance**: earliest episode in the **whole corpus** where the row charted (any rank 1–20). It is not limited to the window.
- **eligible episodes**: episodes in `periods` with `max(begin, first appearance) ≤ period ≤ end`. Only months that have an episode count, so the months with no episode (`2019-03`, `2019-04`, `2021-12`) are never eligible.
- **charted episodes**: eligible episodes in which the row charted.
  - Videos: equals the window `top20`.
  - Songs: number of **distinct** episodes in which any member video charted. This is not the summed `top20`, which counts two member videos in one episode twice.
- **consistency** = charted / eligible. It is always > 0 in the table, because rows with no hits in the window are already dropped.

```mermaid
flowchart LR
  hits["query/*-hits.json<br/>(full-corpus entries)"] --> first["first appearance<br/>= min(period)"]
  win["window [begin, end]"] --> elig
  first --> elig["eligible = episodes in<br/>[max(begin, first), end]"]
  hits --> charted["charted = distinct periods<br/>with a hit in window"]
  elig --> pct["consistency = charted / eligible"]
  charted --> pct
```

### Release month proxy

The corpus has no YouTube upload dates. **First chart appearance** stands in for the release month. Checked against the post's window (`begin=2022-01`, `end=2026-10`), the proxy reproduces every number quoted:

| Video | Post | Proxy |
|-------|------|-------|
| Fairytale (GF) | 55/58 | 55/58 (first 2019-08, capped at 2022-01) |
| Espresso Macchiato (GF) | 18/18 | 18/18 |
| Espresso Macchiato (OMV) | 95% | 19/20 |
| Europapa (SF2) | 28/30 | 28/30 |
| Rim Tim Tagi Dim (GF) | 28/30 | 28/30 |
| Bangaranga (OMV) | 7/7 | 7/7 |
| Bangaranga / Choke Me / Michelle / Ferto (GF) | 6/6 | 6/6 |

Known bias: a video that charts months after upload gets a smaller denominator and a higher %. This is acceptable for v1; see OQ1.

## Open questions

Do not implement if any row is `open`. Flip to `locked` when the user accepts.

| # | Topic | Status | Decision |
|---|--------|--------|----------|
| 1 | Eligibility start | open | Proposed: first chart appearance in full corpus (proxy above). Alternatives: hand-kept or vendored upload month per video in `data/metadata/` (accurate, but needs upkeep or the YouTube API). |
| 2 | Small-sample bias (1/1 = 100%) | open | Proposed: no hard minimum. Sorting by consistency breaks ties by `eligible_episodes` desc, then the default sort, so 18/18 ranks above 6/6 above 1/1. Option: a "min eligible episodes" filter (e.g. ≥ 12) as a follow-up. |
| 3 | Song grain | open | Proposed: first appearance = earliest member-video hit; charted = distinct episodes with any member hit (see Definition). |
| 4 | Naming | open | Proposed column header **Consistency** with `?` help popover ("% of eligible episodes"). Row fields (alphabetical): `charted_episodes`, `consistency`, `eligible_episodes`. Sort / URL id: `consistency`. |
| 5 | Display | open | Proposed: whole percent (`95%`), sort on the exact ratio. `charted / eligible` (e.g. `19 / 20`) shown in the cell's title tooltip. |
| 6 | Column position | open | Proposed: right after **Chart Points**. |
| 7 | Default sort | open | Proposed: unchanged (`chart_points` desc). Consistency is opt-in via header click or `sort=consistency&order=desc`. |
| 8 | Pipeline reference | open | Proposed: implement the same math in the pipeline window code (`window.py` / `query_index.py` area) with tests in `test_query_window.py`. Add a shared fixture or golden case that the site test (`queryWindow.test.ts`, which does not exist yet even though `data/README.md` says the window code is golden-tested) checks against. No new packaged files: `*-hits.json` already carries full-corpus entries. |

## Non-goals

- "Average #" (mean rank while charted). The post uses it but it belongs in a separate task.
- Streaks and current trajectory (the post's next instalment).
- Insights page tables or Episodes browser changes.
- YouTube upload dates (unless OQ1 picks that).
- Changing `chart_points` or its default sort.

## Implementation

Assumes the proposals above are locked.

1. **Pipeline reference**: add `charted_episodes`, `consistency`, `eligible_episodes` to the window computation for video and song grain. Add tests with the post's numbers on a small fixture, plus edge cases: first appearance before `begin`; months with no episode; songs with two member videos in one episode.
2. **Site**: extend `WindowVideoRow` / `WindowSongRow` in [`queryWindow.ts`](../../site/src/components/stats/queryWindow.ts). Compute first appearance once per hit from the full `entries`, and eligible counts from `periods` (index lookup, not a scan per row).
3. **Sort**: add `consistency` to the sort-id lists in [`sort.ts`](../../site/src/components/stats/sort.ts) and the URL parsing in `sortUrl.ts`. The tie-break follows OQ2.
4. **Table**: new column in [`StatsTable.tsx`](../../site/src/components/stats/StatsTable.tsx). Add a help entry in `stats/help/helpContent.ts`. Update the build-time default rows (`buildDefaultStatsRows.ts`) so the crawlable HTML includes the column.
5. **Tests**: `queryWindow.test.ts` (new), `sort.test.ts`, `sortUrl.test.ts`, `buildDefaultStatsRows.test.ts`, `helpContent.test.ts`.
6. **Docs**: new `docs/faq/consistency.md` (definition, proxy, bias), link from [`site/README.md`](../../site/README.md) (column, `sort` ids) and [`data/README.md`](../../data/README.md).

## Done when

- [ ] Videos and Songs tables show Consistency for any `[begin, end]` window. With `begin=2022-01&end=2026-10` they match the table above.
- [ ] Sorting by Consistency works from the header and from `?sort=consistency&order=desc`, and survives navigation between `/` and `/songs/`.
- [ ] The pipeline reference and site tests agree on shared cases; `make test` and `make build` are green.
- [ ] Durable docs updated (FAQ, `site/README.md`, `data/README.md`).
- [ ] `CHANGELOG.md` `[Unreleased]` updated.
- [ ] `BACKLOG.md` / `STATUS.md` reflect completion or handoff.

## Notes

- Source: Reddit post, pasted by the user on 2026-12-07 (Reddit blocks automated fetch). The post's window is Jan-22 – Oct-26 (58 months). Our corpus starts at 2016-09, so the full-range default gives older videos larger denominators than the post's figures.
- The post itself names the trade-off: total appearances reward "marathons", while consistency rewards "sprints". Keep both columns, and don't fold consistency into `chart_points`.
