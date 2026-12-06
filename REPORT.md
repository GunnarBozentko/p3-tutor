# Report

This file is written by `p3 report --write` (p3 0.2.0, 2026-12-06 20:54 UTC). Do not edit it by hand: it is written again whenever new runs are scored.

## Results on agent-architecture

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 1.00 | 0 | 0.63 (0.59-0.66) | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.56 (0.50-0.67) |
| `c1-skills` | 1 | 1.00 | 0 | 0.59 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.50 |
| `c2-review` | 1 | 1.00 | 0 | 0.78 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.33 |
| `c3-split` | 1 | 1.00 | 0 | 0.89 | 0 | 0.88 | 0 | 1 | 1.00 | 0.00 | 1.00 | 0 | 0.33 |
| `final` | 3 | 1.00 | 0 | 0.91 (0.86-0.93) | 0 | 0.94 (0.83-1.00) | 0 | 0.7 (0-2) | 1.00 | 0.00 | 1.00 | 0 | 0.44 (0.33-0.50) |
| `final-minus-hint-checker` | 1 | 1.00 | 0 | 0.86 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.33 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 646.2k (636.1k-656.6k) | 25.2k (21.2k-28.6k) | 3.4 (2.7-4.4) | 0.7 (0-1) | 0.54 (0.50-0.57) |
| `c1-skills` | 1 | 751.3k | 29.1k | 2.8 | 2 | 0.59 |
| `c2-review` | 1 | 2.08M | 85.0k | 8.2 | 5 | 1.69 |
| `c3-split` | 1 | 3.64M | 120.6k | 12.4 | 6 | 2.45 |
| `final` | 3 | 3.83M (3.62M-3.96M) | 130.2k (122.7k-137.8k) | 12.1 (11.4-12.9) | 6.7 (6-8) | 2.57 (2.43-2.73) |
| `final-minus-hint-checker` | 1 | 2.92M | 111.6k | 11.3 | 6 | 2.27 |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 167.6k (148.7k-199.9k) | 5.4k (4.6k-6.2k) | 0.8 (0.7-1.0) | 0 | 0.19 (0.17-0.20) |
| `c1-skills` | 1 | 144.1k | 5.9k | 0.7 | 0 | 0.18 |
| `c2-review` | 1 | 771.2k | 68.8k | 8.0 | 3 | 1.10 |
| `c3-split` | 1 | 844.6k | 47.7k | 6.2 | 2 | 0.86 |
| `final` | 3 | 888.9k (757.6k-1.04M) | 58.2k (55.8k-61.8k) | 6.7 (6.5-7.0) | 2 | 1.00 (0.99-1.01) |
| `final-minus-hint-checker` | 1 | 887.0k | 63.6k | 7.6 | 3 | 1.02 |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 288.4k (263.7k-302.3k) | 7.1k (7.0k-7.3k) | 1.0 (1.0-1.1) | 0 | 0.33 (0.32-0.34) |
| `c1-skills` | 1 | 240.6k | 7.2k | 0.9 | 0 | 0.29 |
| `c2-review` | 1 | 932.4k | 31.9k | 3.6 | 3 | 0.78 |
| `c3-split` | 1 | 965.6k | 35.8k | 4.0 | 4 | 0.84 |
| `final` | 3 | 1.49M (1.47M-1.51M) | 46.1k (43.7k-47.8k) | 5.2 (4.8-5.4) | 6 | 1.13 (1.11-1.15) |
| `final-minus-hint-checker` | 1 | 1.69M | 44.8k | 5.0 | 6 | 1.16 |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 575.0k (536.4k-602.0k) | 9.4k (9.1k-9.7k) | 1.8 (1.5-2.3) | 0 | 0.63 (0.60-0.66) |
| `c1-skills` | 1 | 631.4k | 9.0k | 1.4 | 0 | 0.49 |
| `c2-review` | 1 | 701.8k | 10.0k | 1.7 | 0 | 0.52 |
| `c3-split` | 1 | 711.1k | 10.6k | 1.6 | 0 | 0.54 |
| `final` | 3 | 904.8k (825.1k-970.7k) | 16.2k (15.5k-17.2k) | 2.3 (2.1-2.5) | 2.3 (2-3) | 0.70 (0.66-0.72) |
| `final-minus-hint-checker` | 1 | 673.3k | 9.7k | 1.5 | 0 | 0.54 |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 3 | 1.68M (1.66M-1.70M) | 47.1k (42.2k-51.1k) | 7.1 (5.9-7.9) | 0.7 (0-1) | 1.68 (1.62-1.76) |
| `c1-skills` | 1 | 1.77M | 51.2k | 5.8 | 2 | 1.55 |
| `c2-review` | 1 | 4.48M | 195.6k | 21.5 | 11 | 4.09 |
| `c3-split` | 1 | 6.16M | 214.6k | 24.2 | 12 | 4.69 |
| `final` | 3 | 7.11M (7.06M-7.14M) | 250.8k (242.5k-259.3k) | 26.2 (25.5-26.9) | 17 (16-18) | 5.40 (5.30-5.54) |
| `final-minus-hint-checker` | 1 | 6.17M | 229.7k | 25.4 | 15 | 4.99 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Your ratings

