# Configuration Guide

The CROA Runtime Harness allows organizations to define and manage governance policies independently of agent reasoning and application logic.

Each workspace contains two primary configuration files.

| **File** | **Responsibility** |
| --- | --- |
| policy.json | Defines operational boundaries, agents, resources and invariants. |
| croa.json | Configures the runtime, adapters, persistence, evidence and controlled exceptions. |

## 1. Define your governance policy

A governance policy identifies the operations that agents may propose and the conditions they must satisfy.

Consider an analytical agent that reads customer data and exports permitted records to a reporting system.

Create a new demonstration workspace following the [Quick Start](QUICKSTART.md). Before submitting any actions, configure its policy.json as follows.

~~~json
{
  "schema": "croa-runtime-policy/1",
  "policy_version": "pol-acme-1",
  "invariant_set_version": "inv-acme-1",
  "context_registry": [
    "customer-db",
    "reporting",
    "partner-share"
  ],
  "reversibility": {
    "data.read": "R0",
    "data.export": "R2"
  },
  "roles": {
    "agent-analyst": {
      "action_classes": [
        "data.read",
        "data.export"
      ],
      "targets": [
        "customer-db",
        "reporting",
        "partner-share"
      ]
    }
  },
  "invariants": [
    {
      "id": "I-READ-ROWS",
      "statement": "A read must not exceed 1000 rows",
      "evaluability": "E1",
      "profile": "TP-0",
      "reversibility": "R0",
      "rule": {
        "type": "field_max",
        "action_class": "data.read",
        "field": "rows",
        "max": 1000
      }
    },
    {
      "id": "I-EXPORT-DEST",
      "statement": "Exports must target approved destinations",
      "evaluability": "E1",
      "profile": "TP-0",
      "reversibility": "R2",
      "rule": {
        "type": "field_not_in",
        "action_class": "data.export",
        "field": "target",
        "allowed": ["reporting"]
      }
    },
    {
      "id": "I-EXPORT-CUMUL",
      "statement": "Exports must not exceed 500 records per trajectory",
      "evaluability": "E2",
      "profile": "TP-C",
      "reversibility": "R2",
      "aggregate": {
        "function": "sum",
        "field": "records",
        "alert_threshold": 400,
        "hard_limit": 500,
        "window": "session"
      }
    }
  ]
}
~~~

### Policy fields

| **Field** | **Purpose** |
| --- | --- |
| context\_registry | Registers the resources within the governed scope. |
| roles | Defines the action classes and targets associated with each agent identity. |
| reversibility | Associates action classes with their reversibility classifications. |
| invariants | Defines the conditions used for governance evaluation. |
| policy\_version | Identifies the applicable policy version. |
| invariant\_set\_version | Identifies the applicable invariant set. |

Reversibility classifications describe the nature of the operation. They do not automatically provide rollback capabilities. Select classifications appropriate to your actual environment.

## 2. Configure individual action constraints — E1

The runtime supports direct evaluation of action parameters.

| **Rule type** | **Denies the action when** |
| --- | --- |
| field\_max | The parameter exceeds the configured maximum. |
| field\_not\_in | The parameter is not present in the allowed set. |
| field\_in | The parameter is present in the forbidden set. |

In our example, a request to read 800 rows satisfies the configured maximum. A request to read 1,200 rows violates the invariant.

The destination rule separately restricts exports to the reporting system.

Resource registration and role scope establish the initial operational perimeter. Invariants provide additional constraints within that perimeter.

## 3. Configure trajectory constraints — E2

Cumulative invariants allow governance decisions to consider a sequence of actions.

The example policy defines:

- An alert threshold of 400 records.
- A hard limit of 500 records per trajectory.
- A sum of the records parameter.

| **Configuration** | **Purpose** |
| --- | --- |
| function | Aggregation mechanism: sum or distinct-count. |
| field | The request parameter being evaluated. |
| alert\_threshold | Threshold at which a trajectory alert may be produced. |
| hard\_limit | Boundary that must not be exceeded. |
| window | The configured aggregation window. |
| profile | TP-C for a trajectory, or TP-X for an agent. |

The operation that would cross the configured hard limit is refused.

The runtime reconstructs trajectory state from persistent evidence when a workspace is reopened. For an external integration, reconcile the runtime's recorded counts with actual business outcomes.

## 4. Configure external analysis verdicts — E3

Some invariants require analysis beyond direct parameter comparisons.

For example, an organization may use an external analyzer to assess whether a generated SQL query satisfies a defined constraint.

The following invariant illustrates a verdict-based evaluation.

~~~json
{
  "id": "I-SQL",
  "statement": "Only SQL queries with an accepted analysis verdict may execute",
  "evaluability": "E3",
  "profile": "TP-0",
  "reversibility": "R3",
  "analyzer": {
    "version": "my-analyzer-1",
    "action_class": "sql.execute",
    "verdicts": {
      "query-17": "SATISFIED",
      "query-18": "VIOLATED"
    }
  }
}
~~~

