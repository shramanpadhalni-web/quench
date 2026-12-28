# Quench

**Your AI agent does the same task every day. Quench learns the task and runs it without the AI.**

[![A lease workflow, from agent runs to a run without a model](docs/media/demo.gif)](docs/media/demo.mp4)

**[Watch the 3½ minute walkthrough](docs/media/demo.mp4)** · [Try the demo](#try-it) · [Architecture](docs/architecture.md) · [One request, call by call](docs/worked-example.md) · [Decisions](docs/decisions.md) · [Tests and load](docs/testing.md) · [Risks](docs/risks.md) · [OWASP](docs/standards.md) · [AWS, Azure and Google Cloud](docs/cloud.md)

**On this page:** [The problem](#the-problem) · [What Quench does](#what-quench-does) · [Example](#an-example-from-start-to-finish) · [How it works](#how-it-works) · [Adding it to your app](#adding-it-to-your-app) · [When to use it](#when-to-use-it) · [Try it](#try-it) · [Numbers](#numbers) · [Cloud](#in-your-cloud) · [Security](#security) · [Why Python](#why-python) · [Questions](#questions) · [Status](#status)

## The problem

An AI agent works by asking a model what to do next, again and again, until the task is done. That is what you want when the task is new.

Most business tasks are not new. An agent that reads leases does the same six things for every lease. On the two hundredth lease it still asks the model six times, and you still pay, wait, and hope it does the same thing it did yesterday.

## What Quench does

Quench watches the agent work. When it sees a task done the same way enough times, it writes the steps down as a small program, checks it, and signs it. From then on that program does the task, and no model is called.

The agent doesn't go away. If anything looks different from what Quench learned, the work goes back to the agent.

| | Agent alone | Agent with Quench |
|---|---|---|
| A task it has done many times | model decides every step | the signed program runs, no model |
| A new kind of task | model decides every step | the same: the agent does it |
| Something unexpected in the input | model decides what to do | handed back to the agent, with the reason |
| Can you see what will run? | only after it has run | yes, it is a file you can read |

If you know compilers, this is a just-in-time compiler for agents. The agent is the interpreter, and the paths that get used a lot are compiled.

## An example from start to finish

The agent gets a lease and has to save four facts from it: the term, the rent, the yearly increase and whether it can be renewed.

**1. The agent does it, as it always has.** It makes six tool calls. A tool is just a function the agent may use, such as "read this file".

```text
read_lease       L-050                    ->  the text of the lease
extract_clause   the text, "term"         ->  36
extract_clause   the text, "annual_rent"  ->  575000
extract_clause   the text, "escalation"   ->  3.0
extract_clause   the text, "renewal"      ->  YES
write_record     L-050, the four facts    ->  saved
```

**2. Quench compares the runs.** Every lease takes the same six steps. Only the values change, and Quench works out where each value comes from:

| Step | Tool | Where its input comes from |
|---|---|---|
| 1 | `read_lease` | the lease id, sent by your app |
| 2 to 5 | `extract_clause` | the text from step 1, plus a word that never changes |
| 6 | `write_record` | the lease id, plus the answers from steps 2 to 5 |

So the whole task needs one input from you: the lease id.

**3. It has to prove itself.** Quench signs the program but doesn't use it yet. It checks it against the next ten times the agent does the task. All ten must match.

**4. Now it runs.** Your app sends a new lease id. The same six tools are called in the same order, and the four facts are saved. The model is not called.

The [worked example](docs/worked-example.md) shows the real requests and responses.

## How it works

![Quench architecture: control learns and signs, runners verify and run](docs/diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/architecture.html)

There are two parts. **Control** (top) learns and signs. **Runners** (bottom) do the work.

| Step | What happens | Why |
|---|---|---|
| 1. Collect | The agent's tool calls are sent to control as a log | The agent itself doesn't change |
| 2. Compile | Runs with the same steps are grouped, and every input is traced to its source | This becomes the program |
| 3. Check | At least ten runs must take the same steps, and the same input must always give the same output | Some tasks look repeatable and are not |
| 4. Sign | A person looks at the steps, and the program is locked with a digital signature | Nobody can change it later without being noticed |
| 5. Shadow | It is compared with ten new agent runs | It earns trust before it is used |
| 6. Verify | For every request, a runner checks the signature and the inputs first | Nothing starts if something is off |
| 7. Run | The runner calls your tools, one step at a time | There is no model in this part at all |

Control has the signing key but never calls your tools. Runners call your tools but don't have the key, and they can only read the programs. Every caller has a key of its own, and one that may teach can never sign. [What is still weak](docs/risks.md)

### What the calls look like

![Sequence of calls for one lease, and for a request that is handed back](docs/diagrams/call-flow.svg)

Interactive version: [docs/interactive/call-flow.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/call-flow.html)

The top half is a normal request. The bottom half is a request with an input Quench has never seen, so the agent takes it.

### How trust is gained and lost

![Workflow states: observing, shadow, sealed, revoked](docs/diagrams/lifecycle.svg)

Interactive version: [docs/interactive/lifecycle.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/lifecycle.html)

- **Observing:** the agent does the work and Quench only watches.
- **Shadow:** the program is signed and being compared, but not used.
- **Sealed:** it runs the task.
- **Revoked:** a person switched it off for good.

One mismatch in shadow sends it back to the start. If one of your tools begins to answer in a different shape, a sealed program goes back to shadow.

## Adding it to your app

The download on this page is a demo. This is how the full service connects to an app.

Send the agent's tool calls to Quench as OpenTelemetry spans, a common logging format that many agent frameworks can already export. Then add one `if`:

```python
answer = post(f"{RUNNER}/v1/workflows/{workflow}/run", {"inputs": {"document_id": lease}}, key=APP_KEY)
result = answer["output"] if answer["handled"] else agent.run(lease)
```

If Quench can do the task, you get the result. If it can't, your agent does it, as before.

## When to use it

**A good fit**

- The agent does the same task many times: reading documents, filling records, routine checks
- The steps are the same each time, and only the data changes
- You need to show exactly what will run, and what ran

**Not a good fit**

- Every request is different, such as open conversation or research
- The model writes something itself, such as a summary or a reply
- The steps depend on what was found along the way

## Try it

Windows x64. No install, no API key, no network.

1. Download `quench-demo.exe` and `SHA256SUMS.txt` from the [latest release](../../releases/latest).
2. Check it, then run it:

```powershell
Get-FileHash .\quench-demo.exe -Algorithm SHA256
.\quench-demo.exe
```

It takes about a minute, and shows five things: the recorded runs, which workflows pass the checks, what Quench learned, a new lease processed without a model, and what it refuses. Use `--fast` to skip the reading pauses, or `--json` for the results alone. The build is not code-signed, so Windows may ask you to confirm it.

## Numbers

All of these come from the demo, so you can check them yourself.

| What was measured | Result |
|---|---|
| Recorded agent runs analysed | 145 runs, 622 tool calls, 4 workflows |
| Workflows signed / refused | 3 / 1 |
| Steps whose output could be tested for repeatability | 16, of which 1 was not repeatable |
| Recorded runs replayed without a model | 52 of 52 matched the agent's results |
| A lease the agent never saw | correct record, 0 model calls |
| Altered or untrusted files and inputs | 6 of 6 refused, no tool called |
| Quench's own overhead | about 0.3 ms for a six-step run |

The runs were recorded from a live agent working on synthetic documents. The 52 replayed runs are the ones it learned from, so they check the compiler. The new lease checks that it carries over. The overhead is the median of 500 runs with in-memory tools on a desktop PC, so it leaves out whatever your own tools cost. Four workflows are enough to show the problem is real. They are not enough to say how common it is.

## In your cloud

Quench is built as one container image with two roles, and there is a Terraform recipe for each cloud. The image and recipes are private, like the source. This is what each one uses:

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Control and runners | ECS Fargate | Container Apps | Cloud Run |
| Shared storage | EFS | Azure Files | Cloud Storage |
| Keys and tokens | Secrets Manager | Key Vault | Secret Manager |
| Private entry | Internal load balancer | Internal ingress | Internal ingress |

The containers are tested end to end on a local machine. The recipes pass `terraform validate` and their own tests, which check things like "a runner can't read the signing key". **They have not been deployed to a live account yet.** [Diagrams and details](docs/cloud.md)

## Security

A program that acts without a model has to be safe in other ways than an agent. I compared Quench line by line with the **OWASP Top 10 for Agentic Applications 2026**, the OWASP lists for LLM applications and for MCP, and NIST's zero trust: 3 of the 10 agent risks are held, 7 partly, none is open.

| Question | Answer |
|---|---|
| Can an agent teach something bad and have it signed? | Not alone. The key that teaches can't sign, and a person sees every step first |
| Can a stolen runner do more than run? | No. It can't sign, can't read the recorded runs, and calls only the tools on its list |
| Can I stop everything? | Yes, with one call. The work goes back to the agent |
| Who did what? | The log names the key behind each action |

It is my own comparison, not a certificate. [All ten risks, what is only partly solved, and what I changed](docs/standards.md)

## Why Python

| Reason | What it means here |
|---|---|
| **It has to live inside your agent** | Quench can run as a library in the same process as the agent, and most agents are written in Python. Another language would need a second program or a binding |
| **It must not bring trouble** | Each dependency of Quench becomes one of yours. The core needs a single one, `cryptography` |
| **The gain isn't in the language** | What it saves is model calls, and those take seconds. Quench itself needs about 0.3 ms for a six-step run |

**The price:** one Python process runs one thread at a time, so a runner grows by adding more runners. In the load test, half a processor was full between 40 and 80 users, depending on what else the computer did.

**When I would change it:** if a profile shows that the runner itself is the slow part. Then only that part moves to Rust, behind the same Python call, as in [Python authors, Rust runs](https://github.com/shramanpadhalni-web/python-authors-rust-runs).

## Questions

**Does it replace my agent?** No. The agent teaches Quench, and handles everything Quench hasn't learned.

**What if Quench learned something wrong?** Ten new agent runs in a row have to match before it is used. That catches programs that differ from the agent. It doesn't catch an agent that is wrong in the same way every time, so check your agent's results first.

**Which tasks does it refuse?** Any task where it sees the output change while the input stays the same. In the demo, one task took the same five steps 31 times but wrote a new time stamp on each run. Quench refuses to sign it.

**What if a tool fails halfway?** The run stops, and the reply lists the steps that finished, so the agent knows what has already happened.

**Can someone change a signed program?** Not without being noticed. If a step, a fixed value or the signature is changed, the runner refuses and calls nothing.

**Do I have to use a certain model or framework?** No. Quench only looks at tool calls, not at the model that made them.

## Status

**Works today:** trace capture, compiling, the repeatability checks, signing, automatic shadow comparison, promotion and demotion, running without a model, the control and runner service, a command line, an MCP server and a small dashboard.

The demo to download is version 0.2.0. It shows the learning, the checks and the signature. The separate keys, the stop call and the other changes from the security check are newer and belong to the service.

**Not there yet:**

- Only straight-line workflows. Anything that branches stays with the agent.
- If the model writes something itself, such as a summary, that value can't be traced. The caller has to supply it, or the agent keeps the work.
- Repeatable is not the same as correct. An agent that is wrong in the same way every time will pass.
- Cloud recipes are checked but not yet run in a live account.
- Re-checking the host's security policy when a workflow is sealed is designed but not built.

## Source

The source is private. I'm happy to walk through it or give read access for a review. Contact via [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/).

The text and media here are licensed under [CC BY-NC-ND 4.0](LICENSE).

---
Hem Chandra (Shraman) Padhalni · AI Practice Head · Forward deployed architect · Technology leadership
