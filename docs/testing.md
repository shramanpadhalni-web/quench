# Tests and load

## Levels

| Level | Tests | What it proves |
|---|---|---|
| Unit | 80 | the rules of each part |
| Integration | 69 | the parts together, both roles over HTTP |
| System | 14, and 25 on the container image | the running service from outside: user, mounts, keys, a planned stop, and which container reaches which |
| Cloud setups | 3 | a runner can't write to the shared folder, read the key or reach the recorded runs |
| Scan | | no serious known hole in the image |
| Load | 3 profiles | time, errors, and where the limit is |

Some of the questions they answer:

| Question | Answer |
|---|---|
| Are nine equal runs enough? | No, ten |
| Same steps, but a changing output? | Not signed |
| One character changed in a signed file? | Refused before the first tool is called |
| Control is down? | Sealed work goes on, learning waits |
| A request with an input it has never seen? | Handed back, and the program stays sealed |
| Can the agent's key sign? | No, and a key with both rights stops the start |
| Signing something else than what was shown? | Refused |
| Many runs at the same time? | None gets values of another. The load test checks every answer |

## Load

28 December 2026, on one computer. Control and one runner with half a processor each. A job calls six tools, and each one takes 20 ms. No model is involved, so this measures the service.

**30 users for 60 seconds:** 47 jobs a second, half within 129 ms, 95 of 100 within 135 ms, no error. The tools alone need 120 ms, so **Quench adds about 9 ms**.

**More and more users:**

| Users | Jobs a second | Half within | 95 of 100 within | Failed |
|---|---|---|---|---|
| 20 | 31 | 129 ms | 139 ms | 0 |
| 40 | 64 | 129 ms | 139 ms | 0 |
| 60 | 93 | 131 ms | 144 ms | 0 |
| 80 | 122 | 136 ms | 229 ms | 0 |
| 100 | 118 | 311 ms | 466 ms | 0 |
| 140 | 110 | 687 ms | 857 ms | 0 |

From 80 users on, the runner's half processor is used up, and jobs wait. None failed and no answer was wrong. The computer matters: on 25 December, with other work on it, runs of the same test ended between 22 and 63 jobs a second. Plan with the low number.

More runners are the way to more. I have only measured one.

## What the new tests found

Twelve faults, each fixed and each with a test that fails without the fix. The worst ones:

- One unreadable recording stopped control from learning for good.
- Sealing a running program again replaced it with a version that nobody had compared.
- Control without a key made one in the shared folder, where every runner could read it. Now it refuses to start.
- A planned stop cut off jobs that were half done.

## Not tested

A live cloud account, shared cloud storage under load, the loss of a runner in the middle of a job, and an attack by an outside person.
