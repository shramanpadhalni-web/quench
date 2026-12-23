# Quench

**Finds the parts of an agent's work that no longer need a model, and runs them without one.**

An agent that has done the same task two hundred times still pays for a model on run two hundred and one. Quench reads the tool calls it already made, checks which workflows are truly repeatable, and compiles those into signed files that run with no model in the loop. If an input stops matching what was sealed, Quench refuses and hands the work back to the agent.

![Quench running a sealed workflow, then refusing altered ones](docs/media/demo.gif)

[Watch the demo](docs/media/demo.mp4) · [Download a build](../../releases/latest) · [Architecture](docs/architecture.md)

## What it does

- **Learns from recorded tool calls.** Nothing in the agent changes. It reads hook logs or OpenTelemetry spans.
- **Tests the output, not only the order of steps.** A workflow can take the same steps every time and still write a new timestamp on each run. Quench refuses to seal that.
- **Works out the data flow.** If step 3 always uses a value that step 1 returned, Quench finds the link from the traces.
- **Makes each workflow earn trust.** It has to match the agent ten times in a row before it is sealed. One mismatch sends it back.
- **Signs exactly what will run.** Tools, input shapes and data flow are all under an Ed25519 signature. Change any of them and nothing executes.

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFF6D5','primaryBorderColor':'#C9A227','primaryTextColor':'#16233B','lineColor':'#8C7A3B','secondaryColor':'#FFFBEA','tertiaryColor':'#FFFDF5','fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'15px'}}}%%
flowchart TB
    A[Agent runs] -->|tool calls| B[Compile]
    B --> C{Repeatable?}
    C -->|no| A
    C -->|yes| D[Sign]
    D --> E[Shadow]
    E -->|10 matches| F[Run without<br/>a model]
    E -->|mismatch| A
    F -->|input changed| A
```

Think of a just-in-time compiler. The agent is the interpreter, and it stays in charge of anything new. Quench takes over only the paths that have proved they come out the same.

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
| Quench's own overhead | about 0.1 ms for a four-step run |

The runs were recorded from a live agent working on synthetic documents. The overhead is the median of 500 runs with in-memory tools on a desktop PC, so it leaves out whatever your own tools cost. Four workflows are enough to show the problem is real. They are not enough to say how common it is.

## Status

**Works today:** trace capture, compiling, the repeatability checks, signing, promotion and demotion, running without a model, a command line, an MCP server and a small dashboard.

**Not there yet:**

- Only straight-line workflows. Anything that branches stays with the agent.
- Values the model puts together itself, such as a summary record, can't be traced to an earlier step. The caller has to supply them.
- Repeatable is not the same as correct. An agent that is wrong in the same way every time will pass.
- Re-checking the host's security policy when a workflow is sealed is designed but not built.

## Source

The source is private. I'm happy to walk through it or give read access for a review. Contact via [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/).

The text and media here are licensed under [CC BY-NC-ND 4.0](LICENSE).

---
Hem Chandra (Shraman) Padhalni · AI Practice Head · Forward deployed architect · Technology leadership
