# Drill history

Written by the drills workflow; the badge in the README reads badge.json.

## Trend

| Scenario | Tier | Runs | Passed | Last result | Last run (UTC) | Measures |
|---|---|---|---|---|---|---|
| s1-site-loss | pilot-light | 14 | 13 | PASS | 2026-12-06 13:50 | rpo: median 11s, max 24s, target 1m0s, met 13/13<br>rto: median 2m19s, max 2m26s, target 15m0s, met 13/13 |
| s1-site-loss | warm-standby | 16 | 16 | PASS | 2026-12-06 13:59 | rpo: median 460ms, max 890ms, target 5s, met 16/16<br>rto: median 49s, max 53s, target 2m0s, met 16/16 |
| s2-drop-table | — | 15 | 15 | PASS | 2026-12-06 13:37 | rpo: median 600ms, max 890ms, target 5s, met 15/15<br>rto: median 1m12s, max 1m22s, target 15m0s, met 15/15 |
| s3-bad-migration | — | 17 | 17 | PASS | 2026-12-06 13:38 | rpo: median 32s, max 33s, target 1m0s, met 17/17<br>rto: median 1m20s, max 1m26s, target 15m0s, met 17/17 |
| s4-ransomware | — | 17 | 16 | PASS | 2026-12-06 13:41 | rpo: median 17s, max 27s, target 1m0s, met 16/16<br>rto: median 1m30s, max 1m37s, target 30m0s, met 16/16 |
| s5-secret-loss | — | 15 | 15 | PASS | 2026-12-06 13:43 | rpo: median 14s, max 23s, target 1m0s, met 15/15<br>rto: median 2m22s, max 2m29s, target 20m0s, met 15/15 |
| s6-restore-test | — | 62 | 62 | PASS | 2026-12-06 13:36 | recovery_time: median 46s, max 1m4s, target 15m0s, met 62/62 |
| s7-failback | pilot-light | 30 | 28 | PASS | 2026-12-06 13:53 | downtime: median 2.5s, max 5s, target 15m0s, met 28/28<br>rpo: median 0s, max 0s, target 1m0s, met 28/28 |
| s7-failback | warm-standby | 16 | 16 | PASS | 2026-12-06 14:01 | downtime: median 3.5s, max 6s, target 2m0s, met 16/16<br>rpo: median 0s, max 0s, target 5s, met 16/16 |

## DR tiers (site loss, S1)

| Tier | Target RPO | Actual RPO, median | Target RTO | Actual RTO, median | Runs passed | Always-on DR nodes | Est. monthly cost |
|---|---|---|---|---|---|---|---|
| pilot-light | 1m0s | 11s (max 24s) | 15m0s | 2m19s (max 2m26s) | 13/14 | 0 | $0 |
| warm-standby | 5s | 460ms (max 890ms) | 2m0s | 49s (max 53s) | 16/16 | 3 | $72 |
