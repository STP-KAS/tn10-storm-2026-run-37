> **Experimental. We are just trying this.** [Disclaimer](../DISCLAIMER.md) · This page does not start a machine. Pre-run 37. Not Wednesday. Not Tuesday. Not pre-run 1 to 36.

# Targets

Pre-run 36 scored ready cap 8 on a quiet desk mempool. The lane's own log sat at 8 pending and 233–240 submit-OK a minute. The probe mostly saw one heavy transaction. The next single knob is the ready cap, now 16. Ready cap 32, then the 2,000 cap guard, are later runs, one knob each.

**Question.** On our desk node, with thirty of our heavy chains available and the rate held, what does a ready cap of 16 do to the template and the fee estimate, against a no-lane baseline in the same run?

**Target.** The lane runs only in the middle step and is at zero at the end. A table, written after the tail from this run's own files, shows template storage mass, template transaction count, ready mass, and the fee estimate, for the baseline minutes, the ready-cap-16 minutes, and the return minutes. **Met means the table exists and the lane is at zero, not that a particular theory won.**

## Why the twelve families are not in this run

At 2026-11-14T15:49:57Z the funding key's usable balance (coins over 3 tKAS, above that line) was 17,905 tKAS. Pre-run 36 did not spend that key. A family window aborts under 18,000 tKAS. This run does not start the families, the mint line, or the guest. That is our funding, not a reading of those lines. The two keys this series leaves unused stay unused.

## Setup, before the lane process starts

The lane takes a coin only when that coin is at or above 10 tKAS. At 2026-11-14T16:13:10Z the payment pile had 87 such coins, together 1,698 tKAS, and 5,639 coins from 2 tKAS up to 10 tKAS, together 47,055 tKAS. Pre-run 36 moved 1,798 tKAS in six minutes from a pile that had started at 3,637 tKAS in coins at or above 10. This pile would run out during a six-minute hold.

After this plan is public, and before the lane process starts, we join coins from that 2-to-10 range into coins of 40 tKAS. The outputs stay on the same pile. We stop at 120 such coins, or sooner if a submit is rejected. We do not spend a coin that is already at or above 10 tKAS. We do not move value onto the funding key. The join is setup. It is not the knob. The lane process starts only after the new coins are visible and the mempool is quiet. If the join cannot make at least 40 coins of 40 tKAS, this run is not armed.

## The one change, written before the arm

**Ready cap 16.** Our heavy lane (the same shape as pre-run 36: one input, two outputs, storage mass about 266,666, submitted only to the desk's private node). Thirty chains are available. At most 16 of them hold a transaction in the mempool. The rate is 460 sompi per gram, held. No second lane. No climb toward 1,405 or 2,000. The fee cap stays 3,000 tKAS. The moved cap stays 4,000 tKAS. The pile floor stays 200 tKAS. Those three guards are the same as pre-run 36. None of them is the knob.

**While it runs it slows other users' low-fee transactions on our node. We say so here, in public.**

| Order | Step | Lane | Length |
|---:|---|---|---:|
| 1 | BASE | off (N=0, ready cap 0) | 3 whole minutes |
| 2 | HOLD | N=30, ready cap 16, rate 460 | 6 whole minutes |
| 3 | RETURN | off | 3 whole minutes |

The desk node is not restarted. One counter: the desk. The Mini is not reachable. No payment flood. No heavy submit to a public node.

Disk line: abort if the desk is under 150 GB free.
