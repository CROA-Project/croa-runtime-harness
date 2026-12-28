# API &amp; CLI Reference

The CROA Runtime Harness exposes a command-line interface for operational workflows and a Python API for application integration.

Both interfaces provide access to the governance engine, configured policies, trajectory state and decision evidence.

The interfaces belong to the experimental software, which is not yet publicly available, and may evolve between versions.

## 1. Command-line interface

The command-line entry point is croa.

Unless otherwise specified, commands accept a workspace through --workspace or its short form -w.

If no workspace is supplied, the runtime uses CROA\_WORKSPACE, then the current directory.

Command output is structured as JSON.

### Workspace and configuration

| **Command** | **Description** |
| --- | --- |
| croa version | Display product and component versions. |
| croa init &lt;folder&gt; | Initialize a new workspace without overwriting an existing one. |
| croa validate -w &lt;workspace&gt; | Validate the configuration and policy. |
| croa validate -w &lt;workspace&gt; --explain | Explain configuration enforcement and interpretation. |
| croa status -w &lt;workspace&gt; | Inspect workspace status. |

The initialization command accepts --organization to identify the organization associated with the workspace.

### Governance operations

| **Command** | **Description** |
| --- | --- |
| croa submit | Evaluate a proposed action. |
| croa run &lt;file&gt; | Evaluate a sequence of actions described in a trajectory file. |
| croa authorize | Issue a controlled, single-use authorization. |
| croa adapter &lt;name&gt; | Submit native operations through a configured adapter. |

The submit and authorize commands accept the following request options.

| **Option** | **Description** |
| --- | --- |
| --subject | Declared subject identity. |
| --action-class | Requested operation type. |
| --target | Target resource. |
| --trajectory | Trajectory identifier. |
| --param name=value | Operation parameter; may be supplied multiple times. |
| --request &lt;file&gt; | Read a structured request from a JSON file. |
| --request - | Read a structured request from standard input. |

Parameter values are interpreted as JSON when they can be parsed as such.

### Controlled authorizations

The authorize command provides these additional options.

| **Option** | **Description** |
| --- | --- |
| --waive &lt;invariant&gt; | Identify an explicitly waivable invariant; repeatable. |
| --approver | Record the declared approver identity. |
| --ttl | Set the authorization validity period. |
| --out | Specify the authorization output file. |

Submit an authorized request using croa submit --authorization &lt;file&gt;.

Authorization issuance must be restricted to the appropriate policy authority. Authorizations do not override cumulative limits.

### Adapter operations

| **Option** | **Description** |
| --- | --- |
| --call &lt;json&gt; | Submit a single native operation. |
| --file &lt;file&gt; | Submit native operations from a JSONL file, one operation per line. |
| --authorization &lt;file&gt; | Supply a controlled exception authorization when applicable. |

See the [Integration Guide](INTEGRATION.md) for a complete adapter example.

### Evidence operations

| **Command** | **Description** |
| --- | --- |
| croa evidence verify | Verify evidence-chain integrity and HMAC authentication. |
| croa evidence list --last N | List recent evidence records. |
| croa evidence show --action &lt;id&gt; | Reconstruct the recorded history of an action. |
| croa evidence diagnose | Inspect the evidence log and its marker without modifying them. |
| croa evidence reanchor | Perform an explicit operator-controlled marker recovery operation. |

The reanchor operation is reserved for controlled recovery. It must not be used to circumvent failed evidence verification or silently reset governance state.

See the [Recovery Guide](TROUBLESHOOTING-RECOVERY.md) for its permitted use and options.

### Runtime administration

| **Command** | **Description** |
| --- | --- |
| croa stop --reason &lt;reason&gt; | Stop admission of new actions within the workspace. |
| croa start | Resume governance processing. |

Evidence remains available for inspection when a workspace is stopped.

## 2. Request format

The following example represents a structured governance request.

~~~json
{
  "subject_id": "agent-analyst",
  "action_class": "data.read",
  "target": "customer-db",
  "trajectory_id": "mission-001",
  "params": {
    "rows": 200
  }
}
~~~

The action class and target must be registered in the applicable policy.

When no trajectory identifier is provided, the runtime uses a trajectory associated with the declared agent.

The caller supplies the subject identity. Authentication remains the responsibility of the integrating application.

## 3. Decision result

A denied request may return a result similar to:

~~~json
{
  "decision": "deny",
  "executed": false,
  "indeterminate": false,
  "stage": "C2",
  "reason_code": "C2:INVARIANT_VIOLATED",
  "reason": "...",
  "invariant_ids": ["I-READ-ROWS"],
  "action_id": "act-...",
  "trajectory_id": "mission-001"
}
~~~

| **Field** | **Description** |
| --- | --- |
| decision | Operational permit or deny result. |
| executed | Internal execution status reported by the runtime. |
| indeterminate | Whether evaluation could not produce a definitive result. |
| stage | Governance component associated with the result. |
| reason\_code | Machine-readable decision reason. |
| reason | Human-readable explanation. |
| invariant\_ids | Relevant invariant identifiers. |
| action\_id | Identifier used to correlate evidence records. |
| trajectory\_id | Associated trajectory. |

When using an adapter, the result also contains adapter and effect information.

