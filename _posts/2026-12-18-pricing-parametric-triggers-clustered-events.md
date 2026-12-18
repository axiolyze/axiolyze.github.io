---
layout: post
title: "Pricing parametric triggers on clustered events: the limits of resampling a short history"
date: 2026-12-18
author: Xana Verte
description: "A synthetic study of three resampling schemes for the trigger probability of an annual disruption index when events come in runs, and of what happens when the level of activity shifts."
---

Consider an index that counts hours of disruption per year at a group of sites, and a parametric contract that pays a fixed amount when the annual total exceeds a trigger. One important input to its price is the probability that the trigger is exceeded. With a short history, fitting a parametric distribution to annual totals is hard to justify, and one alternative is to resample the observed daily history. This note examines how resampling behaves when events arrive in runs, and what happens when the level of activity changes during the observed period.

All results below come from synthetic data with a known trigger probability, so every estimate can be compared with the known value. Code and the full output of the reference run: [github.com/axiolyze/clustered-events-bootstrap](https://github.com/axiolyze/clustered-events-bootstrap).

## The data-generating process

Each day is quiet or active, and the state follows a two-state Markov chain with transition probabilities p01 (quiet to active) and p11 (active stays active). On an active day the first site is always disrupted and each of the other three is disrupted independently with probability s; every disrupted site contributes a number of hours drawn from a gamma distribution with shape 2 and mean h, with values above 24 set to 24 (a capped, not truncated, gamma). All sites share the same parameters. The index is the sum of hours across sites over a 360-day year. Every simulated path starts from the stationary distribution of the chain; a history made of two regimes carries the last state of the first segment into the second.

| Regime | p01 | p11 | Share of active days | Mean active run, days | s | h, hours | Annual mean | 94th percentile |
|---|---|---|---|---|---|---|---|---|
| Short runs | 0.100 | 0.70 | 0.250 | 3.3 | 0.35 | 3 | 553 | 726 |
| Long runs | 0.0233 (= 0.07/3) | 0.93 | 0.250 | 14.3 | 0.35 | 3 | 553 | 930 |
| High | 0.350 | 0.88 | 0.745 | 8.3 | 0.55 | 5 | 3,551 | 3,905 |

The first two regimes have the same share of active days and the same daily severity; they differ only in persistence, so comparing them isolates the effect of run length. The high regime has more active days, more affected sites per active day and higher per-site severity. Annual means and percentiles in the table are simulated from the model, not computed from the rounded shares. For each regime the annual distribution is simulated on 200,000 years, and triggers are set at its 90th, 94th and 99th percentiles, which makes the true exceedance probabilities 10%, 6% and 1%.

The analyst sees one history of 540 days, resamples it 4,000 times, and reports the share of resampled years above the true trigger. The experiment is repeated on 100 independent histories from the same model. Two sources of uncertainty are therefore present. The Monte Carlo error of a single estimate at 6% is about 0.4 percentage points; the variation across histories, reported below as the 10th and 90th percentiles of the 100 estimates, is far larger and is the subject of this note.

## Three resampling schemes

The first scheme draws days independently. It keeps the observed share of active days and the observed hours of an active day, and removes all temporal dependence.

The second scheme draws calendar months of 30 days with replacement. The order of days within a month is kept, so short runs survive, while a run that crosses a month boundary is split.

The third scheme draws fragments defined by the events. The history is first rotated so that it starts on its first active day, with the leading quiet days moved to the end. It is then cut at the start of each cluster of active days, where a cluster tolerates gaps of up to three quiet days; each fragment is the cluster together with the quiet stretch that follows it. A year is assembled by drawing fragments with replacement until 360 days are filled, the last one truncated. The rotated history is cut as a line, not as a circle, so the rotation itself does not merge an episode at the end of the history with one at the start. When fragments are joined during resampling, every fragment except the last ends in at least four quiet days, so those joins do not create artificial clusters. The last fragment is the exception: if the history ends inside a cluster, or if its trailing quiet days together with the moved leading quiet days number fewer than four, joining it to the next drawn fragment can create an artificial cluster. Any dependence between consecutive clusters in the original history is lost.

This is an event-defined block resampling scheme, motivated by the block bootstrap of Künsch (1989) and the stationary bootstrap of Politis and Romano (1994). Unlike those methods, block boundaries are set by the event clusters rather than by a fixed or random length, so their theoretical results do not carry over automatically. Resampling whole daily vectors preserves the observed cross-site dependence within each fragment without an explicit model of spatial dependence; combinations of events absent from the history cannot appear.

The month scheme can be checked against exact enumeration. With six observed months and a six-month horizon, all 46,656 combinations give an exceedance probability of 6.91%, and one million simulated draws give 6.93%, against a Monte Carlo standard error of 0.03 points. This verifies the implementation, not the quality of the scheme as an estimator.

## Results under stationarity

The table gives the median estimate across the 100 histories and, in brackets, the range between the 10th and 90th percentiles of the estimates.

| Trigger (true probability) | Scheme | Short runs | Long runs |
|---|---|---|---|
| 90th percentile (10%) | Independent days | 1.5% (0.0–34.5) | 0.0% (0.0–8.7) |
| | Months | 9.0% (0.2–40.8) | 6.2% (0.1–28.4) |
| | Fragments | 10.4% (0.6–44.7) | 13.2% (0.0–42.0) |
| 94th percentile (6%) | Independent days | 0.4% (0.0–20.2) | 0.0% (0.0–1.0) |
| | Months | 5.2% (0.1–30.3) | 2.6% (0.0–18.4) |
| | Fragments | 6.0% (0.2–33.7) | 7.9% (0.0–32.6) |
| 99th percentile (1%) | Independent days | 0.0% (0.0–1.7) | 0.0% (0.0–0.0) |
| | Months | 0.6% (0.0–10.3) | 0.2% (0.0–4.7) |
| | Fragments | 0.9% (0.0–11.9) | 0.7% (0.0–10.8) |

Independent days lose most of the tail at every level, because a year with many hours requires many active days close together. With short runs, month resampling stays close to the known values. With long runs and the same share of active days, the month estimates fall well below the known values (6.2% against 10%, 2.6% against 6%, 0.2% against 1%): persistence alone produces the difference.

The dispersion matters more than the medians. At every level and for every scheme, the 90th percentile of the estimates is several times the known probability, and the distribution of estimates is strongly skewed: the mean of the fragment estimates is 12.6% with short runs and 12.1% with long runs for the 6% trigger, about twice the known value, while the median is close to it. A history with somewhat more activity than average pushes the estimate up sharply, while a quiet history can only push it down to zero. An eighteen-month history contains a median of 30 fragments with short runs and only 8 with long runs; with so few fragments, the resampled distribution depends heavily on which of them are drawn.

The gap tolerance of three days is a parameter of the method. In this experiment, changing it to zero, one or seven days has a limited effect: the median estimate for the 6% trigger stays between 5.7% and 7.4% with short runs and between 7.3% and 7.9% with long runs, and the 90th percentile of the estimates between 31% and 35%. This may differ in data where quiet gaps of a few days are common inside episodes.

A complementary view is out-of-sample. For each history the trigger is set at the chosen percentile of the fragment-resampled years and then evaluated on the same set of 200,000 independent future years from the true model. For the 6% target, this out-of-sample exceedance probability has a median of 6.0% across histories with short runs, with an interquartile range of 1.3% to 18.1%; with long runs the median is 4.5% and the range 1.6% to 23.9%. For the 1% target the medians are 1.2% in both regimes, with upper quartiles of 4.9% and 11.7%.

## Results under a regime shift

Now let the history consist of twelve months of the short-run regime followed by six months of the high regime, and let the future follow the high regime. Two different thresholds need to be kept apart here: the true 94th percentile of the high regime, 3,905 hours, and the threshold the fragment scheme would choose from the mixed history.

For the true 6% trigger, independent days and months produced no resampled year above it in any of the 100 histories. Fragments produced at least one such year in 11 histories, and the largest estimate was 0.38%. A count of zero in 4,000 replications does not establish that the probability under the resampling distribution is zero, only that it is small (a one-sided 95% upper bound is about 0.075%). The picture is the same at the 90th and 99th percentiles. Seen from the contract design side, the threshold the fragment scheme would set for a 6% trigger lies far below the true one, and in the high regime it is exceeded in essentially every future year.

The fragments in these histories are long: the longest has a median length of 74 days, with an active span of 65 days, while the longest unbroken active run is 25 days. The long fragments are therefore several runs joined across short quiet gaps. In the high regime a quiet spell lasts about three days on average (the probability of leaving the quiet state is 0.35), so most gaps fall within the three-day tolerance. The scheme reproduces these blocks faithfully, but it draws them from a history where most fragments come from the low regime.

A related problem is known in Hawkes process calibration: when the background event rate changes and the model assumes it is constant, the change can be mistaken for stronger self-excitation, and the estimated branching ratio moves towards one (Filimonov and Sornette, 2015). The mechanism here is different, but the warning is the same: temporal clustering in a history does not imply that the process generating it is stationary.

One possible response is to resample only the recent window. With six months of high-regime history, the median fragment estimate for the 6% trigger is 5.7%, but the 90th percentile across histories is 79% (68% to 79% across the three schemes), and the mean is 21.6%. The explanation lies in the regime itself: the 94th percentile of the high regime is only 10% above its annual mean, and between the 10th and 90th percentiles of histories the activity level of a six-month window varies from 0.92 to 1.13 of the long-run mean. A window that happens to run about 10% above average produces resampled years that mostly exceed the trigger. With a median of five fragments per window, the estimates remain highly variable. Out-of-sample, the trigger set from the recent window for a 6% target is exceeded with a median probability of 6.6%, with an interquartile range of 1.0% to 29.6%.

On a real disruption index with nineteen months of history I found the same structure: twenty-six fragments, one of them ninety-nine days long, and a threshold calibrated on the full history that the most recent regime would exceed almost every year.

## Implications for pricing

When clustering materially affects annual totals, a resampling scheme should preserve the relevant temporal dependence. In these experiments, independent-day resampling severely understates the trigger probability. Month resampling performs reasonably well with short runs but substantially understates the probability when runs last about two weeks. Event-defined fragments give median estimates close to the known probability and keep the observed cross-site dependence within each block; their performance depends on the number and length of available fragments.

With eighteen months of clustered data, even a scheme with a good median produces estimates that range from near zero to several times the true value, depending on which history happened to be observed. This uncertainty should be reported separately from the point estimate of the trigger probability and considered explicitly when setting the risk margin.

A regime shift creates a separate and potentially more serious problem. Before resampling, the history should be checked for changes in the share of active days and in run lengths, with a change-point model or at least a comparison over time. If a change is found, the choice of window can matter more than the choice of resampling scheme, as it did in this experiment, and it belongs in the contract terms, together with a rule for revisiting the trigger.

## References

Filimonov, V., Sornette, D. (2015). Apparent criticality and calibration issues in the Hawkes self-excited point process model: application to high-frequency financial data. *Quantitative Finance*, 15(8), 1293–1314.

Künsch, H. R. (1989). The jackknife and the bootstrap for general stationary observations. *The Annals of Statistics*, 17(3), 1217–1241.

Politis, D. N., Romano, J. P. (1994). The stationary bootstrap. *Journal of the American Statistical Association*, 89(428), 1303–1313.
