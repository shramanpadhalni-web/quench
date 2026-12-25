# Risks

What I would tell a customer before the first pilot.

| | Weakness | What can happen | What I would do |
|---|---|---|---|
| 1 | **Control and runners accept the same API token** | whoever steals it from a runner can teach and seal programs through control's API. They still can't sign a file themselves or change one | a second token for sealing and revoking |
| 2 | **Recorded runs are never deleted, and all are read for each comparison** | control gets slower with every run, see below | keep a window for each task |
| 3 | **Recorded runs hold plain business data** | a leak of the folder is a leak of that data | mask it on the way in, and delete it after a while |
| 4 | **The list of states is not signed** | write access to the storage could bring back a revoked program | sign each entry |
| 5 | **Only inputs are watched for change** | a tool that keeps its form but means something else is not noticed | let the agent repeat one run in a hundred and compare |
| 6 | **A tool that fails in the middle leaves work half done** | the agent gets the list of finished steps and has to go on from there | an undo step for tools that have one |
| 7 | No setup ran in a live cloud account | surprises on the first day | one deployment to a test account |
| 8 | Counters and logs, but no alerts and no traces | an operator has to look | alerts, one trace for each run |

## What breaks first

One comparison reads all recorded runs:

| Runs recorded | One comparison |
|---|---|
| 100 | 0.03 s |
| 1,000 | 0.26 s |
| 5,000 | 1.56 s |

A comparison happens every 15 seconds. From these numbers, at about 50,000 runs one takes as long as the pause between two, and a revocation would have to wait behind it. Requests are the easier part: runners share nothing that they write, so more of them do more work.
