# GenLayer Builder Points Economics: Observed Mechanics and Strategy

*Research note, 25 December 2025. This analysis separates what the GenLayer
Portal officially states from what is observed in public data. Observed
rates can change at any time and are not guarantees.*

## The three currencies

The Portal runs three point types that are easy to confuse:

- **Builder Points (BP)** — earned from accepted technical contributions
  (contracts, projects, tools, research, articles, and similar).
- **Community Points (CP)** — earned from community activity, missions,
  and onboarding-style tasks.
- **GenLayer Points (GLP)** — the permanent score. BP and CP are weekly
  counters that convert into GLP; GLP is what persists on the leaderboard.

Officially (Portal documentation, updated 20 December 2025): technical
contributions earn BP, CP comes from quests and contests, and "CP and BP
convert to GenLayer Points (GLP) each week," with conversion every Sunday
at 23:59 UTC. BP begins converting once the Builder Journey is complete.
Some special quests award GLP directly instead of CP.

## Observed conversion rates (not official)

The Portal does not publish the BP/CP → GLP exchange rate. Analysis of the
Portal's own published weekly conversion totals for Season 2 found a rule
that fits six consecutive weekly runs exactly:

- **2 BP = 1 GLP**
- **20 CP = 1 GLP**

For example, the 13 December run converted 84,660 BP and 12,413,800 CP
into 663,020 GLP across 4,697 participants, consistent with
84,660/2 + 12,413,800/20 = 663,020. The same arithmetic holds for the
other five observed runs. This is strong evidence for the current rate,
but it remains *observed*, not promised: the rate can change, and earlier
Season 1 material explicitly warned that conversion rates fall as
remaining supply shrinks.

The strategic implication is immediate: **one Builder Point is worth ten
Community Points.** A task advertising "1,000 points" in CP is worth about
50 GLP; a contract accepted at 500 BP is worth about 250 GLP. Headline
point numbers are meaningless until you know which currency they are in.

## What each contribution type pays

The Portal's submission interface lists these Builder contribution types
and point ranges (observed in the live form, 25 December 2025):

| Type | Range (pts) | ≈ GLP at observed rate |
|---|---|---|
| Projects | 0–500 | 0–250 |
| Intelligent Contracts | 0–500 | 0–250 |
| Tools & Infrastructure | 0–500 | 0–250 |
| GenLayer Research | 0–500 | 0–250 |
| Ecosystem Partnerships | 0–500 | 0–250 |
| Hackathons | 0–500 | 0–250 |
| Developer Challenges | 0–500 | 0–250 |
| Workshops & Events | 0–500 | 0–250 |
| Mentorship | 0–500 | 0–250 |
| Documentation | 0–300 | 0–150 |
| Technical Articles | 0–300 | 0–150 |
| Tutorials | 0–300 | 0–150 |
| Code Reviews | 0–300 | 0–150 |
| Bug Reports | 0–200 | 0–100 |
| Other | 0–200 | 0–100 |

Ranges start at 0: acceptance does not guarantee the maximum, and stewards
score quality within the range. Points are awarded only on acceptance.

## The acceptance gate

The Portal displays an acceptance rate of about **18.5%** — fewer than one
in five submitted contributions is accepted. Sixteen stewards review
submissions from several thousand builders, so volume strategies fail
twice: most rushed work is rejected, and rejection earns nothing while
consuming the weekly slot (below). Reported steward behavior is specific
and quality-focused; for example, a project was rejected for showing a
static "VERIFIED" label with no live contract read behind it, and accepted
only after being rebuilt to read real contract state. The lesson: evidence
must be live and verifiable, not illustrative.

## Weekly slots are per type — the key discovery

The submission interface enforces a weekly capacity, with limits running
Monday 00:00 to Sunday 23:59 UTC. The non-obvious mechanic, confirmed by
direct use on 25 December 2025: **the limit is per contribution type, not
global.** After submitting two Intelligent Contracts in one week, that
type disappeared from the available list (2 of 2 used), while other types
such as Projects still showed "2 spots left this week."

This changes optimal play completely. A builder who only submits contracts
caps out at roughly 2 × 500 BP = 1,000 BP/week from that type. A builder
who ships across types — a contract, a tool, documentation, a tutorial, a
research note, a bug report — can use several independent slot pools in
the same week, each with its own range. The constraint becomes producing
genuinely distinct, quality work in multiple forms, which is precisely
what the incentive design intends: relabeling the same artifact under
multiple types is both detectable by stewards and corrosive to acceptance
rate.

## Timing: the Sunday cliff

Because conversion happens Sunday 23:59 UTC and only *accepted* work earns
points, a submission's value depends on steward review completing before
the deadline. Work submitted late in the week may be accepted after
conversion and count toward the following week instead. Practical
consequences:

- Front-load submissions early in the week (Monday–Wednesday) to maximize
  the chance of acceptance before Sunday conversion.
- Complete the Builder Journey first; until then BP does not convert at
  all. (In our account, journey completion itself credited +50 BP.)
- Unreviewed work at the deadline is not lost, but it is deferred a full
  week, and weekly counters reset — there is no partial credit for
  "almost accepted."

## Worked example

A strong week across types, at mid-range scores and the observed rate:

- 2 Intelligent Contracts accepted at 350 BP each → 700 BP
- 1 Tool accepted at 300 BP → 300 BP
- 1 Technical Article at 200 BP, 1 Tutorial at 200 BP → 400 BP
- 1 Documentation at 200 BP, 1 Bug Report at 100 BP → 300 BP

Total 1,700 BP ≈ **850 GLP** for the week — comparable to nearly three
maximum-value single-type weeks, and roughly 17× a week of CP click-tasks
at typical rates. Even at the 18.5% acceptance rate, expected value favors
fewer, better submissions across more types over many rushed submissions
in one type, because each type's slots are independent lottery tickets
with quality-weighted odds.

## Caveats

- GLP has no official monetary equivalent, is non-transferable, and no
  Season 2 GEN allocation or conversion has been announced; treat all
  point values as speculative reputation, not income.
- Observed conversion rates (2 BP = 1 GLP, 20 CP = 1 GLP) are inferred
  from public totals, fit six runs, and can change without notice.
- Ranges and slot counts are as displayed in the Portal on 25 December
  2025 and may be adjusted by the team.
- Acceptance is steward judgment; the 18.5% figure is a displayed average,
  not a per-submission probability.

## Conclusion

Builder economics reward three things: work in the BP currency rather than
CP, quality that survives an 18.5% acceptance gate, and breadth across
per-type weekly slots submitted early enough to clear review before the
Sunday conversion. Builders who understand the slot structure and the
currency exchange have a structural advantage that has nothing to do with
working more hours — only with aiming the same hours at the right types.
