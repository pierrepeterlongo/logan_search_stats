# Logan Search usage statistics

Usage statistics of [Logan Search](https://logan-search.org) and
[https://brc-analytics.org/logan-search](https://brc-analytics.org/logan-search), updated once a day.

## Queries made on the backend

The figure shows the logan-search.org counter up to 2026-10-30 (11,573 queries), then adds the backend queries
submitted after that date, with one point per day. Since the two sources do not count the same queries, the second
part is not a strict continuation of the first.

![Backend queue statistics](brc_queue_plot.png)

## Length of the queried sequences

The top panel shows the cumulative length of the queried sequences, from zero at day 1: the first query whose length
is known, as this information is only available since December 2026. The bottom panel shows the distribution of the
lengths of all these queries.

![Query length statistics](brc_query_bases_plot.png)

## Yesterday

<!-- daily-queries:start -->
**Queries on 2026-12-26 (UTC): 110** on the backend (BRC Analytics history).

**Cumulative length of the sequences queried that day: 53.9 kb** (53,933 bases); 2.34 Mb (2,343,329 bases) in total since day 1 (2026-12-05 14:36 UTC).
<!-- daily-queries:end -->

## Queue wait over the last 3 days

Wait before a query starts, per UTC day. Queries answered from Galaxy's job cache are excluded, as they never queue.

<!-- queue-wait:start -->
| Day (UTC) | Queries | Errors | Cache hits | Median wait | 90th percentile wait | Max wait |
|---|---:|---:|---:|---:|---:|---:|
| 2026-12-24 | 792 | 0 | 16 | 12 s | 24 s | 11.8 min |
| 2026-12-25 | 84 | 0 | 0 | 18 s | 1.3 min | 2.8 min |
| 2026-12-26 | 110 | 0 | 1 | 24 s | 2.4 min | 4.6 min |
<!-- queue-wait:end -->

## Data origin

The figures come from https://brc-analytics.org/api/v1/galaxy/kmindex/queue/history (BRC Analytics, from Galaxy),
which lists the queries made on the backend, including queries made by other means, notably through
https://logan.dev.brc-analytics.org/.

Until 2026-10-30, the cumulative count comes from the logan-search.org counter
(https://logan-search.org/api/admin/stats), which is no longer used. That counter also included failed queries and
queries answered from the local cache, so it counts more queries than the backend history.
