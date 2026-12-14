# Drill history

Written by the drills workflow; the badge in the README reads badge.json.

## Trend

| Scenario | Tier | Runs | Passed | Last result | Last run (UTC) | Measures |
|---|---|---|---|---|---|---|
| s1-site-loss | pilot-light | 17 | 16 | PASS | 2026-12-14 17:36 | rpo: median 11s, max 24s, target 1m0s, met 16/16<br>rto: median 2m19s, max 2m26s, target 15m0s, met 16/16 |
| s1-site-loss | warm-standby | 18 | 18 | PASS | 2026-12-13 19:35 | rpo: median 520ms, max 890ms, target 5s, met 18/18<br>rto: median 49s, max 53s, target 2m0s, met 18/18 |
| s2-drop-table | — | 17 | 17 | PASS | 2026-12-13 19:13 | rpo: median 600ms, max 890ms, target 5s, met 17/17<br>rto: median 1m12s, max 1m22s, target 15m0s, met 17/17 |
| s3-bad-migration | — | 19 | 19 | PASS | 2026-12-13 19:14 | rpo: median 32s, max 33s, target 1m0s, met 19/19<br>rto: median 1m20s, max 1m28s, target 15m0s, met 19/19 |
| s4-ransomware | — | 19 | 18 | PASS | 2026-12-13 19:17 | rpo: median 19s, max 27s, target 1m0s, met 18/18<br>rto: median 1m30s, max 1m37s, target 30m0s, met 18/18 |
| s5-secret-loss | — | 18 | 18 | PASS | 2026-12-13 19:19 | rpo: median 16s, max 23s, target 1m0s, met 18/18<br>rto: median 2m22s, max 2m29s, target 20m0s, met 18/18 |
| s6-restore-test | — | 71 | 71 | PASS | 2026-12-14 17:35 | recovery_time: median 46s, max 1m4s, target 15m0s, met 71/71 |
| s7-failback | pilot-light | 36 | 34 | PASS | 2026-12-14 17:40 | downtime: median 2.5s, max 5.5s, target 15m0s, met 34/34<br>rpo: median 0s, max 0s, target 1m0s, met 34/34 |
| s7-failback | warm-standby | 18 | 18 | PASS | 2026-12-13 19:37 | downtime: median 3.5s, max 6s, target 2m0s, met 18/18<br>rpo: median 0s, max 0s, target 5s, met 18/18 |

## DR tiers (site loss, S1)

| Tier | Target RPO | Actual RPO, median | Target RTO | Actual RTO, median | Runs passed | Always-on DR nodes | Est. monthly cost |
|---|---|---|---|---|---|---|---|
| pilot-light | 1m0s | 11s (max 24s) | 15m0s | 2m19s (max 2m26s) | 16/17 | 0 | $0 |
| warm-standby | 5s | 520ms (max 890ms) | 2m0s | 49s (max 53s) | 18/18 | 3 | $72 |
