# Tests and load

## Levels

| Level | Tests | What it proves |
|---|---|---|
| Unit | 56 | the rules of each part |
| Integration | 51 | the parts together, both roles over HTTP |
| System | 14, and 15 on the container image | the running service from outside: user, mounts, keys, a planned stop |
| Cloud setups | 3 | a runner can't write to the shared folder and can't read the key |
| Load | 3 profiles | time, errors, and where the limit is |

Some of the questions they answer:

| Question | Answer |
|---|---|
| Are nine equal runs enough? | No, ten |
| Same steps, but a changing output? | Not signed |
| One character changed in a signed file? | Refused before the first tool is called |
| Control is down? | Sealed work goes on, learning waits |
| A request with an input it has never seen? | Handed back, and the program stays sealed |
| Many runs at the same time? | None gets values of another. The load test checks every answer |

## Load

25 December 2026, on one computer. Control and one runner with half a processor each. A job calls six tools, and each one takes 20 ms. No model is involved, so this measures the service.

**30 users for 60 seconds:** 46 jobs a second, 95 of 100 within 146 ms, no error. The tools alone need 120 ms, so **Quench adds about 15 ms**.

**More and more users:**

| Users | Jobs a second | Half within | 95 of 100 within | Failed |
|---|---|---|---|---|
| 20 | 29 | 141 ms | 175 ms | 0 |
| 40 | 54 | 160 ms | 483 ms | 0 |
| 60 | 63 | 383 ms | 611 ms | 0 |
| 100 | 60 | 1.0 s | 1.3 s | 0 |
| 140 | 57 | 1.6 s | 1.9 s | 0 |

The limit is between 40 and 60 users. Then the runner's half processor is used up, and jobs wait. None failed and no answer was wrong. Other work ran on the same computer: three stress runs ended between 22 and 63 jobs a second. Plan with the low number.

More runners are the way to more. I have only measured one.

## What the new tests found

Twelve faults, each fixed and each with a test that fails without the fix. The worst ones:

- One unreadable recording stopped control from learning for good.
- Sealing a running program again replaced it with a version that nobody had compared.
- Control without a key made one in the shared folder, where every runner could read it. Now it refuses to start.
- A planned stop cut off jobs that were half done.

## Not tested

A live cloud account, shared cloud storage under load, the loss of a runner in the middle of a job, and an attack by an outside person.
