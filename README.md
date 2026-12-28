# CROA Runtime Harness

**Runtime governance for AI agent execution.**

The CROA Runtime Harness enables applications to evaluate proposed agent actions against organizational policies and invariants before execution.

Rather than governing how AI agents reason, it governs what they are authorized to do within a defined operational boundary.

Built on the Constrained Reachability Orchestration Architecture (CROA), the Runtime Harness provides an orchestration-independent governance engine, configurable execution constraints and structured decision evidence.

**Documentation Preview — the software is experimental and intended for supervised evaluation and experimentation.**

> **Documentation Preview.** This repository contains the documentation of CROA Runtime Harness. The Runtime Harness source code is intended to be published under the Apache License 2.0 but is not yet publicly available in this documentation repository; neither are the Python wheel and the standalone installer. Installation steps and command examples describe a future experimental pre-release and cannot yet be carried out.

## Why CROA Runtime Harness?

AI agents can perform actions that are individually authorized while collectively exceeding organizational boundaries.

Consider an agent authorized to export customer records. Each individual export may be permitted, but a sequence of exports could exceed the organization's limit of 500 records per mission.

The Runtime Harness can evaluate both individual requests and cumulative limits across an agent's trajectory.

This enables organizations to define execution boundaries explicitly, evaluate actions against those boundaries and retain evidence of governance decisions.

## Key capabilities

| **Capability** | **Description** |
| --- | --- |
| Runtime decision-making | Evaluate proposed actions and return permit or deny decisions. |
| Configurable invariants | Define permitted operations, resources and parameter constraints through policy configuration. |
| Trajectory governance | Evaluate cumulative limits across sequences of actions. |
| Controlled exceptions | Issue time-bound, single-use authorizations for explicitly waivable invariants. |
| Execution contracts | Bind permitted actions to execution contracts and check their validity before admission. |
| Decision evidence | Maintain a persistent, hash-chained record authenticated using HMAC. |
| Host integration | Connect applications and agent orchestrators through Python adapters or the command-line interface. |

## How it works

~~~text
AI Agent / Host Application
            |
     Proposed action
            |
         Adapter
            |
  CROA Runtime Harness
            |
    Policy evaluation
    Trajectory checks
    Execution contract
    Admission decision
            |
       Permit / Deny
         /       \
    Permit       Deny
       |           |
 Adapter applies   Block
 authorized action

 Governance decisions → Evidence log
~~~

The application submits a structured action request identifying the subject, operation, target and relevant parameters.

The harness evaluates that request against the configured policy and trajectory state. The adapter may perform the external operation only after a permit decision.

The harness does not require a specific AI model or orchestrator. Integration takes place at the level of proposed actions.

## Getting started

The Runtime Harness is built as a Python package with no third-party runtime dependencies. The package is not yet publicly available.

Once published, it is installed in a dedicated Python virtual environment, following the [Installation Guide](docs/INSTALLATION.md).

The commands below illustrate the intended workflow. With the package installed, create a demonstration workspace:

~~~powershell
croa init C:\acme --organization acme
croa validate -w C:\acme
~~~

Submit an action permitted by the example policy:

~~~powershell
croa submit -w C:\acme --subject agent-analyst --action-class data.read --target customer-db --param rows=10
~~~

Submit a request that exceeds the example policy:

~~~powershell
croa submit -w C:\acme --subject agent-analyst --action-class data.read --target customer-db --param rows=5000
~~~

Inspect and verify the resulting evidence:

~~~powershell
croa evidence list -w C:\acme --last 10
croa evidence verify -w C:\acme
~~~

These examples exercise the governance mechanism using demonstration resources. Use the [Quick Start](docs/QUICKSTART.md) to explore the complete workflow.

## Documentation

| **Guide** | **Purpose** |
| --- | --- |
| [Quick Start](docs/QUICKSTART.md) | Run your first governed action. |
| [Core Concepts](docs/CONCEPTS.md) | Understand invariants, trajectories, authorizations and evidence. |
| [Architecture](docs/ARCHITECTURE.md) | Explore the C1–C7 governance components and their responsibilities. |
| [Installation](docs/INSTALLATION.md) | Install and configure the Python package. |
| [Configuration](docs/CONFIGURATION.md) | Define agents, resources, policies and execution constraints. |
| [Integration](docs/INTEGRATION.md) | Connect your application or orchestrator. |
| [API and CLI Reference](docs/API-CLI-REFERENCE.md) | Explore the Python interface, commands and decision codes. |
| [Troubleshooting and Recovery](docs/TROUBLESHOOTING-RECOVERY.md) | Diagnose issues and recover a workspace safely. |
| [Security and Limitations](docs/SECURITY-AND-LIMITATIONS.md) | Understand the trust model and deployment responsibilities. |
| [Evaluation and Evidence](docs/EVALUATION.md) | Review experimental results, methodology and evaluation scope. |

## Evaluation and maturity

The experimental evaluation of version 0.3.0rc4.post1 included Python package lifecycle checks, functional tests and a decision benchmark in a supervised Windows 11 Sandbox environment with CPython 3.14.11.

The evaluation methodology, results, tested configurations and remaining limitations are documented in [Evaluation and Evidence](docs/EVALUATION.md).

The Runtime Harness declares compatibility with Python 3.8 and later. Compatibility beyond the tested configurations has not yet been established.

## Deployment considerations

The Runtime Harness governs actions submitted through its integration interface.

The host application remains responsible for authenticating identities, preventing direct access to governed resources, protecting evidence keys and reconciling actual execution outcomes.

The current implementation uses one writing process per workspace. The demonstration key is intended for experimentation only and must be replaced with a protected deployment-specific key before meaningful evaluation of evidence integrity.

See [Security and Limitations](docs/SECURITY-AND-LIMITATIONS.md) for the complete trust model.

## Relationship to the CROA framework

CROA — Constrained Reachability Orchestration Architecture — is a vendor-neutral architecture framework for governing agentic execution.

The Runtime Harness targets CROA specification v1.0.1 and represents one implementation of the architecture. Its conformance has not yet been assessed.

The framework can be implemented independently of this software.

- [CROA Framework and Specification](https://zenodo.org/records/22310276)
- [CROA Reference Harness](https://github.com/CROA-Project/croa-reference-harness)
- [CROA Project Website](https://croaframework.org)

The Runtime Harness builds on the CROA Reference Harness and its contributors' work. Component origins, versions and licensing information are documented in [Licensing](LICENSING.md).

## Feedback and contributions

Questions, reproducible issues and integration feedback are welcome through [GitHub Issues](https://github.com/CROA-Project/croa-runtime-harness/issues).

## License

- Documentation (the content of this repository): Creative Commons Attribution 4.0 International.
- Source code (not yet published in this repository): intended for publication under the Apache License 2.0.

See [Licensing](LICENSING.md) for copyright, attribution and bundled component information, and [About this repository](DOCUMENTATION-PREVIEW.md) for what is and is not yet published here.

**CROA Project** — Open architecture for governed agentic execution.
