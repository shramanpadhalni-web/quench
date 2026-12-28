# One request, call by call

These requests and responses were captured from the service running locally: one control, one runner and a small set of lease tools. The leases are synthetic. Ids are shortened, and long text is cut where you see `...`. Each request carries the key of its caller: the agent may only send runs, the operator may look and sign, the app may only run.

![Sequence of calls for one lease](diagrams/call-flow.svg)

Interactive version: [docs/interactive/call-flow.html](https://shramanpadhalni-web.github.io/quench/docs/interactive/call-flow.html)

## 1. The agent works, and Quench listens

Each tool call the agent makes is sent to control as an OpenTelemetry span. This is the only connection to the agent.

```http
POST /v1/traces            → control
```
```json
{
  "name": "execute_tool extract_clause",
  "attributes": {
    "gen_ai.tool.name": "extract_clause",
    "gen_ai.tool.call.arguments": {"text": "LEASE L-004 ...", "clause_type": "term"},
    "gen_ai.tool.call.result": {"clause_type": "term", "value": 72}
  }
}
```

The attributes are shown here as a plain object. On the wire they use the standard OTLP list format.

## 2. After twelve runs, look and sign

First a person looks at what Quench has learned:

```http
GET /v1/workflows/9f5d6c9a27926995            → control
```
```json
{
  "runs": 12,
  "passed": ["no_branching", "purity"],
  "refusals": [],
  "digest": "b0dff8a82bde...",
  "steps": [
    {"step": 0, "tool": "read_lease", "sends": {"document_id": "from the caller"}},
    {"step": 1, "tool": "extract_clause",
     "sends": {"clause_type": "always 'term'", "text": "from the answer of step 0"}},
    ...
  ]
}
```

Then they sign exactly this. If new runs changed the steps in the meantime, the digest no longer fits and the signature is refused.

```http
POST /v1/workflows/9f5d6c9a27926995/seal            → control
{"digest": "b0dff8a82bde..."}
```
```json
{
  "sealed": true,
  "steps": 6,
  "verified_by": ["no_branching", "purity"],
  "state": "shadow",
  "note": "registered for shadow comparison; not yet authorised to execute"
}
```

It is signed, but it can't run yet. If you ask a runner now, you get the work back:

```json
{"handled": false, "reason": "workflow is shadow, not sealed"}
```

## 3. Ten new agent runs match

Nobody has to ask for this. Control compares new runs as they arrive. After the tenth match:

```http
GET /v1/workflows            → control
```
```json
{
  "workflow": "9f5d6c9a27926995",
  "state": "sealed",
  "tools": ["read_lease", "extract_clause", "extract_clause",
            "extract_clause", "extract_clause", "write_record"],
  "runs_seen": 22,
  "shadow_matches": 10,
  "inputs": [{"step": 0, "field": "document_id", "shape": "str"}]
}
```

`inputs` is the useful part. Of everything those six calls need, the caller has to send only `document_id`.

## 4. Run it without a model

```http
POST /v1/workflows/9f5d6c9a27926995/run            → runner
{"inputs": {"document_id": "L-050"}, "run_id": "demo-1"}
```

The runner checks the state, signature, key and inputs. Then it makes these calls to your tool endpoint:

| # | Call | Arguments | Result |
|---|---|---|---|
| 1 | `read_lease` | `document_id: "L-050"` | `text: "LEASE L-050 ..."` |
| 2 | `extract_clause` | text from 1, `"term"` | `36` |
| 3 | `extract_clause` | text from 1, `"annual_rent"` | `575000` |
| 4 | `extract_clause` | text from 1, `"escalation"` | `3.0` |
| 5 | `extract_clause` | text from 1, `"renewal"` | `"YES"` |
| 6 | `write_record` | the id, and a record built from 2 to 5 | `written: "L-050"` |

The app gets this back:

```json
{
  "handled": true,
  "run_id": "demo-1",
  "model_calls": 0,
  "output": {"written": "L-050", "fields": ["annual_rent", "escalation", "renewal", "term"]}
}
```

The full reply also has the time each step took. For the same lease, the agent's own path wrote an identical record.

## 5. When something is off

Every one of these returns `"handled": false` and a reason. Your app then calls the agent, as it did before Quench.

| What happened | Reason in the reply |
|---|---|
| An input the workflow has never seen | `unknown input: region` |
| A tool failed | `step 0 failed: RuntimeError: read_lease: HTTP 422 ...` |
| Someone revoked it | `workflow is revoked, not sealed` |
| Someone stopped everything | `all execution was stopped by an operator` |

If a tool was already involved, the reply also says what finished:

```json
{
  "handled": false,
  "reason": "step 0 failed: RuntimeError: read_lease: HTTP 422 ...",
  "completed_steps": [],
  "world_changed": false
}
```

## What your app needs

One `if`. The rest of your code stays as it is.

```python
answer = post(f"{RUNNER}/v1/workflows/{workflow}/run", {"inputs": {"document_id": lease}}, key=APP_KEY)
result = answer["output"] if answer["handled"] else agent.run(lease)
```
