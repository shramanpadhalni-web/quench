# Quench architecture

This page explains how Quench decides that a workflow can run without a model, and what stops it when that is no longer true.

## The parts

| Part | Job |
|---|---|
| **Cast** | Groups recorded runs into workflows and compiles each into typed steps |
| **Assay** | Checks that a workflow is repeatable, then signs it |
| **Ingot** | The signed file. Plain JSON, so you can read what will run |
| **Vault** | Stores ingots |
| **Kernel** | Tracks each workflow from observed to sealed, and back |
| **Mill** | Runs an ingot. It has no model client at all |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFF6D5','primaryBorderColor':'#C9A227','primaryTextColor':'#16233B','lineColor':'#8C7A3B','secondaryColor':'#FFFBEA','tertiaryColor':'#FFFDF5','fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'15px'}}}%%
flowchart TB
    T[Hook logs or<br/>OpenTelemetry spans] --> C[Cast<br/>compile]
    C --> A[Assay<br/>check and sign]
    A -->|ingot| V[(Vault)]
    H[Your host app] -.->|may it run?| K[Kernel<br/>lifecycle]
    H -->|run this| M[Mill<br/>run]
    V --> M
    M --> I[Your tools]
```

Quench is written in Python. Trace sources, storage and tool calls all sit behind small interfaces, so a new agent framework needs an adapter and no change to the core.

## Is it repeatable?

Two checks run, and both must pass.

1. **Same steps.** At least ten runs with the same tools in the same order and the same input shapes.
2. **Same output.** Wherever an exact input appears more than once, its output must be identical every time.

The second check matters because the first is easy to satisfy. In the recorded runs, an audit workflow took the same five steps 31 times. Its last step appended to a log and returned a timestamp, so it gave 31 different outputs. Sealing it on step order alone would have been a mistake.

If no input ever repeats, the second check has nothing to compare. Quench then records the result as *not observable* instead of a pass.

[Progressive Crystallization](https://arxiv.org/abs/2607.07052) also promotes agent behaviour after watching it. Its published rule looks at the sequence of actions. The output check came from asking what that rule would miss.

## Where inputs come from

For each input, Quench looks for the same value in the output of an earlier step. It keeps a link only if that link holds, at the same place, in every recorded run. One exception drops it.

In the demo's claims workflow this is enough to run all four steps from a single claim id. Short strings and small numbers are ignored because they match by chance too often.

## Earning trust, and losing it

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFF6D5','primaryBorderColor':'#C9A227','primaryTextColor':'#16233B','lineColor':'#8C7A3B','secondaryColor':'#FFFBEA','tertiaryColor':'#FFFDF5','fontFamily':'Inter, Segoe UI, sans-serif','fontSize':'15px'}}}%%
stateDiagram-v2
    direction LR
    [*] --> Observing
    Observing --> Shadow: checked and signed
    Shadow --> Sealed: 10 matches in a row
    Shadow --> Observing: one mismatch
    Sealed --> Shadow: input changed
    Sealed --> Revoked: revoked by hand
    Revoked --> [*]
```

Trust takes ten matches to gain and one failure to lose. A stricter policy, meant for work that touches money or credentials, asks for fifty and allows no mismatch at any point. No path skips the shadow stage. A workflow can be revoked from any state; the diagram shows the usual case.

## Before anything runs

Mill checks these in order. If one fails, it returns a reason and the caller gives the work to the agent.

1. The ingot is not revoked.
2. The signature is valid.
3. The signer is on the list of trusted keys, if you set one.
4. The steps in the file match the digest that was signed.
5. There is one set of inputs for every step.
6. Before each step, the input has the shape that was sealed.

The first five run before any tool is called. The shape check runs step by step, since later inputs depend on earlier outputs. A workflow can therefore stop partway, and tools with side effects should be safe to retry.

Mill calls tools through the host's own path. It adds no sandbox, and it doesn't go around the one you have.

## Limits worth knowing

- The output check only sees the period it was given. Something that changes once a day looks constant in fifteen minutes of runs.
- The revoked flag is not covered by the signature. Someone who can edit the stored file can clear it, so the store needs normal access control.
- The Kernel decides whether a workflow may run, but Mill doesn't ask it. The host has to make that check before it calls Mill.
- Without a list of trusted keys, a valid signature proves the file is unchanged. It doesn't prove who signed it.
