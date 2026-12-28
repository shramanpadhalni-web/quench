# Quench architecture

This page explains how Quench decides that a workflow can run without a model, and what stops it when that is no longer true. For the same thing as real requests, see [one request, call by call](worked-example.md).

![Quench architecture](diagrams/architecture.svg)

Interactive version: [docs/interactive/architecture.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/architecture.html)

## The parts

| Part | Job | Runs in |
|---|---|---|
| **Cast** | Groups recorded runs into workflows and compiles each into typed steps | control |
| **Assay** | Checks that a workflow is repeatable, then signs it | control |
| **Kernel** | Tracks each workflow from observing to sealed, and back | control |
| **Ingot** | The signed file. Plain JSON, so you can read what will run | storage |
| **Vault** | Stores ingots | storage |
| **Mill** | Checks an ingot and runs it. It has no model client | runner, and shadow comparison |

Quench is written in Python. Trace sources, storage and tool calls all sit behind small interfaces, so a new agent framework needs an adapter and no change to the core.

## Two roles, split by what they may touch

| | Control | Runner |
|---|---|---|
| How many | exactly one | as many as you need |
| Storage | read and write | read only |
| Signing key | yes | no, and it won't start if you give it one |
| Calls your tools | never | yes |
| Takes requests to | receive spans, seal, revoke | run |

If a runner is compromised, it can misuse the tools it was already allowed to call. It can't sign a new workflow, change a stored one or read the recorded runs. Control is a single writer, so if it's down, nothing new is learned but sealed workflows keep running.

Every caller has a key of its own:

| Caller | May |
|---|---|
| agent | send its runs |
| operator | look, sign, revoke, stop |
| app | run |
| runner | tell control that a tool has changed |

A key that may send runs can't have the right to sign. So nobody who takes over an agent can turn their own runs into a program.

## Is it repeatable?

Two checks run, and both must pass.

1. **Same steps.** At least ten runs with the same tools in the same order and the same input shapes.
2. **Same output.** Wherever an exact input appears more than once, its output must be identical every time.

The second check matters because the first is easy to satisfy. In the recorded runs, an audit workflow took the same five steps 31 times. Its last step appended to a log and returned a timestamp, so it gave 31 different outputs. Sealing it on step order alone would have been a mistake.

If no input ever repeats, the second check has nothing to compare. Quench then records the result as *not observable* instead of a pass.

[Progressive Crystallization](https://arxiv.org/abs/2607.07052) also promotes agent behaviour after watching it. Its published rule looks at the sequence of actions. The output check came from asking what that rule would miss.

## Where inputs come from

Every field of every input ends up in one of three groups, including fields inside nested objects.

- **From an earlier step.** The same value sits at the same place in an earlier output, in every recorded run. One exception drops the link.
- **Fixed.** The value never changed in at least ten runs. A clause name is a good example.
- **From the caller.** Everything else. This is what you send.

Small numbers and short words match by chance, so they count only when there are at least ten runs behind them. If a value never changed but an earlier step could also explain it, Quench doesn't guess. It leaves that field to the caller.

## Earning trust, and losing it

![Workflow states: observing, shadow, sealed, revoked](diagrams/lifecycle.svg)

Interactive version: [docs/interactive/lifecycle.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/lifecycle.html)

The runs a workflow was compiled from don't count towards its ten matches. Only new agent runs do. To compare them, Quench replays the recorded tool results, so no tool is called a second time.

A stricter policy, meant for work that touches money or credentials, asks for fifty matches. No path skips the shadow stage. A workflow can be revoked from any state; the diagram shows the usual case.

A bad request can't demote a workflow. It is demoted only when one of your own tools returns something it never returned before.

## Before anything runs

A runner checks these in order. If one fails, it returns a reason and the caller gives the work to the agent.

1. Nobody has stopped everything, the workflow is sealed, and the list that says so is signed by control.
2. The signature is valid.
3. The signer is on the list of trusted keys.
4. The steps in the file match the digest that was signed.
5. Every tool is on the list of this runner.
6. Every input is there, nothing extra was sent, and each has the shape that was sealed.

All of that happens before the first tool call. Each later step is checked again once its input is known. If a tool then fails or answers in a new shape, the workflow stops partway. The reply lists the steps that finished, so the agent knows what already happened.

Every tool call carries an `Idempotency-Key` made from the run id and the step number. If your app retries with the same run id, a tool that honours the key won't repeat its effect. Tools that change something should honour it.

## Limits worth knowing

- The output check only sees the period it was given. Something that changes once a day looks constant in fifteen minutes of runs.
- A runner refuses a list of states that is older than the last one it saw. One that has just started has seen none yet, so only control should have write access to storage.
- Quench doesn't sandbox your tools. It calls them through your own endpoint, with whatever checks that endpoint has.
