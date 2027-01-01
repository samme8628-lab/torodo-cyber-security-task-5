# Task 5: Multi-Factor Sign-In Policy and Rollout

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full version. It is optional.

Torodo Internship · Cyber Security · Task 5 · Level: Capstone · about 30 hours

## The situation

Most people at Ghatpath Coach Lines (fictional) still sign in with a password only. On 24 November somebody outside the company tried passwords on 40 accounts for more than two hours. One of them worked.

The security lead has written a draft policy with seven rules. If it is switched on tomorrow, it would stop that attempt. It might also stop the night shift in the call centre, the finance team and the copier in Kolhapur.

You have four weeks of sign-ins. Turn the policy into code, test it on the past, and plan a change that 204 very different people can follow: some share a computer, some have no smartphone and some work only at night.

## What's in the kit

| File | What it is |
| --- | --- |
| `people.csv` | Every account, with what is needed to choose a fair second step for each person. 208 rows: `account`, `kind`, `department`, `has_smartphone`, `uses_shared_computer`, `sign_in_today`. |
| `travel.csv` | Approved travel outside India in November. 2 rows: `account`, `from`, `until`, `country`. |
| `exceptions.csv` | Written exceptions to the rules, with an end date. 2 rows: `account`, `what`, `approved_by`, `ends`. |
| `sign_ins.csv` | Every sign-in and failed try from 2 to 29 November 2026. 10,362 rows: `time`, `account`, `app`, `method`, `device`, `managed_device`, `address`, `country`, `protocol`, `result`. |
| `sign_in_policy.md` | Seven rules for allowing, asking or blocking a sign-in, and what the security lead wants. **Read this first.** |
| `second_step_options.csv` | Five kinds of second step with their needs, costs and weak points. 5 rows: `option`, `needs`, `cost_inr_per_person`, `can_be_tricked_out_of_a_person`, `works_on_shared_computer`. |
| `internship_report_guide.md` | How to write the internship report and slides your college will ask for, with a section-by-section outline. |

## Steps

1. Read sign_in_policy.md. Draw the seven rules as a decision chart, and mark what is unclear. Write down how you decided.
2. Explore the sign-ins: accounts, apps, methods, devices, hours and countries. Describe a normal day for each department.
3. Write the policy as one function with tests for each rule and for the order of the rules.
4. Replay all four weeks. Count allow, ask and block for each rule and department.
5. Look at the blocked sign-ins of real staff. Group them by cause, and say what must be fixed before the policy starts.
6. Look at the night of 24 November. Describe what happened, which account was affected, what each rule would have done and what the company must do now.
7. Check service accounts, the emergency account and the exceptions. List everything that needs a person's decision.
8. Suggest at most three changes to the draft. Replay again, and show the effect on protection and on wrongly blocked work.
9. Choose a second step for each group of people with second_step_options.csv. Consider shared computers, no smartphone, night shifts and cost.
10. Build a small code check for a time-based second step (RFC 6238): right codes, small clock differences, the same code used twice and too many tries. Use the test values of the standard.
11. Plan the change in waves with entry and stop rules, starting with IT and Finance. Include the night shift, the help desk load and a way back.
12. Write the help desk script for a lost phone: how to check who is calling without secrets that others could know, and when to say no.
13. Write a one-page guide for depot staff in simple words, and test it with someone who does not work with computers.
14. Write the two-page decision paper for the security lead.
15. Bring your internship report and slides up to date: add a section on this project (what was asked, what you did, the result, what went wrong and what you learned), refresh the introduction and conclusion, and practise the talk. The guide says how the length grows with each project. Follow internship_report_guide.md.

## Deliverables

- Public GitHub repository with the policy code, replay tool, code check, tests and a README
- replay_results.csv and wrongly_blocked.csv with causes
- night_of_24_november.md: what happened, the effect and what to do now
- policy_changes.md with the results before and after
- second_step_plan.csv: one line for each group with method, cost and reason
- rollout_plan.md with waves, stop rules and help desk load
- help_desk_script.md and staff_guide.pdf (one page), with notes from your test reader
- decision_paper.pdf (two pages)
- internship_report (PDF or .md) and slides, updated with this project, in the same place as the rest of your work

## How to submit

Put everything in one public GitHub repository. Open the link in a private or incognito window to check that it opens without signing in. Paste the link into the Task 5 box on your Torodo dashboard. Do not upload files to Torodo. A person reviews every submission within 24 hours. If something needs fixing, you'll get specific notes and can resubmit.

## Acceptance criteria

Your reviewer will check:

1. The repository opens without a login and all tests pass, including one test for the order of the rules.
2. The number of allow, ask and block answers matches the reviewer's within 1%.
3. The report gives the number of real staff who would have been blocked, and the causes.
4. The account that was taken, the service account with a new address and the two ended exceptions are found.
5. The code check accepts the test values of the standard, refuses a code that was already used and limits tries.
6. Everyone gets a second step that they can really use, with a total cost, and Finance and IT get one that cannot be tricked out of them.
7. The recovery script never uses a date of birth or employee number as proof, and the plan has stop rules and a way back.
8. The internship report has a section on this project with its result and an honest account of what went wrong, and the slides cover it in a talk of five to eight minutes.

## Self-check before you submit

- Who cannot sign in on Monday at 06:00 under your plan?
- How would you find out within ten minutes?
- What would you say to a manager who wants an exception for ever?
- Could a caller trick your recovery script?
- Which of your changes makes the company less safe, and why did you accept it?

## Tools

Free tools only: Python 3 with pandas, a spreadsheet, Git and a free GitHub account.

---

Data notice: all data is synthetic and created for Torodo. Ghatpath Coach Lines, its staff, suppliers, systems, sign-ins and contracts and every person, number and record in this kit are fictional. Network addresses are from ranges reserved for documentation. This is defensive work on files: never test, scan or sign in to a system that is not yours.
### Rule 5 – Normal worker impact analysis

The Rule 5 check identified repeated qualifying sign-in attempts for GCL140 on 24 November 2026. The account belongs to a person in the Depots department and is not a service account.

The account had a large number of failed attempts within rolling ten-minute windows from an unmanaged device. Therefore, Rule 5 would block qualifying attempts during this activity.

GCL140 also had three successful sign-ins later that day. These successful sign-ins occurred outside the identified repeated-attempt period, so the available results do not show that a successful normal sign-in was incorrectly blocked.

**Conclusion:** Rule 5 can affect a normal worker's account when repeated failed attempts reach the threshold. However, the available data does not prove that a legitimate worker was wrongly blocked. The security team should investigate the activity and provide a recovery process for genuine staff.