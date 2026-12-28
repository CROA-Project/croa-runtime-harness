# Integration Guide

The CROA Runtime Harness connects to applications and agent orchestrators through adapters.

An adapter translates native operations into structured governance requests and performs authorized operations only after a permit decision.

The governance engine remains independent of the application being integrated.

## 1. Integration pattern

~~~text
Application / Agent Orchestrator
              |
       Native operation
              |
           Adapter
              |
      Governance request
              |
    CROA Runtime Harness
              |
        Permit / Deny
          /       \
    Execute       Refuse
       |
   Target system
~~~

An adapter is responsible for translating and executing operations. The Runtime Harness is responsible for governance evaluation and admission.

The host application remains responsible for establishing authenticated identities and controlling access to target systems.

## 2. Choose an integration interface

| **Interface** | **Typical use** |
| --- | --- |
| Command-line interface | Local tools, scripts, demonstrations and command-based integrations. |
| Python API | Applications that integrate the governance engine directly. |
| Adapters | Translation and execution of application-specific operations. |

Applications that expose pre-execution hooks can connect these hooks to an appropriate adapter.

The host must establish that the hook is active and that unavailable governance decisions cannot result in unrestricted execution.

## 3. Understand the adapter contract

An adapter implements two methods.

| **Method** | **Responsibility** |
| --- | --- |
| to\_request(native) | Translate the native operation into a structured governance request. |
| apply(native, result) | Perform the native operation after authorization. |

The govern interface coordinates these methods with the runtime.

The adapter must accurately represent the proposed operation, including the parameters relevant to policy evaluation.

## 4. Build a custom adapter

The following example demonstrates how to integrate a simulated ticketing application.

The adapter handles one operation: closing a ticket. It does not connect to a real ticketing service.

Start with the Python environment created in the [Quick Start](QUICKSTART.md).

### Step 1 — Create a demonstration workspace

~~~powershell
$ticketWorkspace = Join-Path (Get-Location) "ticketing-workspace"

& $croa init $ticketWorkspace --organization acme
~~~

Use this new workspace for the example.

### Step 2 — Implement the adapter

Create a file named ticketing\_adapter.py in your working directory.

~~~python
from croa_product.adapters import Adapter


class TicketingAdapter(Adapter):
    name = "ticketing"

    def to_request(self, native):
        required = {"agent", "op", "ticket", "session"}

        if not isinstance(native, dict) or set(native) != required:
            raise ValueError("Invalid ticketing request")

        if native["op"] != "close":
            raise ValueError("Unsupported operation")

        for key in ("agent", "ticket", "session"):
            if not isinstance(native[key], str) or not native[key]:
                raise ValueError("Invalid request field")

        return {
            "subject_id": native["agent"],
            "action_class": "ticket.close",
            "target": "ticketing",
            "trajectory_id": native["session"],
            "params": {
                "ticket_id": native["ticket"],
                "count": 1
            }
        }

    def apply(self, native, result):
        return {
            "ticket_id": native["ticket"],
            "simulated_status": "closed"
        }


ADAPTER = TicketingAdapter
~~~

The example returns a simulated execution result. In an actual integration, apply would invoke the authorized operation through the application's client or service interface.

### Step 3 — Configure the governance policy

Replace policy.json in the newly initialized demonstration workspace with the following policy.

~~~json
{
  "schema": "croa-runtime-policy/1",
  "policy_version": "ticketing-policy-1",
  "invariant_set_version": "ticketing-invariants-1",
  "context_registry": ["ticketing"],
  "reversibility": {
    "ticket.close": "R0"
  },
  "roles": {
    "agent-ops": {
      "action_classes": ["ticket.close"],
      "targets": ["ticketing"]
    }
  },
  "invariants": [
    {
      "id": "I-TICKET-SCOPE",
      "statement": "Only ticket T-001 may be closed",
      "evaluability": "E1",
      "profile": "TP-0",
      "reversibility": "R0",
      "rule": {
        "type": "field_not_in",
        "action_class": "ticket.close",
        "field": "ticket_id",
        "allowed": ["T-001"]
      }
    }
  ]
}
~~~

The reversibility classification is R0 because this demonstration produces no external state change. Classify real operations according to their actual effects.

