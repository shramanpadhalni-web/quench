# Quench

**Finds the parts of an agent's work that no longer need a model, and runs them without one.**

An agent that has done the same task two hundred times still pays for a model on run two hundred and one. Quench reads the tool calls it already made, checks which workflows are truly repeatable, and compiles those into signed files that run with no model in the loop. Anything it doesn't recognise goes back to the agent.

[![A lease workflow, from agent runs to a run without a model](docs/media/demo.gif)](docs/media/demo.mp4)

**[Watch the 3½ minute walkthrough](docs/media/demo.mp4)** · [Download the demo](../../releases/latest) · [Architecture](docs/architecture.md) · [One request, call by call](docs/worked-example.md) · [AWS, Azure and Google Cloud](docs/cloud.md)

## The idea in one example

An agent reads a lease and saves four facts from it. That takes six tool calls, and a model decides each one:

| Step | Tool | Where its input comes from |
|---|---|---|
| 1 | `read_lease` | `document_id`, from the caller |
| 2 to 5 | `extract_clause` | the text from step 1, plus a fixed clause name |
| 6 | `write_record` | the id, plus the four answers from steps 2 to 5 |

The next lease takes the same six steps, and so does the one after. Only the values change. Quench works out that table by itself, from recorded runs. After that, the caller sends one document id, the six calls happen, and no model is involved.

Think of a just-in-time compiler. The agent is the interpreter, and it stays in charge of anything new. Quench takes over only the paths that have proved they come out the same.

## How the parts fit

![Quench architecture: control learns and signs, runners verify and run](docs/diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/architecture.html)

1. **Collect.** The agent's tool calls arrive as OpenTelemetry spans. The agent itself is not changed.
2. **Compile.** Runs with the same steps are grouped, and each input is traced to where it came from.
3. **Check.** At least ten runs must take the same steps, and the same input must always give the same output.
4. **Sign.** The steps, fixed values and data flow go into one readable file, under an Ed25519 signature.
5. **Shadow.** The signed workflow is compared with new agent runs. Ten matches in a row seal it. One mismatch sends it back.
6. **Verify.** On every request, a runner checks the state, signature, key and inputs before it calls anything.
7. **Run.** It calls your tools, one step at a time. It has no model client at all.

Control and runners are separate on purpose. Control holds the signing key and never calls a tool. Runners call tools, but they can only read, and they can't sign.

## How the calls happen

![Sequence of calls for one lease, and for a request that is handed back](docs/diagrams/call-flow.svg)

Interactive version: [docs/interactive/call-flow.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/call-flow.html)

The [worked example](docs/worked-example.md) shows the real requests and responses for this.

## Try it

Windows x64. No install, no API key, no network.

1. Download `quench-demo.exe` and `SHA256SUMS.txt` from the [latest release](../../releases/latest).
2. Check it, then run it:

```powershell
Get-FileHash .\quench-demo.exe -Algorithm SHA256
.\quench-demo.exe
```

It takes about a minute. Use `--fast` to skip the reading pauses, or `--json` for the results alone. The build is not code-signed, so Windows may ask you to confirm it.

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

Quench ships as one container image with two roles. There is a Terraform recipe for each cloud:

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Control and runners | ECS Fargate | Container Apps | Cloud Run |
| Shared storage | EFS | Azure Files | Cloud Storage |
| Keys and tokens | Secrets Manager | Key Vault | Secret Manager |
| Private entry | Internal load balancer | Internal ingress | Internal ingress |

The containers are tested end to end on a local machine. The recipes pass `terraform validate` and their own tests, which check things like "a runner can't read the signing key". **They have not been deployed to a live account yet.** [Diagrams and details](docs/cloud.md)

## Status

**Works today:** trace capture, compiling, the repeatability checks, signing, automatic shadow comparison, promotion and demotion, running without a model, the control and runner service, a command line, an MCP server and a small dashboard.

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
