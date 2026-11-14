> **Experimental. We are just trying this.** [Disclaimer](../../DISCLAIMER.md) · Kaspa Testnet-10 only. tKAS has no value. Counts only.

# Template, pre-run 37

The desk probe, every 20 s, on our own desk node. A cell is the median of that minute's samples. Where a minute has two samples, the median is the average of the two. Template storage mass is the mass the template's transactions carry. "Under 400k" is how many of those samples had template storage mass under 400,000. The lane log is a different clock: its pending count is the lane's own in-flight count at the minute line.

The lane was off in BASE (16:24–16:26Z) and RETURN (16:33–16:35Z), and on in HOLD (16:27–16:32Z) at ready cap 16, thirty chains available, rate 460. The fee cap stopped new submits at 16:32:41Z, inside that last HOLD minute.

| Minute (UTC) | Step | Samples | Mempool | Ready count | Ready mass, blocks of 500k | Template txs | Template storage mass | Samples under 400k | Fee estimate priority / normal / low | Our heavy in mempool | Lane pending | Lane submit-OK |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| 2026-11-14T16:24 | BASE | 3 | 0 | 1 | 0.02 | 1 | 430 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:25 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:26 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:27 | HOLD | 2 | 13 | 13 | 5.12 | 1 | 266,679 | 2 of 2 | 237.72 / 160.40 / 112.15 | 9 | 16 | 421 |
| 2026-11-14T16:28 | HOLD | 3 | 10 | 10 | 5.33 | 1 | 266,690 | 3 of 3 | 256.87 / 164.87 / 112.66 | 10 | 16 | 431 |
| 2026-11-14T16:29 | HOLD | 3 | 11 | 11 | 5.87 | 1 | 266,681 | 3 of 3 | 272.88 / 167.82 / 112.97 | 11 | 16 | 442 |
| 2026-11-14T16:30 | HOLD | 3 | 13 | 13 | 4.43 | 1 | 266,786 | 3 of 3 | 259.44 / 165.37 / 112.71 | 8 | 16 | 420 |
| 2026-11-14T16:31 | HOLD | 3 | 11 | 16 | 8.55 | 1 | 266,676 | 3 of 3 | 331.99 / 176.07 / 113.76 | 15 | 16 | 449 |
| 2026-11-14T16:32 | HOLD | 3 | 8 | 8 | 4.46 | 1 | 266,688 | 3 of 3 | 262.19 / 165.89 / 112.77 | 7 | 0 | 288 |
| 2026-11-14T16:33 | RETURN | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:34 | RETURN | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:35 | RETURN | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | — | — |

Across the 17 HOLD samples, template storage mass runs from 0 to 335,107. All 17 are under 400,000. The high sample is 335,107, nine transactions, at 16:30:23Z, with mempool size 16 and ready mass 4.43 blocks. The sample at 0 is 16:32:46Z, after the fee cap, mempool size 1, template storage mass 0.

Ready mass in those 17 samples runs from 0.01 to 8.60 blocks. The lane's own minute lines say 16 pending through 16:31. Both numbers are in the logs.

The 16:26 lane row stamps `ready_cap` 16, and the 16:32 row stamps `ready_cap` 0 and pending 0. Both stamps are the first tick of the next minute. 16:26 has 0 submits. 16:32 has 288 submits. The submit count is the minute. The fee-cap line is 16:32:41Z. The 16:35 lane minute was not flushed; the probe covers that minute, and the lane's end line at 16:36:00Z says pending 0.

The lane's end line at 16:36:00Z: 2,451 submit-OK, 0 rejects, 0 lost, fees 3,007.72 tKAS, parked 91.91 tKAS, 82 coins taken, pending 0. Node rate on the lane's own entries was 460 through the HOLD minutes. Storage mass did not drift. The second lane submitted 0.

One BASE sample, at 16:24:14Z, read mempool size 0 and 50 transactions in the entry read, template storage mass 430, classed other, not our heavy. One RETURN sample, at 16:34:28Z, read mempool size 0 and template storage mass 32,997, one transaction, not our heavy. The fee estimate in both minutes is still 100 / 100 / 100. We report the size field and the entry read as they are.
