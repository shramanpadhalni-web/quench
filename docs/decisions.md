# Decisions

Each one has a price. I write it down, so that nobody has to find out later.

## Two checks before signing

**The problem.** A common rule says: if an agent always takes the same steps, the task is repeatable. In my recorded runs, an audit job took the same five steps 31 times, and its last step gave 31 different outputs. That rule would have promoted it.

**The decision.** The steps must be the same, *and* the same input must always give the same output.

**The price.** A job with new inputs every time has nothing to compare. The signed record then says that this check could not be made. Something that changes once a day looks constant for an hour.

## The signature covers the steps

**The problem.** A signature on the record *about* a program still holds when somebody changes a tool name inside the program.

**The decision.** The signed record contains a SHA-256 digest of every step, link and constant. A runner compares it before anything runs.

**The price.** Labels and the mark "revoked" are outside the signature. A new field in a step makes older files invalid.

## Compare with the agent by replay

**The problem.** A program must show that it would do what the agent does. If both ran for real, every payment would be sent twice.

**The decision.** Work out each input, compare it with what the agent sent, and hand back the agent's recorded output. No tool is called.

**The price.** Only inputs are compared. If most inputs come from the caller, a match proves little. Quench lists these inputs, so a reviewer can see it.

## One control, many runners, a shared folder

**The problem.** The part that faces requests holds the access to your tools. The part that signs should not be reachable through it.

**The decision.** Two roles and a folder that runners may only read. That rule is enforced three times: by the settings check, by the mount and by the cloud identity.

**The price.** Control can't be doubled, so an update means a short gap in learning. Sealed work goes on.

## A key for each caller

**The problem.** Control and runners were apart, but accepted the same token. Whoever stole it from a runner could send ten made-up runs, have them signed, send ten more, and own a properly signed program.

**The decision.** Each caller has a key with few rights and a last day. A key that may teach can't have the right to sign: the service doesn't start with one. A signature also needs the digest of the steps a person was shown.

**The price.** A new key needs a restart. One person with two keys can still do both. A company login would be better for people, and is the next step.

## A refusal is a normal answer

**The decision.** If Quench can't do a request, it answers 200 with `handled: false`, the reason and the steps already done. The app needs a single `if`: use the agent.

**The price.** A load balancer sees only successes. Refusals have to be watched through the counters.

## Find the links, ask when unsure

**The problem.** Step 3 needs a value that step 1 returned, and nobody wrote that down.

**The decision.** Search the recorded runs for the same value at the same place, in every run. One counterexample drops the link. Short words and small numbers match by chance, so they need more proof. When it is unsure, Quench asks the caller for the value.

**The price.** It finds copies, not calculations. If a step needs net plus tax, the total becomes an input for the caller.

## The HTTP server of the standard library

**The problem.** Quench also runs inside other people's programs. Each library it needs becomes one of theirs.

**The decision.** Python's own server, and one dependency for the signatures.

**The price.** Its defaults are made for small things. The load test found a waiting line of only five connections, no timeout for silent clients, and runs that were cut off at shutdown. All three are fixed and tested. It needs a load balancer in front for HTTPS.
