> **Experimental. We are just trying this.** [Disclaimer](../DISCLAIMER.md) · Kaspa Testnet-10 only. Written before any submit. Not edited after.

# Predictions

Pre-run 36, on our desk, with a quiet mempool, held ready cap 8 in the lane's own log: pending 8, and 233–240 submit-OK a minute. The probe's 17 samples in those minutes mostly showed one heavy transaction. Template storage mass ran from 0 to 407,003, and 16 of the 17 were under 400,000. The minute medians were about 266,700–269,700. Three of those samples were an empty mempool. Pending was 0 on the first return minute. We do not edit this page after the first submit.

The pile join in the plan is setup. It finishes before the lane process starts. It is not a second knob.

| What | Guess |
|---|---|
| BASE, lane off | Mempool stays small, under 50. The template stays under 20 transactions. The fee estimate stays near 100 / 100 / 100. The same guess held in pre-run 36. It is still the row that fails if other traffic shows up |
| HOLD, ready cap 16 | The lane's own log shows pending near 16, because at cap 8 the pending count sat on the cap. Submit-OK a minute stays near 233–240 if inclusion is what limited pre-run 36, and it rises above that if the cap of 8 was the limit. Template storage mass stays near one heavy transaction, about 267,000, in most samples. The template sentence is the one most likely to be wrong: if 16 in flight sit, ready mass and template mass should rise. The priority fee estimate rises above 100 in most of the six minutes, as it did in five of six last time |
| RETURN, lane off | Pending is 0 on the first of the three minutes, as it was in pre-run 36. The fee estimate is back near 100 / 100 / 100. The template is back to the baseline size |
| Cost | We will not guess a total we have not summed. One transaction at 460 on 266,666 mass is about 1.227 tKAS. The fee cap is 3,000 tKAS |

A wrong row is the lesson. The count files say what happened.