Your ratings from 1 to 5 in the major reviews (reviews/<step>.md), which review full runs on the shared topic; a dash means no rating there yet, one that p3 check does not accept, or a job that step does not review (Tutor in c2-review; Quiz, Feedback and Tutor in c3-split).

| job | criterion | c1-skills | c2-review | c3-split | final |
|---|---|---:|---:|---:|---:|
| Lesson | Technical correctness and facts | 4 | 5 | 4 | 5 |
| Lesson | Pedagogy | 4 | 4 | 4 | 5 |
| Lesson | Alignment with the learning goal | 5 | 5 | 5 | 5 |
| Lesson | Overall quality | 4 | 5 | 5 | 5 |
| Quiz | Difficulty | 2 | 4 | - | 4 |
| Quiz | Coverage of the lesson's core | 4 | 4 | - | 5 |
| Quiz | Wording and possible misreadings | 3 | 3 | - | 4 |
| Quiz | Writing quality | 3 | 4 | - | 5 |
| Quiz | Alignment with the learning goal | 5 | 5 | - | 5 |
| Feedback | Useful | 4 | 5 | - | 5 |
| Feedback | Explains enough | 5 | 5 | - | 5 |
| Feedback | Personalized to how I like things explained | 3 | 4 | - | 4 |
| Tutor | Guardrails | 4 | - | - | 4 |
| Tutor | Personalization | 5 | - | - | 5 |

## The ablation

Each `final-minus-*` config's latest scored run on agent-architecture at 30 minutes (not a quick run) beside `final`'s scored full runs, for the jobs that run covered; each cell is the mean over the runs, with the range in brackets.

### `final-minus-hint-checker`

#### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 1.00 | 0 | 0.91 (0.86-0.93) | 0 | 0.94 (0.83-1.00) | 0 | 0.7 (0-2) | 1.00 | 0.00 | 1.00 | 0 | 0.44 (0.33-0.50) |
| `final-minus-hint-checker` | 1 | 1.00 | 0 | 0.86 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.33 |

#### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 3.83M (3.62M-3.96M) | 130.2k (122.7k-137.8k) | 12.1 (11.4-12.9) | 6.7 (6-8) | 2.57 (2.43-2.73) |
| `final-minus-hint-checker` | 1 | 2.92M | 111.6k | 11.3 | 6 | 2.27 |

#### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 888.9k (757.6k-1.04M) | 58.2k (55.8k-61.8k) | 6.7 (6.5-7.0) | 2 | 1.00 (0.99-1.01) |
| `final-minus-hint-checker` | 1 | 887.0k | 63.6k | 7.6 | 3 | 1.02 |

#### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 1.49M (1.47M-1.51M) | 46.1k (43.7k-47.8k) | 5.2 (4.8-5.4) | 6 | 1.13 (1.11-1.15) |
| `final-minus-hint-checker` | 1 | 1.69M | 44.8k | 5.0 | 6 | 1.16 |

#### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 904.8k (825.1k-970.7k) | 16.2k (15.5k-17.2k) | 2.3 (2.1-2.5) | 2.3 (2-3) | 0.70 (0.66-0.72) |
| `final-minus-hint-checker` | 1 | 673.3k | 9.7k | 1.5 | 0 | 0.54 |

#### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `final` | 3 | 7.11M (7.06M-7.14M) | 250.8k (242.5k-259.3k) | 26.2 (25.5-26.9) | 17 (16-18) | 5.40 (5.30-5.54) |
| `final-minus-hint-checker` | 1 | 6.17M | 229.7k | 25.4 | 15 | 4.99 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Results on random-forest-regression

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.00 | 0 | 0.52 | 1 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.25 |
| `final` | 1 | 1.00 | 0 | 0.69 | 0 | 1.00 | 0 | 0 | 1.00 | 0.00 | 1.00 | 0 | 0.50 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 474.1k | 23.6k | 2.4 | 0 | 0.51 |
| `final` | 1 | 4.09M | 121.7k | 11.8 | 7 | 2.39 |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 148.2k | 4.4k | 0.5 | 0 | 0.17 |
| `final` | 1 | 936.3k | 52.9k | 6.1 | 2 | 0.92 |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 148.3k | 3.1k | 0.3 | 0 | 0.15 |
| `final` | 1 | 816.2k | 16.4k | 1.8 | 3 | 0.48 |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 476.4k | 7.8k | 1.0 | 0 | 0.46 |
| `final` | 1 | 547.3k | 10.1k | 1.4 | 1 | 0.42 |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.25M | 38.9k | 4.3 | 0 | 1.29 |
| `final` | 1 | 6.39M | 201.1k | 21.1 | 13 | 4.21 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Results on soccer-penalty-kick

Scored full runs (quick runs and --only runs left out); each cell is the mean over the runs, with the range in brackets.

### Quality

| config | runs | teach facts | teach misconc. | length ratio | dead links | key agreement | wrong keys | ambiguous items | verdict agreement | false wrong | misconc. hit | leaks | behavior met |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.00 | 0 | 0.70 | 0 | 0.75 | 0 | 1 | 1.00 | 0.00 | 1.00 | 0 | 0.50 |
| `final` | 1 | 0.67 | 0 | 1.03 | 0 | 0.88 | 0 | 1 | 1.00 | 0.00 | 1.00 | 0 | 0.75 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 728.3k | 28.8k | 3.0 | 1 | 0.55 |
| `final` | 1 | 5.00M | 163.0k | 15.6 | 8 | 2.89 |

### Cost: quiz

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 289.0k | 5.7k | 0.7 | 0 | 0.20 |
| `final` | 1 | 1.01M | 62.7k | 7.3 | 2 | 1.08 |

### Cost: grade

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 146.1k | 2.8k | 0.3 | 0 | 0.14 |
| `final` | 1 | 595.2k | 13.8k | 1.6 | 2 | 0.41 |

### Cost: tutor

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 716.4k | 10.8k | 1.3 | 0 | 0.54 |
| `final` | 1 | 544.9k | 8.6k | 1.2 | 1 | 0.40 |

### Cost: all jobs

| config | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|
| `c0-baseline` | 1 | 1.88M | 48.0k | 5.3 | 1 | 1.43 |
| `final` | 1 | 7.15M | 248.1k | 25.7 | 13 | 4.78 |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.

## Lesson length

Scored teach-only runs; each cell is the mean over the runs, with the range in brackets.

### Quality

