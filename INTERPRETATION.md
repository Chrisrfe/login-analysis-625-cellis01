# Findings and Interpretation

**Course/NetID:** ACC 625, Cellis01

This file is entirely yours — `bot.py` never reads or writes it. `FACTS.md`, the CSVs, and the charts are the computed half of this lab; this file is the judgment half. Replace every bracketed placeholder below with your actual answer. A few sentences per item is normally enough.

## Part 2 — Logins by day of week

The logins by day of week makes complete sense. Monday and Friday are all relatively equal where as Satruday is far fewer and Sunday even fewer. This follows my hypothesis of how this chart should appear. The chart also makes the weekday vs. weekend drop obvious right away, and it shows that Monday through Friday are all about the same, which is harder to notice just reading the numbers.

## Part 3 — The failure-rate list

The top of the list is suspicious for two reasons. Admin is #1 with a 100% failure rate (1,277 attempts, zero successes) and isn't in the employee file at all. EJeanneau51 is #2 with an 81.99% failure rate on over 10,500 attempts, which stands out because every other high-volume user fails less than 35% of the time.

**Post-termination logins:** I found 4,595 logins (3,413 successful) by 5 employees after their termination date. The biggest is Kameko Mathwen, who was terminated in 2013 but still logged in over 3,200 times in 2022

**Inactive accounts (30+ days, not terminated):** Two active employees haven't successfully logged in for 30+ days as of December 1, 2022: AFilon70 (107 days) and EJeanneau51 (45 days)

**Non-employee logins:** There were 1,277 login attempts from a username not in the employee file, all from "Admin." None succeeded, and they came from 42 different countries, none of them the U.S.

## Part 4 — Who deleted the records

Your candidate and one-sentence reasoning:

My candidates are IAbberley18 and HJosephson14, with CBelvin7 as a secondary guess. They were consistently active around the 418 gaps at about 1.7–2× the rate their normal activity would predict, across every test I ran. I found further digging didn't particulary provide more substantial evidence but they were the best option.

The agent's take:
- Agent's answer: I'll read the attached document first so the justification matches its policy and background.

**Justification (two sentences):**
Across three separate views of the data (users adjacent to the gaps, users in session at the gap times, and schedule match), IAbberley18 and HJosephson14 were each active during the deleted records' windows at roughly 1.7–2x the rate chance would predict, and the result held in every test. Because the log doesn't record who modified the database, we treat this as a basis for prioritizing access-rights review and interviews, not as a conclusion about who deleted the records.

**One additional test: a placebo (permutation) test on the gap windows.**
- **Setup:** Keep the real gaps' count and durations, but move them to random times that match the real ones on hour of day and day of week. Do this a few thousand times. In each run, calculate every employee's activity rate during the fake windows, then rank all employees.
- **Question it answers:** How often do the top one or two users in a random run look as elevated (about 1.7–2x) as these two do in the real data, and how often do the same two names land at the top? Someone is always at the top of a ranking of many users, and the three original tests reuse the same gaps and so aren't independent. This test shows whether these two are unusual among all employees or just the highest of a large pool.
- **Reading the result:** If both users rank in roughly the top 5% of the placebo distribution, the lead holds. If a similar result shows up often in the random runs, the 1.7–2x figure is within normal variation and shouldn't be relied on.

I only had the policy and background document, not `login_log.csv.gz` or `employee_data.csv`, so I haven't run anything. The justification is based on the figures you gave me.
- Do you agree? I think considering them as the lead candidates for futher questioning/ interviewing is a wise idea instead of immediately resulting a conclusion. The placebo test is fascinating as it assumes that someone HAS to be ranked the highest and it could just be chance that places them there. I think the most important data missing to solve this is who has access to deleting the records? I feel that would be a great way to slim down the options!

## Part 5 — Holidays

Your baseline/expectation and what the bot found:

I believe that holidays logins should be far below typical weekly logins, including possibly lower than a normal sundays login. The bot found that Memorial Day (164), Labor Day (169) and Thanksgiving (180) were all around 2% of a normal day, as expected. Independence Day had 8,533 attempts, about 105% of a normal Monday, but only 75 were successful, and almost all of the rest were failed attempts from one account in North Korea.

The agent's take:
- Agent's answer: **Independence Day (2022-07-04) is the one that doesn't match.** The other three holidays ran at about 2% of baseline, with 164 to 180 attempts against roughly 8,000 on a normal Monday or Thursday. July 4 had 8,533 attempts, which is 105% of baseline.

The success column shows that this volume isn't normal activity:

| Holiday | Attempts | Successful | Failed |
|---|---|---|---|
| Memorial Day | 164 | 134 | 30 |
| **Independence Day** | **8,533** | **75** | **8,458** |
| Labor Day | 169 | 139 | 30 |
| Thanksgiving | 180 | 139 | 41 |

- **Success rate:** About 99% of the July 4 attempts failed. On the other holidays and on a normal day, roughly 80 to 82% succeeded.
- **Legitimate use:** Successful logins were lower than on the other holidays (75 against about 135), so real employee activity looks as quiet as expected. The extra volume is almost all failures.
- **Why the total hides it:** 8,533 sits inside the baseline min-max range (7,448 to 8,816). A check on total volume alone would have passed this day.

This pattern is typical of a brute-force, password-spraying or credential-stuffing attempt. A misbehaving integration or service account stuck in a retry loop would look similar, so I'd test both explanations.

