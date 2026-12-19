# Drill history

Written by the drills workflow; the badge in the README reads badge.json.

## Trend

| Scenario | Tier | Runs | Passed | Last result | Last run (UTC) | Measures |
|---|---|---|---|---|---|---|
| s1-site-loss | pilot-light | 17 | 16 | PASS | 2026-12-14 17:36 | rpo: median 11s, max 24s, target 1m0s, met 16/16<br>rto: median 2m19s, max 2m26s, target 15m0s, met 16/16 |
| s1-site-loss | warm-standby | 19 | 19 | PASS | 2026-12-15 21:51 | rpo: median 460ms, max 890ms, target 5s, met 19/19<br>rto: median 48s, max 53s, target 2m0s, met 19/19 |
| s2-drop-table | — | 18 | 18 | PASS | 2026-12-16 13:37 | rpo: median 600ms, max 890ms, target 5s, met 18/18<br>rto: median 1m14s, max 1m22s, target 15m0s, met 18/18 |
| s3-bad-migration | — | 20 | 20 | PASS | 2026-12-17 08:36 | rpo: median 32s, max 33s, target 1m0s, met 20/20<br>rto: median 1m21s, max 1m28s, target 15m0s, met 20/20 |
| s4-ransomware | — | 20 | 19 | PASS | 2026-12-18 08:26 | rpo: median 19s, max 27s, target 1m0s, met 19/19<br>rto: median 1m30s, max 1m37s, target 30m0s, met 19/19 |
| s5-secret-loss | — | 19 | 19 | PASS | 2026-12-19 08:06 | rpo: median 15s, max 23s, target 1m0s, met 19/19<br>rto: median 2m22s, max 2m40s, target 20m0s, met 19/19 |
| s6-restore-test | — | 76 | 76 | PASS | 2026-12-19 08:04 | recovery_time: median 47s, max 1m4s, target 15m0s, met 76/76 |
| s7-failback | pilot-light | 37 | 35 | PASS | 2026-12-19 08:09 | downtime: median 2.5s, max 5.5s, target 15m0s, met 35/35<br>rpo: median 0s, max 0s, target 1m0s, met 35/35 |
| s7-failback | warm-standby | 19 | 19 | PASS | 2026-12-15 21:53 | downtime: median 3.5s, max 6s, target 2m0s, met 19/19<br>rpo: median 0s, max 0s, target 5s, met 19/19 |

## DR tiers (site loss, S1)

| Tier | Target RPO | Actual RPO, median | Target RTO | Actual RTO, median | Runs passed | Always-on DR nodes | Est. monthly cost |
|---|---|---|---|---|---|---|---|
| pilot-light | 1m0s | 11s (max 24s) | 15m0s | 2m19s (max 2m26s) | 16/17 | 0 | $0 |
| warm-standby | 5s | 460ms (max 890ms) | 2m0s | 48s (max 53s) | 19/19 | 3 | $72 |
