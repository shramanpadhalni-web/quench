# Risks

What I would tell a customer before the first pilot.

| | Weakness | What can happen | What I would do |
|---|---|---|---|
| 1 | **A person can sign without reading** | a bad habit of an agent becomes a program | few people with that right, and a second signature for tools that change something |
| 2 | **Recorded runs hold plain business data**, for 90 days | a leak of that folder is a leak of that data | mask it on the way in |
| 3 | **All recorded runs are read for each comparison** | control gets slower with every run, see below | keep a window for each task |
| 4 | **Only inputs are watched for change** | a tool that keeps its form but means something else is not noticed | let the agent repeat one run in a hundred and compare |
| 5 | **A tool that fails in the middle leaves work half done** | the agent gets the list of finished steps and has to go on from there | an undo step for tools that have one |
| 6 | A stolen key works until its last day, or until it is taken off the list | it opens one door: teach, sign or run | company login, and keys tied to a machine |
| 7 | Stopping works before the next run | a run that has begun is finished | look again before each step |
| 8 | No setup ran in a live cloud account | surprises on the first day | one deployment to a test account |
| 9 | Counters and logs, but no alerts and no traces | an operator has to look | alerts, one trace for each run |

Three weaknesses that stood here are closed since 28 December 2026: one token for everything, recorded runs without an end, and a list of states without a signature. [What else changed](standards.md#what-this-comparison-changed)

## What breaks first

One comparison reads all recorded runs:

| Runs recorded | One comparison |
|---|---|
| 100 | 0.03 s |
| 1,000 | 0.26 s |
| 5,000 | 1.56 s |

A comparison happens every 15 seconds. From these numbers, at about 50,000 runs one takes as long as the pause between two, and a revocation would have to wait behind it. Requests are the easier part: runners share nothing that they write, so more of them do more work.
