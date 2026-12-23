# One page: latency, cost and business case

## Latency (measured)
| Measure | Result |
|---|---|
| Response start, median | 0.26 s |
| Response start, worst | 0.42 s |
| Tool calls | 209 to 544 ms |

15 turns across 2 calls. Timed from finished transcript to first audio; excludes end-of-speech detection and network. A short filler line plays before each tool call.

## Cost per call (measured, Bolna call history)
| Call length | Cost |
|---|---|
| 1 min 41 s | $0.070 |
| 1 min 47 s | $0.070 |
| 4 min 25 s | $0.158 |

About $0.04 a minute.

## Business case (estimates, not Acko data)
| Input | Value |
|---|---|
| Calls a month | 10,000 (assumption) |
| Resolved without a person | 60% (assumption) |
| Human cost per call | ₹85 (low end of Acefone's 2026 ₹85 to ₹150, e-commerce support) |
| AI cost per call | ₹10 (estimate) |
| Setup cost | ₹5 lakh (assumption) |

- People only: ₹8.5 lakh a month
- AI first: ₹4.4 lakh a month
- Saving: ₹4.1 lakh a month; payback about 1.2 months
- At 40% resolved: ₹2.4 lakh saved. At 80%: ₹5.8 lakh saved.
- Monthly upkeep is not included.

## Go / no-go after a 4-week pilot
Go if at least 60% of calls are resolved without a person, with zero disclosures before verification, zero filings without a clear yes, and median response start under 1 s.
