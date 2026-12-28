# Architecture Guide

The CROA Runtime Harness provides an orchestration-independent implementation of runtime governance mechanisms defined by the Constrained Reachability Orchestration Architecture.

This guide describes the software architecture, the responsibilities of the C1–C7 components and the integration boundary between the governance engine and external systems.

For normative architectural definitions, refer to the [CROA Framework and Specification](https://github.com/CROA-Project/CROA).

## 1. Architecture overview

The Runtime Harness separates three responsibilities:

- **Agent reasoning:** determining which action to propose.
- **Governance:** determining whether the action falls within the configured operational boundaries.
- **Execution:** performing the authorized operation in the target system.

~~~text
              AI Agent / Host
                     |
             Proposed operation
                     |
                  Adapter
                     |
          CROA Runtime Harness
                     |
              Agent Surface
                     |
              C3 Path Resolver
                     |
         C2 Execution Governor
             /             \
       C1 Policy        C4 Invariant
       Authority           Monitor
                     |
             Policy decision
                     |
             C7 Contract Compiler
                     |
             C6 Execution Firewall
                     |
              Admission result
                /         \
            Permit        Deny
               |             |
           Adapter         Block
               |
         Governed system

    C5 Audit Store records governance events
    throughout the governed action lifecycle.
~~~

The application integrates the Runtime Harness through a structured Python interface, command-line commands or an adapter.

The actual external operation is performed by the adapter after a permit result.

## 2. Software architecture

The Runtime Harness is organized into three software layers.

| **Layer** | **Package** | **Responsibility** |
| --- | --- | --- |
| Product and integration layer | croa\_product | Workspace management, configuration, CLI, adapter loading and host integration. |
| Runtime engine | croa\_runtime | Coordinates action evaluation, execution contracts, admission and evidence. |
| Reference governance components | mrh | Provides the underlying mechanisms used by the runtime. |

The runtime engine assembles the governance components using the organization's configuration and policy.

This separation allows applications to integrate the governance mechanism without modifying the engine for each new type of external system.

## 3. Governance components

| **Component** | **Architectural responsibility** | **Implementation component** |
| --- | --- | --- |
| C1 — Policy Authority | Maintains registered invariants, policy versions and controlled exception authorizations. | PolicyAuthority |
| C2 — Execution Governor | Evaluates proposed actions against applicable invariants and trajectory state. | ExecutionGovernor |
| C3 — Path Resolver | Resolves the proposed target against the registered context. | PathResolver |
| C4 — Invariant Monitor | Maintains trajectory state, evaluates cumulative constraints and produces threshold alerts. | InvariantMonitor |
| C5 — Audit Store | Records governance decisions and associated events in a persistent evidence log. | AuditStore |
| C6 — Execution Firewall | Validates and redeems execution contracts at admission. | ExecutionFirewall |
| C7 — Contract Compiler | Compiles execution contracts from permitted actions. | ContractCompiler |

The Runtime Harness also uses an **Agent Surface** to evaluate the agent's declared action and resource scope before the other governance components are invoked.

### C1 — Policy Authority

C1 provides the policy information used during governance evaluation.

It maintains the registered invariants, policy and invariant-set versions, and reversibility classifications.

It also supports explicitly configured, single-use exception authorizations.

### C2 — Execution Governor

C2 evaluates the proposed operation against the relevant policy.

It combines individual action checks with trajectory constraints and externally supplied analysis verdicts.

A policy permit is an intermediate decision. The corresponding execution contract must still pass admission checks.

### C3 — Path Resolver

C3 checks that the target of an action belongs to the registered operational context.

Actions directed at unregistered resources are refused.

In the Runtime Harness, resource registration is configuration-based. C3 does not independently discover or authenticate external systems.

### C4 — Invariant Monitor

C4 manages the state associated with a trajectory or agent.

It supports cumulative constraints, such as a maximum number of authorized records, and threshold alerts.

Its trajectory state represents the governed runtime's internal observations. These observations must not be interpreted as independent confirmation of completed effects in an external business system.

### C5 — Audit Store

C5 records governance decisions, execution contract events and related lifecycle information.

The evidence mechanism includes:

- Hash-chained records authenticated using HMAC.
- Persistent write-ahead logging.
- Evidence verification before an existing workspace is opened.
- Reconstruction of trajectory state and spent authorizations.

The product layer also maintains a marker used to detect truncation relative to the last clean close.

Evidence integrity depends on the protection of the key, log and workspace.

### C6 — Execution Firewall

C6 is responsible for admitting execution contracts.

It checks their validity, expiry, scope and redemption state, including the binding between the presented operation and the authorized subject.

The runtime uses a local enforcement instance. Establishing an external deployment boundary remains the responsibility of the integrating organization.

### C7 — Contract Compiler

C7 compiles an execution contract from a permitted action.

The contract binds execution authority to the corresponding request and applicable authorization conditions.

Compilation alone does not admit the operation. Admission remains the responsibility of C6.

## 4. Governed action lifecycle

A request passes through successive governance stages.

| **Stage** | **Responsibility** |
| --- | --- |
| 1. Admission scope | The Agent Surface checks the declared subject's permitted action classes and resources. |
| 2. Context resolution | C3 resolves the target against registered resources. |
| 3. Policy evaluation | C2 evaluates applicable invariants using C1 and C4. |
| 4. Trajectory observation | C4 observes the policy-permitted action and updates its internal state as applicable. |
| 5. Contract compilation | C7 compiles the execution contract and checks applicable authorization conditions. |
| 6. Contract admission | C6 validates and redeems the contract. |
| 7. External execution | The adapter performs the external operation only after a permit result. |

C5 records governance events throughout the internal lifecycle.

A failed governance check or an indeterminate evaluation results in a refusal.

## 5. Governance and external effects

The underlying reference components include a mock governed system used by the runtime's internal execution path.

Consequently, internal execution events such as EXECUTION\_COMPLETED and EFFECT\_ATTESTED must be interpreted within that context.

When an adapter connects the runtime to a real application, the adapter is responsible for performing the authorized external operation and reporting its outcome.

If the external operation fails after a permit, the authorization decision remains part of the governance record.

Applications must reconcile business execution outcomes separately.

## 6. Deployment and trust boundaries

A governed deployment must ensure that the Runtime Harness is positioned in the execution path of the operations it is intended to govern.

| **Responsibility** | **Runtime Harness** | **Integrating application** |
| --- | --- | --- |
| Policy and invariant evaluation | Yes | Defines the applicable policy. |
| Trajectory governance | Yes | Provides the relevant operational context. |
| Execution contract admission | Yes | Routes governed operations through the integration. |
| Agent identity authentication | No | Establishes and validates identities. |
| External resource authentication | No | Protects access to target systems. |
| Prevention of direct access to resources | Deployment-dependent | Establishes the enforcement boundary. |
| External business operation | No | Performed by the adapter or host. |
| Governance evidence | Yes | Protects the evidence key, workspace and retained records. |

An agent with a direct route to a resource outside the governed integration is outside the runtime's effective execution boundary.

## 7. Persistence and operating model

Each workspace contains its own policy, configuration and persistent governance state.

The current implementation supports:

- A local evidence store.
- One writing process per workspace.
- Reconstruction of trajectory state from evidence.
- Verification of existing records when opening a workspace.
- Configurable telemetry.

Telemetry provides operational measurements and is distinct from governance evidence.

## 8. Implementation scope

The bundled reference components contain additional demonstration mechanisms that are not exposed through the current Runtime Harness interfaces.

These include governed delegation, multiple enforcement instances sharing a redemption authority, and log replication.

The current implementation does not include a semantic analyzer or establish a deployment-grade network enforcement boundary.

Distributed governance, cross-host atomicity and complete specification conformance require separate evaluation.

See [Security and Limitations](SECURITY-AND-LIMITATIONS.md) and [Evaluation and Evidence](EVALUATION.md) for the applicable operating boundaries and experimental results.

**Next:** [Integration Guide](INTEGRATION.md) — connect the governance engine to your application or orchestrator.
