# Field notes · Six agents on a winter trip

[Back to Dot Crew](../README.md) · 17 December 2026 · Opera · ChatGPT Plus · Malaysia time (UTC+8)

**Question.** Would the displayed shared allowance decrease during one internal Dot run? We recorded the Usage menu on the same account before sending the request and after refreshing the conversation. We asked for no local access or separate ChatGPT or Codex tasks.

![Reconstructed comparison of the two readings](../assets/results.svg)

| Observation | 5-hour left | Weekly left | Credits |
|---|---:|---:|---:|
| 21:11:52, before sending | 81% | 20% | 0 |
| About 21:19, after refresh | 81% | 20% | 0 |
| Visible decrease | 0 pp | 0 pp | 0 |

“pp” means percentage points. The graphic was drawn from these readings. This is a transcription of the observed interface. We have no original screenshots or provider billing records to share.

## What Dot reported

> Test result: 6 launched, 6 completed, 0 agent failures. All six were launched with defaults before I waited. I observed 5 running at once; Zao had already finished at the first status check, so I can’t verify whether all 6 ever overlapped.

Dot estimated 21:13–21:14 for the run. No per-agent timing, reasoning level or model name was available. The six assignments covered a rental pickup, a seasonal attraction, lunch, a shuttle and shrine visit, an airport transfer and dinners. Dot identified a 15-minute pickup discrepancy. It reported reading the itinerary site but only the document title, so it used supplied notes for missing context.

## What remains unknown

- The interface displays whole percentages. A small change or a delayed charge could be invisible. There was no idle control or independent attribution.
- In an earlier single-agent test the five-hour display moved from 86% to 85% while weekly stayed at 21%. We could not isolate the cause. These two runs cannot establish a per-agent price or unlimited usage.
- The test used a direct prompt with default settings. It did not test the saved instructions, guaranteed six-way concurrency, a named Astra model or any specific reasoning mode.

## Replicate without sharing private data

Use the [workshop example](../README.md#six-agents--plan-a-workshop). Report the date, time zone, plan, idle-period change, before/after/later readings, other activity and Dot’s receipt. Mark unknowns. Remove personal names, links, booking details and account information before sharing.
