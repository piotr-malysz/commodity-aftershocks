# commodity-aftershocks

Do extreme daily moves in commodity futures leave aftershocks the way earthquakes do, and does a model that treats
large moves as jumps, with a separate short-lived channel into volatility or a self-exciting jump probability,
forecast better than GARCH?

**Answer: aftershocks exist but are about a third weaker than GARCH implies, because the largest moves behave partly
like jumps whose effect on volatility fades within days.** A jump GARCH with a separate jump channel reproduces this
and forecasts a little better out of sample. A seismology-style ETAS term adds nothing to a well-estimated volatility
model, and a self-exciting jump probability fits better in sample but does not forecast better than a constant one.

## Key results

33 roll-adjusted commodity futures, 1970 to July 2026; walk-forward forecasts 1995-2026 (223,465 market-days); every
result also holds for the 21 markets without daily price limits.

| Measure | Result |
|---|---|
| Excess rate of 2-sigma days in the 20 days after a 4-sigma drop: data / GJR-t / split jump GARCH | 0.086 / 0.132 / **0.090** |
| Aftershock decay | close to a power law, exponent about 0.2-0.3 (earthquakes: about 1) |
| Half-life of the jump channel / diffusion channel (median market) | 2.5 / 55 days |
| Split channel against a single channel, LR test at 5 % | rejects the single channel in 32 of 33 markets |
| Out-of-sample QLIKE, split model against GJR-t | better, DM t = 4.2; log score DM t = 3.2 |
| ETAS term added to an expanding-window GJR-t, log-loss gain | -0.01 % (DM t = -0.39) |
| Self-exciting against constant jump probability: in sample / out of sample | rejected constant in 29 of 33 markets / no better (log score DM t = 0.01) |

The gain of the split model is concentrated where it differs: in the 20 days after a large move its log score improves
about ten times more per day than on other days. About half of all 3-sigma days are triggered by earlier ones (ETAS
branching ratio 0.50), but an expanding-window GARCH already knows that.

![Aftershocks: data against simulated models](results/jump/aftershocks.png)

*Excess rate of 2-sigma days after a 4-sigma move: the data against GJR-t and the two jump models.*

![Variance response to a large move](results/jump/impulse_response.png)

*Variance response to a 5-sigma drop in the median market, and which moves the model reads as jumps.*

## How it was done

- **Part 1, aftershocks:** Omori-style profiles after declustered 4-sigma days against 200 simulated GJR and FIGARCH
  panels, a pooled ETAS model, and ETAS excitation added to volatility forecasts of extreme days.
- **Part 2, jump GARCH:** a model in which jumps feed volatility through their own short-lived channel, against GJR,
  GJR-t and a one-channel jump model; impulse responses and simulated aftershocks.
- **Part 3, self-exciting jumps:** a time-varying jump probability in the spirit of ARJI (Chan and Maheu 2002), with
  a bootstrap null for the likelihood ratio and simulated clustering.

## More

- [DETAILS.md](DETAILS.md): data, all commands and options, and each part's method, results, figures and
  limitations, with references
- `results/aftershocks/`, `results/jump/`, `results/arji/`: one `summary.md` per part

## Data and licence

Daily excess-return indices of first generic futures from Artur Sepp's
[TrendFollowingSystems](https://github.com/ArturSepp/TrendFollowingSystems), downloaded at run time from a pinned
commit, checked against a SHA-256 hash and not redistributed. The missing roll days of WTI, RBOB and ULSD are filled
from the EIA's futures settlements. Code: MIT.