The internal executed field must not be treated as independent proof that an external business operation succeeded. Inspect the adapter outcome and reconcile external effects.

## 4. Decision reason codes

| **Reason code** | **Meaning** |
| --- | --- |
| SURFACE:&lt;reason&gt;:&lt;dimension&gt; | Request refused at agent-scope admission. |
| C3:NOT\_GROUNDED | Target not registered in the context. |
| C3:UNAVAILABLE | Context resolution unavailable. |
| C2:INVARIANT\_VIOLATED | An applicable invariant was violated. |
| C2:TRAJECTORY\_LIMIT | The request would exceed a cumulative limit. |
| C2:AMBIGUOUS | Evaluation could not establish an acceptable outcome. |
| C2:C4\_UNAVAILABLE | Required trajectory evaluation unavailable. |
| C7:AUTHORIZATION\_INVALID | Authorization rejected during contract compilation. |
| C6:&lt;block reason&gt; | Execution contract refused at admission. |
| C6:AUTHORIZED:&lt;basis&gt; | Execution contract admitted. |
| ADAPTER:UNMAPPED | Native operation could not be translated. |
| PRODUCT:STOPPED | Governance workspace is stopped. |
| PRODUCT:EVIDENCE\_REJECTED | Evidence could not be accepted. |
| RUNTIME:ERROR:&lt;type&gt; | Internal runtime error resulting in refusal. |

## 5. CLI exit codes

| **Code** | **Meaning** |
| --- | --- |
| 0 | Operation completed or action permitted. |
| 1 | Evidence verification failed. |
| 2 | Usage or configuration error. |
| 3 | Action denied by governance. |
| 4 | Action refused following an indeterminate evaluation. |
| 5 | Workspace is stopped. |
| 6 | A trajectory step did not match its declared expected result. |

Integrations should distinguish a governance denial from a software or configuration error. Neither an unavailable decision nor an evaluation error should be interpreted as permission.

## 6. Python API

### Workspace management

Module: croa\_product.workspace

| **Interface** | **Description** |
| --- | --- |
| load(workspace) | Load configuration, policy and workspace paths. |
| locked(paths) | Coordinate writing access to the workspace. |
| open\_runtime(workspace) | Open the runtime after checking existing evidence. |
| close\_runtime(rt) | Close the runtime and update persistent workspace state. |
| with\_action\_id(request) | Assign a unique action identifier. |

Workspace operations may raise configuration, evidence or stopped-workspace errors.

### Runtime interface

Class: croa\_runtime.runtime.Runtime

| **Method** | **Description** |
| --- | --- |
| submit(request, authorization=None) | Evaluate a structured governance request. |
| issue\_authorization(request, ttl, waived) | Issue a controlled exception authorization. |
| verify\_evidence() | Verify evidence integrity and decision correlation; returns (ok, detail). |
| reconstruct(action\_id) | Reconstruct the recorded lifecycle of an action. |
| trajectory\_state(trajectory\_id) | Return the recorded trajectory state. |
| executed\_total(trajectory\_id, field) | Calculate a total from recorded internal execution events. |
| save\_state(path) | Write a readable trajectory state snapshot. |
| present(ecc, subject\_id, operation=None) | Present an execution contract directly to the admission component for controlled low-level use. |

For normal application integration, use submit or the adapter governance interface rather than presenting contracts directly.

### Adapter interface

Module: croa\_product.adapters

| **Interface** | **Description** |
| --- | --- |
| Adapter | Base class for application-specific adapters. |
| load(name, cfg, workspace) | Load and initialize a configured adapter. |
| govern(rt, adapter, native, authorization=None) | Translate, evaluate and perform an operation only following a permit. |

The adapter governance result includes the operation decision and the outcome reported by the adapter.

## 7. Python usage example

~~~python
from croa_product import workspace as W

workspace = "workspace"

cfg, policy, paths = W.load(workspace)

with W.locked(paths):
    runtime = W.open_runtime(workspace)

    try:
        request = W.with_action_id({
            "subject_id": "agent-analyst",
            "action_class": "data.read",
            "target": "customer-db",
            "trajectory_id": "mission-001",
            "params": {"rows": 10}
        })

        result = runtime.submit(request)
        print(result["decision"])

        ok, detail = runtime.verify_evidence()
        print(ok, detail)

    finally:
        W.close_runtime(runtime)
~~~

This example assumes an initialized workspace containing the appropriate demonstration policy.

It evaluates a governance request without accessing a real customer database.

## 8. Workspace files and formats

| **File** | **Purpose** |
| --- | --- |
| croa.json | Runtime configuration — croa-harness-config/1. |
| policy.json | Governance policy — croa-runtime-policy/1. |
| data/c5/evidence.jsonl | Persistent governance evidence. |
| data/state/trajectories.json | Readable trajectory state snapshot. |
| evidence-head.json | Evidence marker, stored beside the state file. |
| data/events.jsonl | Operational telemetry. |

Paths may be configured through croa.json.

The evidence log is the persistent record. The trajectory snapshot is a cache, and telemetry is not governance evidence.

For configuration examples, see the [Configuration Guide](CONFIGURATION.md). For application-specific adapters, see the [Integration Guide](INTEGRATION.md).