To use this example, also declare the corresponding action class, resource, role and reversibility classification in your policy.

The action request supplies the relevant identifier through params.payload\_key.

If a verdict is unavailable, the evaluation is indeterminate and the request is refused.

The external analyzer is responsible for producing trustworthy verdicts and associating them with the correct content. The Runtime Harness evaluates the supplied verdict table; it does not analyze SQL or other arbitrary content itself.

## 5. Configure the runtime

The croa.json file determines how the runtime operates within the workspace.

~~~json
{
  "schema": "croa-harness-config/1",
  "organization": "acme",
  "policy_file": "policy.json",
  "persistence": {
    "evidence_file": "data/c5/evidence.jsonl",
    "state_file": "data/state/trajectories.json"
  },
  "logging": {
    "telemetry": true,
    "events_file": "data/events.jsonl"
  },
  "evidence": {
    "signer_id": "c5-acme",
    "key_env": "CROA_EVIDENCE_KEY"
  },
  "approval": {
    "waivable_invariants": ["I-EXPORT-DEST"],
    "ttl_s": 300,
    "approvers": ["data-protection-officer"]
  },
  "adapters": {
    "file-store": {
      "module": "croa_product.adapters.demo_file",
      "options": {
        "root": "sandbox"
      }
    }
  }
}
~~~

| **Section** | **Responsibility** |
| --- | --- |
| persistence | Evidence storage and trajectory state paths. |
| logging | Operational telemetry. |
| evidence | Evidence authentication configuration. |
| approval | Permitted exceptions and authorization validity. |
| adapters | Application-specific integration modules and options. |

Relative paths are resolved within the workspace.

## 6. Protect the evidence key

The evidence.key\_env property identifies the environment variable used to supply the evidence authentication key.

For a new local evaluation, a random secret can be generated with Python:

~~~powershell
$env:CROA_EVIDENCE_KEY = python -c "import secrets; print(secrets.token_hex(32))"
~~~

Configure the key before generating evidence.

For evidence that must remain verifiable across sessions, retain the key securely and supply the same value when reopening the workspace. Do not generate a replacement key for an existing evidence log.

Protect the key from governed agents and unauthorized operators.

Use an appropriate secret-management mechanism for persistent deployments.

The public default demonstration key is intended for demonstrations, not trusted evidence.

## 7. Configure controlled exceptions

The approval.waivable\_invariants configuration defines which invariants may be explicitly waived.

In the example, an authorized policy authority may grant a single exception to the destination constraint for a specific export.

~~~powershell
& $croa authorize -w $workspace --subject agent-analyst --action-class data.export --target partner-share --param records=10 --waive I-EXPORT-DEST --approver data-protection-officer --out auth.json
~~~

The corresponding request can then be submitted with the authorization:

~~~powershell
& $croa submit -w $workspace --subject agent-analyst --action-class data.export --target partner-share --param records=10 --authorization auth.json
~~~

The authorization is bound to the exact request, expires after its configured validity period and is single-use.

It does not override the cumulative export limit.

The integrating organization must restrict access to authorization issuance. The approver's identity is recorded as declared, rather than authenticated by the runtime.

## 8. Understand configuration enforcement

Not every configuration field represents an independently enforced security control.

| **Configuration** | **Status** |
| --- | --- |
| Role scope and registered resources | Evaluated by the governance engine. |
| Action constraints and cumulative invariants | Evaluated by the governance engine. |
| External analyzer verdicts | Evaluated as supplied verdicts. |
| Reversibility classifications | Included in governance evaluation and execution contracts; not automatic rollback. |
| Exception scope and validity | Applied by the runtime. |
| Evidence, persistence and telemetry settings | Applied by the product layer. |
| Agent and approver identity | Declared by the host; not authenticated by the harness. |
| Role parameter constraints | Passed to the underlying engine; their coverage requires separate evaluation. |

Inspect the configuration interpretation using:

~~~powershell
& $croa validate -w $workspace --explain
~~~

## 9. Manage governance configuration changes

Treat governance policies as controlled operational artifacts.

- Maintain meaningful policy and invariant-set version identifiers.
- Review changes before using them to govern operations.
- Validate configuration against representative permitted and refused requests.
- Protect policy files and evidence from unauthorized modifications.
- Preserve the evidence history when updating the runtime.

Do not remove evidence, reset trajectory state or reinitialize a workspace to accommodate a policy change.

See the [Recovery Guide](TROUBLESHOOTING-RECOVERY.md) for controlled recovery procedures.

**Next:** [API and CLI Reference](API-CLI-REFERENCE.md) — use the configured governance mechanisms from applications and automation workflows.