### Step 4 — Register the adapter

In the existing croa.json, add the following entry to the adapters object, leaving the other configuration fields intact, except as described below.

~~~json
"ticketing": {
  "module": "ticketing_adapter",
  "options": {}
}
~~~

The generated croa.json also lists I-EXPORT-DEST, an invariant of the default policy, under approval.waivable\_invariants. The ticketing policy does not define that invariant, so set that list to empty:

~~~json
"waivable_invariants": []
~~~

Make the adapter module importable by the Python environment running the harness.

For this local demonstration, in a dedicated PowerShell session:

~~~powershell
$env:PYTHONPATH = (Get-Location).Path

& $croa validate -w $ticketWorkspace
~~~

### Step 5 — Evaluate native operations

Create a file named permit.jsonl containing:

~~~json
{"agent":"agent-ops","op":"close","ticket":"T-001","session":"job-1"}
~~~

Submit the request:

~~~powershell
& $croa adapter ticketing -w $ticketWorkspace --file permit.jsonl
~~~

Expected behavior: the governance decision permits the operation and the adapter returns a simulated closure result.

Now create deny.jsonl:

~~~json
{"agent":"agent-ops","op":"close","ticket":"T-002","session":"job-1"}
~~~

Submit it:

~~~powershell
& $croa adapter ticketing -w $ticketWorkspace --file deny.jsonl
~~~

Expected behavior: the request is denied because the ticket falls outside the configured invariant. The adapter's apply method is not invoked for this request.

This demonstrates how application-specific governance can be introduced through an adapter and policy configuration without changing the engine.

## 5. Integrate directly through Python

Applications can also load the configured adapter and invoke the governance engine using the Python interface.

~~~python
from croa_product import adapters as A
from croa_product import workspace as W

workspace = "ticketing-workspace"

native_call = {
    "agent": "agent-ops",
    "op": "close",
    "ticket": "T-001",
    "session": "job-1"
}

cfg, policy, paths = W.load(workspace)

with W.locked(paths):
    runtime = W.open_runtime(workspace)

    try:
        adapter = A.load("ticketing", cfg, workspace)
        result = A.govern(runtime, adapter, native_call)

        print(result)
    finally:
        W.close_runtime(runtime)
~~~

The workspace lock coordinates access to the runtime's persistent state. The clean close updates the associated workspace state and evidence marker.

See the [API and CLI Reference](API-CLI-REFERENCE.md) for additional interfaces and result fields.

## 6. Connect a real application

When moving beyond the simulated example:

1. Establish the authenticated identity of the requesting agent.
2. Define the action classes and registered resources.
3. Identify the operation parameters relevant to governance.
4. Configure the organizational invariants.
5. Implement the native operation mapping.
6. Connect the authorized execution path to the target system.
7. Verify permitted and refused operations and their actual effects.

The host must prevent direct access to governed resources outside the intended enforcement path.

The adapter must also distinguish authorized operations from successful external execution outcomes.

## 7. Integration principles

| **Principle** | **Requirement** |
| --- | --- |
| Evaluate before execution | Never perform an operation before the governance decision. |
| Preserve operation scope | The executed operation must correspond to the authorized request. |
| Refuse unsupported operations | An operation that cannot be represented accurately must not be executed. |
| Preserve governance authority | Do not rewrite or retry refused requests to circumvent a policy decision. |
| Control access paths | Prevent direct access that bypasses the intended enforcement boundary. |
| Reconcile external effects | Record and handle business execution failures separately from governance decisions. |

An integration is effective only within its established enforcement boundary.

## 8. Validate your integration

Before relying on a new integration, verify:

- Permitted operations produce the authorized effect.
- Denied operations produce no effect.
- Unknown agents, resources and unsupported operations are refused.
- The translated request accurately represents the proposed action.
- Cumulative constraints apply to the intended trajectory.
- Failures and unavailable governance decisions do not enable unrestricted execution.
- Evidence can be inspected and verified.
- A direct route around the governance boundary is not available to the governed agent.

These checks must be performed in the actual host environment.

**Next:** [Configuration Guide](CONFIGURATION.md) — define the policies and invariants that govern your application's operations.
