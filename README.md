# Drill history

Written by the drills workflow; the badge in the README reads badge.json.

## Trend

| Scenario | Tier | Runs | Passed | Last result | Last run (UTC) | Measures |
|---|---|---|---|---|---|---|
| s1-site-loss | pilot-light | 20 | 19 | PASS | 2026-12-26 08:48 | rpo: median 12s, max 24s, target 1m0s, met 19/19<br>rto: median 2m19s, max 2m26s, target 15m0s, met 19/19 |
| s1-site-loss | warm-standby | 21 | 21 | PASS | 2026-12-21 09:06 | rpo: median 460ms, max 890ms, target 5s, met 21/21<br>rto: median 48s, max 53s, target 2m0s, met 21/21 |
| s2-drop-table | — | 20 | 20 | PASS | 2026-12-22 09:06 | rpo: median 520ms, max 890ms, target 5s, met 20/20<br>rto: median 1m14s, max 1m22s, target 15m0s, met 20/20 |
| s3-bad-migration | — | 22 | 22 | PASS | 2026-12-23 08:55 | rpo: median 32s, max 33s, target 1m0s, met 22/22<br>rto: median 1m21s, max 1m28s, target 15m0s, met 22/22 |
| s4-ransomware | — | 22 | 21 | PASS | 2026-12-24 09:01 | rpo: median 20s, max 27s, target 1m0s, met 21/21<br>rto: median 1m30s, max 1m40s, target 30m0s, met 21/21 |
| s5-secret-loss | — | 21 | 21 | PASS | 2026-12-25 09:09 | rpo: median 14s, max 23s, target 1m0s, met 21/21<br>rto: median 2m22s, max 2m40s, target 20m0s, met 21/21 |
| s6-restore-test | — | 84 | 84 | PASS | 2026-12-26 08:47 | recovery_time: median 47s, max 1m4s, target 15m0s, met 84/84 |
| s7-failback | pilot-light | 42 | 40 | PASS | 2026-12-26 08:51 | downtime: median 2.5s, max 5.5s, target 15m0s, met 40/40<br>rpo: median 0s, max 0s, target 1m0s, met 40/40 |
| s7-failback | warm-standby | 21 | 21 | PASS | 2026-12-21 09:08 | downtime: median 3s, max 6s, target 2m0s, met 21/21<br>rpo: median 0s, max 0s, target 5s, met 21/21 |

## DR tiers (site loss, S1)

| Tier | Target RPO | Actual RPO, median | Target RTO | Actual RTO, median | Runs passed | Always-on DR nodes | Est. monthly cost |
|---|---|---|---|---|---|---|---|
| pilot-light | 1m0s | 12s (max 24s) | 15m0s | 2m19s (max 2m26s) | 19/20 | 0 | $0 |
| warm-standby | 5s | 460ms (max 890ms) | 2m0s | 48s (max 53s) | 21/21 | 3 | $72 |
