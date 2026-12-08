# Findings and Interpretation

**Course/NetID:** [fill in, e.g. "ACC 625, jsmith22"]

This file is entirely yours — `bot.py` never reads or writes it. `FACTS.md`, the CSVs, and the charts are the computed half of this lab; this file is the judgment half. Replace every bracketed placeholder below with your actual answer. A few sentences per item is normally enough.

## Part 2 — Logins by day of week

[The logins by day of week makes complete sense. Monday and Friday are all relatively equal where as Satruday is far fewer and Sunday even fewer. This follows my hypothesis of how this chart should appear.]

## Part 3 — The failure-rate list

[The very top of the username failure-rate ranking is suspicious because not only does EJeanneau51 have a far higher volume of attempts but also an 81.99% failure rate.]

**Post-termination logins:** [A sentence or two describing what you found.]

**Inactive accounts (30+ days, not terminated):** [A sentence or two describing what you found.]

**Non-employee logins:** [A sentence or two describing what you found.]

## Part 4 — Who deleted the records

Your candidate and one-sentence reasoning:

[My candidates are IAbberley18 and HJosephson14, with CBelvin7 as a secondary guess. They were consistently active around the 418 gaps at about 1.7–2× the rate their normal activity would predict, across every test I ran. I found further digging didn't particulary provide more substantial evidence but they were the best option.]

The agent's take:
- Agent's answer: [I'll read the attached document first so the justification matches its policy and background.

**Justification (two sentences):**
Across three separate views of the data (users adjacent to the gaps, users in session at the gap times, and schedule match), IAbberley18 and HJosephson14 were each active during the deleted records' windows at roughly 1.7–2x the rate chance would predict, and the result held in every test. Because the log doesn't record who modified the database, we treat this as a basis for prioritizing access-rights review and interviews, not as a conclusion about who deleted the records.

**One additional test: a placebo (permutation) test on the gap windows.**
- **Setup:** Keep the real gaps' count and durations, but move them to random times that match the real ones on hour of day and day of week. Do this a few thousand times. In each run, calculate every employee's activity rate during the fake windows, then rank all employees.
- **Question it answers:** How often do the top one or two users in a random run look as elevated (about 1.7–2x) as these two do in the real data, and how often do the same two names land at the top? Someone is always at the top of a ranking of many users, and the three original tests reuse the same gaps and so aren't independent. This test shows whether these two are unusual among all employees or just the highest of a large pool.
- **Reading the result:** If both users rank in roughly the top 5% of the placebo distribution, the lead holds. If a similar result shows up often in the random runs, the 1.7–2x figure is within normal variation and shouldn't be relied on.

I only had the policy and background document, not `login_log.csv.gz` or `employee_data.csv`, so I haven't run anything. The justification is based on the figures you gave me.]
- Do you agree? [I think considering them as the lead candidates for futher questioning/ interviewing is a wise idea instead of immediately resulting a conclusion. The placebo test is fascinating as it assumes that someone HAS to be ranked the highest and it could just be chance that places them there. I think the most important data missing to solve this is who has access to deleting the records? I feel that would be a great way to slim down the options!]

## Part 5 — Holidays

Your baseline/expectation and what the bot found:

[What did you expect, and what did the bot compute?]

The agent's take:
- Agent's answer: [paste it]
- Do you agree? [yes/no, and why or why not]

## Part 6 — Travel distance

Your threshold and what the bot flagged:

[What threshold or rule did you use, and how many pairs did it flag?]

The agent's take:
- Agent's answer: [paste it]
- Do you agree? [yes/no, and why or why not]

## Part 7 — What we found on our own

[What did you look for? What (if anything) did you find? Do you think it's worth escalating? What's one additional check that would help you decide?]