**What I'd investigate, in order:**
1. **Time profile.** Plot the failures by minute or hour. A flat, steady rate suggests automation, a short burst suggests an attack, and a rate that rises and falls suggests a person or a looping process.
2. **Target usernames.** Count distinct usernames among the failures, and check how many belong to real employees and how many don't exist. Many usernames with a few attempts each points to spraying. One or a few usernames with thousands of attempts points to brute force or a stuck service account. This is where the full outer join matters: log usernames that match no employee are themselves evidence.
3. **Source IPs and geography.** Count distinct IPs, countries and states, and compare them to the company's normal footprint. Check for one IP or a few, versus a large rotating set, and for foreign or hosting-provider ranges.
4. **The 75 successes.** Check whether any success follows a run of failures for the same username or IP, since that could be a compromise. Check whether the successful users are active employees, and whether any belong to someone terminated before July 4.
5. **Aftermath.** Look at those accounts' activity in the days after July 4, such as new locations, odd hours or a password change, and check whether the failures continued or stopped.
6. **Log integrity.** Check for `LogEntry` gaps on or around this date. This ties back to the deleted-records question: if records were removed around a large attack, that matters, and it would be worth seeing whether IAbberley18 or HJosephson14 were active on that day.

I haven't run any of this, because I only have the holiday summary, not `login_log.csv.gz`. Your baseline choice is reasonable here. Both baseline A and baseline B agree (8,095 and 8,360), so the result doesn't depend on which one you use.
- Do you agree? Yes I agree because Independence Day is over 100% of the typical Monday logins

## Part 6 — Travel distance

Your threshold and what the bot flagged:

I flagged any pair of consecutive U.S. logins by the same user that were at least 250 miles apart and implied a speed over 100 mph, since that's faster than anyone could drive and far enough that it would take a flight. This flagged 31 pairs, all from one user (MPiddlesden66), and none of them were on the same day

The agent's take:
- Agent's answer: All 31 flagged pairs belong to one account, MPiddlesden66, so this is really one case, and the pattern across pairs matters more than any single pair. Every flag is the same two areas about 1,760 to 1,790 miles apart: Santa Barbara, CA and Champaign–Urbana, IL. There are 18 Illinois-to-California flips and 13 the other way. All are overnight, and the later login always lands between 07:48 and 08:07. Each state reuses a small set of IPs (7 in California, 10 in Illinois). The slowest implied speed is 100.13 mph, so your threshold looks like about 100 mph. That means slower flips, such as over a weekend, aren't in this file.

**What separates a worth-investigating pair from an explainable one**
- **Feasibility:** Compare the elapsed time to a realistic door-to-door trip. The flight alone is about 3.5 hours, so anything under roughly 10 hours is hard to believe once airport and ground time are added.
- **Repetition:** One trip is explainable. Back-and-forth within days is not.
- **Error scale:** Imprecise geolocation is off by tens of miles, not 1,700, and it wouldn't land on the same two clusters over and over.
- **VPN:** A VPN gives a fixed exit point no matter where the person is. These locations flip with the state, so a VPN doesn't fit.
- **Corroboration:** Travel or PTO records, whether the employee is assigned to a site, device and MFA details, and whether the IPs have history for this user.

**Three calls**

1. **5324631 → 5324938 (Jun 16 23:46 IL → Jun 17 07:53 CA, 8.1 hours, 219 mph): investigate first.** This is effectively infeasible. It would mean leaving right after a late-night login and flying cross-country, and the arrival login then failed. I'd look at what the account did after that failure.

2. **5437017 → 5439881 (Jul 5 14:41 CA → Jul 6 07:50 IL, 17.1 hours, 104 mph): probably explainable.** It pairs with 5403323 → 5404689 (Jun 29 → Jun 30, IL → CA), and together they bracket the July 4 week. That fits one trip out and back, and each leg fits one flight with a connection. I'd confirm it with a PTO or travel record and check that there are no Illinois logins between Jun 30 and Jul 5.

3. **5532307 → 5534776 (Jul 20 15:13 IL → Jul 21 07:55 CA, 16.7 hours, 106 mph): fine alone, investigate in context.** The day before, 5523973 → 5526620 had the account moving California to Illinois (Jul 19 14:45 → Jul 20 07:50). So it crossed the country twice in about 41 hours, with a full workday of Illinois logins in between. One traveler doesn't do that, and credential sharing or two people using the account fits better.

The best next test is to look for overlapping or same-day sessions from both states in the full log, since concurrent sessions would settle it. I'd also check whether the timestamps are local or server time, because the 07:50 login in both states looks like either one person's routine or a scheduled job. I only had the flagged file, so these checks need the full log and `employee_data.csv`.
- Do you agree? I mostly agree. It makes sense to look at this as one case since all 31 flags are the same user going back and forth between Illinois and California, and I agree a VPN or bad location data wouldn't explain it. But the agent suggested checking for same-day logins from both states, and my bot already shows there aren't any, so I'm not fully convinced it's two people sharing the account. I'd still escalate it and ask for travel records before deciding.

## Part 7 — What we found on our own

I looked for users with a string of failed logins followed by a success. I found 1,038 runs of 5+ failures ending in a success, and 14 runs of 8+ failures within 5 minutes. Most look innocent: the success came from the same IP and state, at normal typing speed, usually from users who fail a lot anyway. What stands out is that nothing seems to lock the account. Users failed up to 16 times in a row and still got in, and POLICY.md doesn't mention a lockout rule. I'd escalate it as a possible control gap rather than an attack. One more check I'd run is whether other users failed from the same IP in the same few minutes, which would point to password spraying
