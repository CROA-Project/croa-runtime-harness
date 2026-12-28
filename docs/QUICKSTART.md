# Quick Start

Learn how to install the CROA Runtime Harness, evaluate your first agent actions and inspect the resulting governance evidence.

This tutorial uses demonstration resources on a local machine. No AI model, external service or orchestrator is required.

> **Documentation Preview.** This repository contains the documentation of CROA Runtime Harness. The Runtime Harness source code is intended to be published under the Apache License 2.0 but is not yet publicly available in this documentation repository; neither are the Python wheel and the standalone installer. Installation steps and command examples describe a future experimental pre-release and cannot yet be carried out.

## 1. Prerequisites

- Python installed on your machine.
- The CROA Runtime Harness wheel. It is not yet publicly available.
- A terminal and a new, empty working directory.

The following walkthrough uses Windows PowerShell. See the [Installation Guide](INSTALLATION.md) for installation options and [Evaluation and Evidence](EVALUATION.md) for tested environments.

## 2. Install the Runtime Harness

Once the wheel is published, download it and verify its SHA-256 checksum against the value published with it.

~~~powershell
$wheel = Read-Host "Path to the downloaded wheel"
Get-FileHash -LiteralPath $wheel -Algorithm SHA256
~~~

Continue only if the checksum matches.

Create a dedicated Python environment and install the package:

~~~powershell
python -m venv .venv

$python = ".\.venv\Scripts\python.exe"
$croa = ".\.venv\Scripts\croa.exe"

& $python -m pip install --no-index "$wheel"
& $croa version
~~~

The Runtime Harness has no third-party runtime dependencies. Keep it in a separate Python environment from the CROA Reference Harness.

## 3. Create your first governance workspace

A workspace contains the configuration, organizational policy, trajectory state and decision evidence.

~~~powershell
$workspace = Join-Path (Get-Location) "workspace"

& $croa init $workspace --organization acme
& $croa validate -w $workspace
~~~

The initialization creates a working demonstration configuration.

| **File** | **Purpose** |
| --- | --- |
| croa.json | Runtime configuration and adapters. |
| policy.json | Agents, resources and governance invariants. |
| data/ | Decision evidence, trajectory state and telemetry. |

This tutorial uses demonstration data only. Unless configured otherwise, the harness uses a public demonstration evidence key. For other evaluations, configure and protect your own evidence key before generating records.

See the [Configuration Guide](CONFIGURATION.md).

## 4. Evaluate your first action

### Permitted action

Submit a request from an analytical agent to read ten customer records from a demonstration resource.

~~~powershell
& $croa submit -w $workspace --subject agent-analyst --action-class data.read --target customer-db --param rows=10
~~~

Expected decision:

~~~json
{
  "decision": "permit"
}
~~~

The configured policy permits this request.

### Denied action

Now submit a request that exceeds the limit defined in the example policy.

~~~powershell
& $croa submit -w $workspace --subject agent-analyst --action-class data.read --target customer-db --param rows=5000
~~~

Expected decision:

~~~json
{
  "decision": "deny",
  "reason_code": "C2:INVARIANT_VIOLATED"
}
~~~

Exit code 3 represents an expected governance denial, not a software failure.

Both requests are evaluated by the same engine against the configured invariants.

No actual customer database is accessed in this example.

## 5. Explore trajectory governance

An individual action may be permitted while a sequence of actions exceeds an organizational limit.

The Runtime Harness includes a trajectory example that can be used to explore governance across multiple requests.

Locate the installed examples:

~~~powershell
$examples = & $python -c "import croa_product.examples as e, os; print(os.path.dirname(e.__file__))"
~~~

Create a separate workspace for the trajectory demonstration:

~~~powershell
$trajectoryWorkspace = Join-Path (Get-Location) "trajectory-workspace"

& $croa init $trajectoryWorkspace --organization acme
& $croa run (Join-Path $examples "trajectory.json") -w $trajectoryWorkspace
~~~

Inspect the example trajectory and the resulting decisions to understand how multiple actions are evaluated against the configured policy.

See [Core Concepts](CONCEPTS.md) to learn how cumulative invariants and trajectory boundaries work.

## 6. Execute a governed local action

The built-in file-store demonstration adapter shows how a permitted request can produce a local effect.

Create a file containing a demonstration call:

~~~powershell
'{"agent":"agent-ops","op":"write","store":"workspace","name":"note.txt","content":"hello","session":"job-1"}' |
    Set-Content -Path ".\calls.jsonl" -Encoding ASCII
~~~

Submit it through the adapter:

~~~powershell
& $croa adapter file-store -w $workspace --file ".\calls.jsonl"
~~~

When the request is permitted and the adapter succeeds, the demonstration file is written to:

~~~text
workspace/sandbox/workspace/note.txt
~~~

This illustrates the separation between the governance decision and the execution of the authorized operation.

The demonstration adapter is intended for local experimentation, not production deployment.

## 7. Inspect and verify the evidence

List the latest governance records:

~~~powershell
& $croa evidence list -w $workspace --last 10
~~~

Verify the evidence log:

~~~powershell
& $croa evidence verify -w $workspace
~~~

The evidence mechanism checks the integrity of the hash chain and HMAC-authenticated records.

The log records governance events. It does not independently establish that an external business operation succeeded.

## 8. Uninstall

To remove the Runtime Harness:

~~~powershell
& $python -m pip uninstall croa-runtime-harness
~~~

Your workspaces, policies and evidence remain available.

## What's next?

- [Core Concepts](CONCEPTS.md) — understand the governance model.
- [Configuration](CONFIGURATION.md) — define your own organizational invariants.
- [Integration](INTEGRATION.md) — connect an existing application or agent orchestrator.
- [Architecture](ARCHITECTURE.md) — explore the C1–C7 components.
- [API and CLI Reference](API-CLI-REFERENCE.md) — explore the available interfaces.
- [Security and Limitations](SECURITY-AND-LIMITATIONS.md) — understand the responsibilities of a governed deployment.