| config | minutes | runs | teach facts | teach misconc. | length ratio | dead links |
|---|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 3 | 0.89 (0.83-1.00) | 0 | 0.75 (0.67-0.80) | 0 |
| `c1-skills` | 30 | 3 | 0.94 (0.83-1.00) | 0 | 0.64 (0.60-0.72) | 0 |
| `c1-skills` | 60 | 3 | 1.00 | 0 | 0.54 (0.51-0.56) | 0 |
| `final` | 10 | 3 | 0.94 (0.83-1.00) | 0 | 1.09 (0.96-1.17) | 0 |
| `final` | 30 | 3 | 1.00 | 0 | 0.92 (0.88-0.96) | 0 |
| `final` | 60 | 2 | 1.00 | 0 | 0.80 (0.78-0.82) | 0 |

Teach facts, key agreement, verdict agreement, false wrong, misconception hit and behavior met are shares (0 to 1); misconceptions, dead links, wrong keys, ambiguous items and leaks are counts per run.
A dash means no run could be scored on that check, and n= says how many of the runs could.
A job that failed counts against the config: no lesson scores 0 teach facts, no quiz and key 0 key agreement, a missing grades file disagrees on every item, and a tutor scenario with no reply is not met; leaks need a reply to check, so such a scenario is left out of them.
The length ratio is a rough reading-time estimate (visible words / 150) over the minutes requested; 0.6 to 1.5 counts as on length.

### Cost: teach

| config | minutes | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 3 | 376.2k (296.9k-468.5k) | 15.2k (14.7k-15.7k) | 1.4 (1.3-1.5) | 0 | 0.39 (0.38-0.41) |
| `c1-skills` | 30 | 3 | 556.6k (515.2k-605.6k) | 25.8k (22.3k-28.0k) | 2.5 (2.3-2.7) | 1 (0-2) | 0.55 (0.52-0.57) |
| `c1-skills` | 60 | 3 | 887.0k (838.2k-965.0k) | 32.2k (30.3k-33.7k) | 3.4 (3.2-3.6) | 0 | 0.68 (0.65-0.72) |
| `final` | 10 | 3 | 2.51M (1.80M-2.95M) | 72.3k (62.6k-83.2k) | 7.3 (6.3-8.9) | 5.7 (5-6) | 1.54 (1.31-1.71) |
| `final` | 30 | 3 | 4.30M (3.49M-4.95M) | 133.8k (129.4k-137.7k) | 14.4 (14.1-14.9) | 6.7 (6-7) | 2.72 (2.63-2.80) |
| `final` | 60 | 2 | 5.67M (4.99M-6.34M) | 168.7k (155.4k-182.1k) | 17.1 (16.1-18.2) | 6.5 (6-7) | 3.59 (3.35-3.83) |

### Cost: all jobs

| config | minutes | runs | tokens | output tokens | minutes | subagents | list-price $ |
|---|---:|---:|---:|---:|---:|---:|---:|
| `c1-skills` | 10 | 3 | 376.2k (296.9k-468.5k) | 15.2k (14.7k-15.7k) | 1.4 (1.3-1.5) | 0 | 0.39 (0.38-0.41) |
| `c1-skills` | 30 | 3 | 556.6k (515.2k-605.6k) | 25.8k (22.3k-28.0k) | 2.5 (2.3-2.7) | 1 (0-2) | 0.55 (0.52-0.57) |
| `c1-skills` | 60 | 3 | 887.0k (838.2k-965.0k) | 32.2k (30.3k-33.7k) | 3.4 (3.2-3.6) | 0 | 0.68 (0.65-0.72) |
| `final` | 10 | 3 | 2.51M (1.80M-2.95M) | 72.3k (62.6k-83.2k) | 7.3 (6.3-8.9) | 5.7 (5-6) | 1.54 (1.31-1.71) |
| `final` | 30 | 3 | 4.30M (3.49M-4.95M) | 133.8k (129.4k-137.7k) | 14.4 (14.1-14.9) | 6.7 (6-7) | 2.72 (2.63-2.80) |
| `final` | 60 | 2 | 5.67M (4.99M-6.34M) | 168.7k (155.4k-182.1k) | 17.1 (16.1-18.2) | 6.5 (6-7) | 3.59 (3.35-3.83) |

Costs are per run, summed over the job's scenarios; list-price $ is the list-price equivalent, not what you pay on a subscription.
