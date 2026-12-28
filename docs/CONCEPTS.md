# Core Concepts

The CROA Runtime Harness separates agent reasoning from execution authority.

An AI agent may determine what it wants to do. Whether it is authorized to perform that action is evaluated against independently configured organizational boundaries.

This guide introduces the concepts behind runtime governance.

## 1. Actions

An action represents an operation that an agent or application proposes to perform.

For example, an analytical agent may request access to a customer database.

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

| **Field** | **Meaning** |
| --- | --- |
| subject\_id | The identity supplied by the host application. |
| action\_class | The type of operation being requested. |
| target | The resource or system affected by the operation. |
| trajectory\_id | The mission, session or sequence to which the action belongs. |
| params | The operation's relevant parameters. |

The host application is responsible for authenticating identities and ensuring that the request accurately represents the proposed operation.

## 2. Policies and invariants

A policy defines the operational boundaries within which agents may act.

It describes:

- Which agents are authorized to request particular action classes.
- Which resources are registered and accessible.
- Which constraints apply to actions and trajectories.
- Which exceptions may be explicitly authorized.

An **invariant** expresses a condition that must remain satisfied within the governed operational scope.

Examples include:

- An agent may only access registered resources.
- A single database request may not retrieve more than 1,000 records.
- An export may only target approved destinations.
- A mission may not authorize the export of more than 500 customer records.

In the Runtime Harness, invariants are defined in policy.json.

### Invariant evaluation

The Runtime Harness provides three evaluation mechanisms.

| **Type** | **Evaluation** | **Example** |
| --- | --- | --- |
| E1 | Direct evaluation of action parameters | Maximum number of records in a request. |
| E2 | Evaluation of accumulated trajectory state | Maximum total volume across a mission. |
| E3 | Evaluation using externally supplied analysis verdicts | Whether a generated query satisfies a semantic constraint. |

E3 consumes verdicts provided by an external analyzer. The Runtime Harness does not perform the semantic analysis itself.

## 3. Trajectories

A trajectory is a sequence of actions associated with an operational objective, mission or session.

Traditional authorization controls often evaluate operations individually. Trajectory governance additionally considers the cumulative consequences represented by a sequence of governed requests.

Consider the following invariant:

**A mission must not authorize the export of more than 500 customer records.**

| **Action** | **Requested** | **Proposed cumulative total** | **Decision** |
| --- | --- | --- | --- |
| Export 1 | 200 | 200 | PERMIT |
| Export 2 | 200 | 400 | PERMIT |
| Export 3 | 150 | 550 | DENY |

The third operation is refused because it would exceed the configured boundary.

The accumulated authorized total remains 400.

The Runtime Harness supports cumulative evaluation by trajectory or agent, including sums and distinct counts. Refused requests do not consume the configured limit.

Trajectory state can be reconstructed from persistent evidence when the runtime restarts.

When connected to external systems, the host must distinguish the runtime's recorded counts from effects that actually completed in those systems.

## 4. Governance decisions

Each submitted action is evaluated against the applicable policy, registered resources, invariants and trajectory state.

The runtime returns one of two operational decisions.

| **Decision** | **Meaning** |
| --- | --- |
| PERMIT | The action satisfies the applicable governance conditions and is admitted. |
| DENY | The action violates a condition, falls outside its authorized scope, or cannot be evaluated safely. |

An indeterminate evaluation results in a refusal.

A permit is not an independent confirmation that the requested business operation has been successfully performed.

## 5. Execution contracts

A permitted action is compiled into an execution contract, referred to as an ECC in CROA.

The contract binds execution authority to the corresponding action, subject and authorized operational scope.

The execution firewall validates the contract before admission, including its scope, validity and redemption state.

This separates the evaluation of a proposed action from the admission of the corresponding operation.

## 6. Controlled exceptions

Some organizational rules may allow explicitly governed exceptions.

For example, a policy authority may authorize a single export to a destination that would otherwise be refused.

The Runtime Harness supports authorizations that are:

- Bound to a specific request.
- Restricted to explicitly waivable invariants.
- Time-limited.
- Single-use.

An exception does not provide unrestricted authority and does not override cumulative limits.

The host application must establish who is authorized to grant exceptions. Approver identities supplied to the harness are recorded but are not authenticated by it.

## 7. Adapters and external execution

An adapter connects the governance engine to an application's native operations.

It has two responsibilities:

1. Translate the proposed operation into a structured governance request.
2. Perform the corresponding external operation only after a permit decision.

The adapter does not replace the policy authority or make its own governance decisions.

For effective execution governance, the deployment must ensure that agents cannot bypass the integration and access governed resources directly.

The Runtime Harness includes a local demonstration adapter. Other applications and orchestrators require integration through their own adapters.

See the [Integration Guide](INTEGRATION.md).

## 8. Evidence

The Runtime Harness maintains a persistent record of governance events.

Evidence can be used to:

- Inspect permit and deny decisions.
- Reconstruct an action's governance history.
- Examine execution contract and admission events.
- Recover recorded trajectory state.
- Verify log integrity.

Evidence records are hash-chained and authenticated using HMAC.

The strength of this integrity mechanism depends on protecting the evidence key, workspace and retained log. The default demonstration key is not suitable for establishing trusted evidence.

Because HMAC uses a shared secret, it is not equivalent to an independently verifiable digital signature.

## 9. Workspaces

A workspace is an isolated directory containing the files and state required by the runtime.

It separates the governance configuration and evidence from the installation of the software itself.

This allows applications to maintain distinct policy configurations and evidence records across evaluation environments.

The current implementation supports one writing process per workspace.

## 10. From architecture to implementation

The CROA framework defines the architectural principles and normative governance mechanisms.

The Runtime Harness provides practical access to these mechanisms through configurable policies, a Python interface, adapters and a command-line interface.

The responsibilities of the C1–C7 components and their implementation in the Runtime Harness are described in the [Architecture Guide](ARCHITECTURE.md).

**Next:** [Configuration Guide](CONFIGURATION.md) — translate organizational boundaries into executable governance policies.
