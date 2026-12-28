# Security &amp; Limitations

## 1. Security model

CROA Runtime Harness implements a governance layer between proposed agent actions and their execution.

Its purpose is to evaluate whether a proposed action is admissible under registered organizational policies and trajectory constraints before execution is authorized.

The governance model separates three responsibilities:

- **The agent** proposes an action.
- **The governance engine** determines whether the action is admissible.
- **The execution environment** enforces the decision and performs authorized operations.

This separation allows governance decisions to remain independent of the agent's reasoning process.

## 2. Governance capabilities

| **Capability** | **Scope** |
| --- | --- |
| Action authorization | Evaluate proposed actions against configured policies and invariants. |
| Subject and resource boundaries | Evaluate declared identities, action classes and registered resources. |
| Trajectory governance | Apply cumulative constraints across actions within a trajectory. |
| Context resolution | Evaluate actions using registered execution context. |
| Controlled exceptions | Apply explicitly configured exceptions through single-use authorizations. |
| Evidence integrity | Maintain hash-chained, HMAC-authenticated decision records. |
| Operational suspension | Prevent new governed actions when a workspace is stopped. |
| Recovery controls | Refuse workspaces with unresolved evidence integrity or recovery problems. |

These mechanisms operate within the modeled action space and the configured governance boundaries.

Their effectiveness depends on the accuracy of the policy, the quality of the supplied context and the integrity of the surrounding execution environment.

## 3. Enforcement boundary

The Harness governs actions that are submitted to it.

For governance to be effective, an agent must not be able to perform the same operation through an uncontrolled alternative path.

The intended integration model is:

~~~text
Agent
  │
  ▼
Proposed action
  │
  ▼
CROA Runtime Harness
  │
  ├── Deny / Indeterminate → No authorized execution
  │
  └── Permit
        │
        ▼
   Controlled adapter
        │
        ▼
   Target system
~~~

The deployment is responsible for ensuring that agents cannot bypass the enforcement point.

This may require network isolation, credential restrictions, execution controls, API gateways or other infrastructure-level security mechanisms.

The framework's P4 containment property is a deployment-level property. It is not established by installing the Runtime Harness alone and has not been validated by the experimental release qualification.

## 4. Identity and authority

The current implementation evaluates declared subject identifiers, roles and approver information.

It does not independently authenticate the identity of an agent or a human approver.

Consequently:

- Subject identifiers must be sourced from a trusted identity mechanism.
- Roles must be assigned through an authorized administrative process.
- Approval authority must be controlled by the host environment.
- Agents must not be allowed to modify their own governance boundaries.

Enterprise deployments should integrate the Harness with their existing identity and access management mechanisms.

## 5. Policy integrity

The governance engine evaluates the policies and invariants supplied to it.

It does not determine whether an organization's policies are sufficient, legally appropriate or representative of every possible business risk.

An incorrectly defined invariant can authorize an undesirable action even when the governance engine evaluates it correctly.

Organizations remain responsible for:

- Defining the permitted action space.
- Registering relevant resources.
- Establishing meaningful cumulative limits.
- Controlling exceptions.
- Protecting governance configuration from unauthorized modification.

Externally supplied context and semantic verdicts must also come from trusted sources.

## 6. Authorizations and exceptions

The Runtime Harness provides controlled, single-use authorization mechanisms for configured exceptions.

An authorization is bound to the corresponding action and applicable governance conditions.

It is not a general-purpose elevated privilege or unrestricted permission to execute other actions.

The issuance of an authorization must remain under the control of the designated policy authority.

Exactly-once admission under concurrent presentation is not independently established for this product release.

## 7. Evidence authentication and integrity

Governance decisions are recorded in a hash-chained evidence log.

The current implementation uses HMAC-SHA256 with a symmetric key to authenticate evidence records and authorization artifacts.

HMAC authentication is distinct from an asymmetric digital signature:

- A party holding the relevant symmetric key can both generate and verify authenticated records.
- HMAC does not, by itself, establish third-party non-repudiation.
- The historical algorithm identifier HMAC-SHA256-demo remains present in the bundled reference implementation, including when a custom key is configured.

The default demonstration key is publicly known.

It must not be used where evidence authenticity against an intentional adversary is required.

A custom key should be provisioned and protected before generating evidence for security-sensitive experiments.

## 8. Evidence storage and trust

The evidence chain and its associated marker support detection of:

- Modified records.
- Missing intermediate records.
- Incomplete records.
- Evidence truncation relative to the retained marker.
- Invalid or unresolved recovery states.

The log, marker and recovery history are stored locally within the workspace.

A party with sufficient write access could replace these elements consistently without the runtime detecting the replacement.

The recovery history is itself a local, unsigned record.

The current implementation does not provide external evidence anchoring or authenticated recovery-operator identities.

Deployments requiring stronger evidence protection should establish independently protected integrity references, restricted storage access and appropriate evidence retention procedures.

## 9. Authorization versus execution

The governance engine evaluates whether an action is authorized.

The connected adapter is responsible for carrying out the corresponding external operation after a permit.

The engine's internal execution path does not, by itself, establish that a real business-system operation has completed successfully.

A permitted action may subsequently encounter:

- An unavailable target system.
- A rejected API request.
- A failed external operation.
- A change in the target system's state.

The authorization decision and the actual execution outcome must remain distinct.

This release does not establish distributed transaction atomicity, commit-time freshness across external systems or control over every downstream effect.

## 10. Concurrency and scalability

The current product is designed around one writing process per workspace.

| **Area** | **Current scope** |
| --- | --- |
| Workspace access | Writer serialization through a workspace lock. |
| Persistent runtime | Supported through the Python interface. |
| Evidence verification | The complete existing evidence log is loaded and verified when the runtime opens. |
| Evidence memory usage | A persistent runtime retains its evidence log in memory. |
| Log rotation | Not currently provided. |
| Distributed execution | No cross-host atomicity guarantee. |
| Multiple enforcement instances | Not exposed through the current product interfaces. |
| Distributed evidence replication | Not exposed through the current product interfaces. |

Performance depends on the workload, workspace history and deployment environment.

Production throughput, distributed scalability and end-to-end execution latency require separate evaluation.

A new workspace must not be used simply to reset an active trajectory's governance constraints or discard its accumulated evidence.

## 11. Relationship to the CROA framework

CROA Runtime Harness is an implementation targeting CROA specification v1.0.1.

The framework and the software have separate versioning and development lifecycles.

The current implementation exposes the C1–C7 governance architecture. Some additional mechanisms present in the bundled Reference Harness, including delegation and distributed enforcement features, are not exposed through the product interfaces.

Full specification conformance has not been assessed.

The bundled Reference Harness's original conformance-oriented tests, concurrency tests and P4 benchmark have not been executed against this product release.

Installing or using CROA Runtime Harness does not, by itself, establish CROA conformance.

## 12. Qualification scope

The experimental qualification of version 0.3.0rc4.post1 was conducted in the following environment:

- Windows 11 Sandbox.
- CPython 3.14.11.
- Offline execution.
- Installation from a local Python package.
- Supervised experimentation.

Python 3.8 and later are declared compatible, but other Python versions and operating systems have not been qualified.

This qualification does not establish:

- Production readiness.
- Security certification.
- Full CROA specification conformance.
- Compatibility with every orchestration platform.
- Distributed enforcement guarantees.
- Production-scale performance.

Detailed results and evaluation conditions are provided in the Evaluation Guide.

## 13. Deployment responsibilities

| **Responsibility** | **Runtime Harness** | **Integrating environment** |
| --- | --- | --- |
| Governance decision | Provides | Submits accurate action information |
| Invariant evaluation | Provides | Defines and protects policies |
| Cumulative trajectory controls | Provides within the workspace | Maintains correct trajectory boundaries |
| Controlled authorization artifacts | Provides | Authenticates and controls approvers |
| Evidence integrity | Provides within its trust model | Protects keys and evidence storage |
| Agent authentication | Not provided | Provides |
| Network and execution containment | Not provided | Provides |
| External business-system operations | Adapter interface | Implements and controls execution |
| Operational monitoring | Governance records and diagnostics | Provides broader monitoring and incident management |
| External evidence anchoring | Not provided | Provides where required |

## 14. Release maturity

CROA Runtime Harness is experimental software intended for supervised evaluation, development and integration experiments. It is not yet publicly distributed.

Its interfaces and data formats may evolve between releases.

It is not intended to serve as the sole security control protecting a production system.

## 15. Reporting security concerns

Security concerns should be communicated through the appropriate project reporting channel.

Avoid publishing sensitive configuration, credentials, authentication keys or exploitable details in public issues.

General questions and non-sensitive anomalies can be reported through GitHub Issues.
