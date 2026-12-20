# Drill history

Written by the drills workflow; the badge in the README reads badge.json.

## Trend

| Scenario | Tier | Runs | Passed | Last result | Last run (UTC) | Measures |
|---|---|---|---|---|---|---|
| s1-site-loss | pilot-light | 19 | 18 | PASS | 2026-12-20 10:28 | rpo: median 12s, max 24s, target 1m0s, met 18/18<br>rto: median 2m19s, max 2m26s, target 15m0s, met 18/18 |
| s1-site-loss | warm-standby | 20 | 20 | PASS | 2026-12-20 10:37 | rpo: median 480ms, max 890ms, target 5s, met 20/20<br>rto: median 48s, max 53s, target 2m0s, met 20/20 |
| s2-drop-table | — | 19 | 19 | PASS | 2026-12-20 10:15 | rpo: median 520ms, max 890ms, target 5s, met 19/19<br>rto: median 1m14s, max 1m22s, target 15m0s, met 19/19 |
| s3-bad-migration | — | 21 | 21 | PASS | 2026-12-20 10:17 | rpo: median 32s, max 33s, target 1m0s, met 21/21<br>rto: median 1m21s, max 1m28s, target 15m0s, met 21/21 |
| s4-ransomware | — | 21 | 20 | PASS | 2026-12-20 10:19 | rpo: median 20s, max 27s, target 1m0s, met 20/20<br>rto: median 1m30s, max 1m37s, target 30m0s, met 20/20 |
| s5-secret-loss | — | 20 | 20 | PASS | 2026-12-20 10:22 | rpo: median 15s, max 23s, target 1m0s, met 20/20<br>rto: median 2m24s, max 2m40s, target 20m0s, met 20/20 |
| s6-restore-test | — | 78 | 78 | PASS | 2026-12-20 10:14 | recovery_time: median 47s, max 1m4s, target 15m0s, met 78/78 |
| s7-failback | pilot-light | 40 | 38 | PASS | 2026-12-20 10:31 | downtime: median 2.5s, max 5.5s, target 15m0s, met 38/38<br>rpo: median 0s, max 0s, target 1m0s, met 38/38 |
| s7-failback | warm-standby | 20 | 20 | PASS | 2026-12-20 10:38 | downtime: median 3.5s, max 6s, target 2m0s, met 20/20<br>rpo: median 0s, max 0s, target 5s, met 20/20 |

## DR tiers (site loss, S1)

| Tier | Target RPO | Actual RPO, median | Target RTO | Actual RTO, median | Runs passed | Always-on DR nodes | Est. monthly cost |
|---|---|---|---|---|---|---|---|
| pilot-light | 1m0s | 12s (max 24s) | 15m0s | 2m19s (max 2m26s) | 18/19 | 0 | $0 |
| warm-standby | 5s | 480ms (max 890ms) | 2m0s | 48s (max 53s) | 20/20 | 3 | $72 |
