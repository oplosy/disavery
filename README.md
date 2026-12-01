# Drill history

Written by the drills workflow; the badge in the README reads badge.json.

## Trend

| Scenario | Tier | Runs | Passed | Last result | Last run (UTC) | Measures |
|---|---|---|---|---|---|---|
| s1-site-loss | pilot-light | 13 | 12 | PASS | 2026-11-29 13:41 | rpo: median 11s, max 21s, target 1m0s, met 12/12<br>rto: median 2m19s, max 2m26s, target 15m0s, met 12/12 |
| s1-site-loss | warm-standby | 14 | 14 | PASS | 2026-11-29 13:49 | rpo: median 460ms, max 890ms, target 5s, met 14/14<br>rto: median 48s, max 52s, target 2m0s, met 14/14 |
| s2-drop-table | — | 13 | 13 | PASS | 2026-11-29 13:30 | rpo: median 520ms, max 850ms, target 5s, met 13/13<br>rto: median 1m12s, max 1m22s, target 15m0s, met 13/13 |
| s3-bad-migration | — | 15 | 15 | PASS | 2026-11-29 13:31 | rpo: median 32s, max 33s, target 1m0s, met 15/15<br>rto: median 1m19s, max 1m25s, target 15m0s, met 15/15 |
| s4-ransomware | — | 15 | 14 | PASS | 2026-11-30 11:45 | rpo: median 17s, max 27s, target 1m0s, met 14/14<br>rto: median 1m23s, max 1m37s, target 30m0s, met 14/14 |
| s5-secret-loss | — | 14 | 14 | PASS | 2026-12-01 19:30 | rpo: median 16s, max 23s, target 1m0s, met 14/14<br>rto: median 2m22s, max 2m29s, target 20m0s, met 14/14 |
| s6-restore-test | — | 57 | 57 | PASS | 2026-12-01 19:29 | recovery_time: median 46s, max 1m4s, target 15m0s, met 57/57 |
| s7-failback | pilot-light | 28 | 26 | PASS | 2026-12-01 19:34 | downtime: median 2.5s, max 5s, target 15m0s, met 26/26<br>rpo: median 0s, max 0s, target 1m0s, met 26/26 |
| s7-failback | warm-standby | 14 | 14 | PASS | 2026-11-29 13:50 | downtime: median 3.5s, max 6s, target 2m0s, met 14/14<br>rpo: median 0s, max 0s, target 5s, met 14/14 |

## DR tiers (site loss, S1)

| Tier | Target RPO | Actual RPO, median | Target RTO | Actual RTO, median | Runs passed | Always-on DR nodes | Est. monthly cost |
|---|---|---|---|---|---|---|---|
| pilot-light | 1m0s | 11s (max 21s) | 15m0s | 2m19s (max 2m26s) | 12/13 | 0 | $0 |
| warm-standby | 5s | 460ms (max 890ms) | 2m0s | 48s (max 52s) | 14/14 | 3 | $72 |
