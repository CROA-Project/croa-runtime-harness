# Installation &amp; Lifecycle Guide

> **Documentation Preview.** This repository contains the documentation of CROA Runtime Harness. The Runtime Harness source code is intended to be published under the Apache License 2.0 but is not yet publicly available in this documentation repository; neither are the Python wheel and the standalone installer. Installation steps and command examples describe a future experimental pre-release and cannot yet be carried out.

## 1. Requirements

CROA Runtime Harness is a lightweight Python implementation of governed agent execution.

- Python 3.8 or later.
- No third-party runtime dependencies.
- No administrator privileges required.
- No external service required by the governance engine.
- No network connection required when installing from a local wheel.

The experimental qualification was conducted on Windows 11 with CPython 3.14.11. Other operating systems and Python versions have not been qualified.

## 2. Choose an installation method

| **Method** | **Recommended use** |
| --- | --- |
| Python package (pip) | Application integration, development and experimentation |
| Standalone installer | Dedicated installation with side-by-side versions and version management |

The pip distribution is the recommended starting point.

## 3. Install with pip

No wheel is publicly available yet. Once it is published, download it from the official GitHub release and compare its SHA-256 checksum with the checksum published alongside it.

Create a dedicated Python virtual environment.

### Windows — PowerShell

~~~powershell
python -m venv .venv

$python = ".\.venv\Scripts\python.exe"
$croa = ".\.venv\Scripts\croa.exe"

$wheel = Read-Host "Path to the downloaded wheel"

Get-FileHash -LiteralPath $wheel -Algorithm SHA256
~~~

Once the checksum has been verified:

~~~powershell
& $python -m pip install --no-index "$wheel"
& $croa version
~~~

### Linux and macOS

The corresponding installation procedure for POSIX systems is:

~~~bash
python3 -m venv .venv

.venv/bin/python -m pip install --no-index /path/to/package.whl

.venv/bin/croa version
~~~

These POSIX instructions are provided for portability guidance. Qualification on these platforms is pending.

### Environment isolation

The historical CROA Reference Harness and CROA Runtime Harness expose overlapping Python modules and command names.

Do not install both distributions in the same Python environment. Use separate virtual environments.

## 4. Initialize a workspace

A workspace holds your organization's governance configuration, policies, state and evidence.

It is independent of the installed software.

~~~powershell
& $croa init C:\workspaces\acme --organization acme

& $croa validate -w C:\workspaces\acme
~~~

Keeping workspaces separate from the software installation allows the package to be replaced or removed without removing governance data.

See the Quick Start and Configuration Guide for the next steps.

## 5. Standalone installation

The source distribution also provides a standalone installer.

From the extracted source package:

~~~powershell
python install.py install --prefix C:\croa
~~~

The installer verifies the source manifest, copies the software into a version-specific directory, verifies the installed files and activates the installed version.

### Installation structure

| **Location** | **Purpose** |
| --- | --- |
| versions/ | Installed software versions |
| ACTIVE | Currently selected version |
| PREVIOUS | Previous version available for rollback |
| bin/ | Command launchers |
| INSTALL-LOG.jsonl | Installation operation history |

Check the installation:

~~~powershell
python install.py verify --prefix C:\croa
python install.py status --prefix C:\croa
C:\croa\bin\croa.cmd version
~~~

The standalone installer is not included in the pip wheel. Its installation management commands do not apply to pip environments.

## 6. Upgrade preparation

Before changing software versions:

1. Consult the release notes for compatibility changes.
2. Prevent new actions from being submitted.
3. Allow in-flight operations to finish and close active runtime instances.
4. Verify the workspace evidence.
5. Preserve the workspace, its configuration, recovery history and evidence.
6. Ensure the corresponding evidence authentication key remains available.
7. Retain the currently installed software version or its installation artifact.

For example:

~~~powershell
croa stop -w C:\workspaces\acme --reason "upgrade"

croa evidence diagnose -w C:\workspaces\acme

croa evidence verify -w C:\workspaces\acme
~~~

Do not proceed if the workspace reports an unresolved recovery or evidence integrity problem.

## 7. Upgrade with pip

Install the new, verified wheel in a dedicated environment.

~~~powershell
& $python -m pip install --no-index "$newWheel"
~~~

Confirm the installed version before reconnecting the application to its workspace.

~~~powershell
& $croa version
~~~

Keep the previous wheel or environment available until compatibility with the new version has been established.

## 8. Upgrade with the standalone installer

From the new source package:

~~~powershell
python install.py upgrade --prefix C:\croa
~~~

The installer verifies the new version before selecting it as active. The previous version is retained for rollback.

Installing a new software version does not reset or migrate the workspace automatically.

## 9. Validate after an upgrade

Before resuming governed operations:

- Confirm the expected software version.
- Inspect the workspace recovery state.
- Verify evidence integrity.
- Confirm compatibility with the existing configuration and policies.
- Validate the integration against the new version.

Only resume operations once these checks are satisfactory.

Existing trajectory state and cumulative policy limits must not be reset merely because the software has been upgraded.

## 10. Rollback

A rollback restores a previous software version. It does not reverse business operations or remove evidence generated by a newer version.

### Python package

Reinstall the previously verified wheel in the dedicated environment, or return to the preserved previous environment.

### Standalone installer

~~~powershell
python install.py rollback --prefix C:\croa
~~~

The installer verifies the previous installation and switches the active version.

### Compatibility considerations

A previous software version may not understand newer configuration, evidence or recovery formats.

In particular, earlier release candidates do not enforce all the recovery-history protections introduced in subsequent versions.

Do not use rollback to bypass a workspace refusal or an unresolved recovery condition.

Validate the workspace with the intended version before resuming execution.

## 11. Uninstallation

### Python package

~~~powershell
& $python -m pip uninstall croa-runtime-harness
~~~

### Standalone installation

~~~powershell
python install.py uninstall --prefix C:\croa
~~~

Both methods remove the installed software independently of the workspace.

Your workspace, policies, configuration and governance evidence remain in place.

## 12. Evidence retention

Software removal must not be confused with evidence deletion.

Before decommissioning a workspace, establish which information must be retained for operational, governance or audit purposes.

Preserve, as appropriate:

- Governance policies and configuration.
- Decision evidence.
- Evidence markers and recovery history.
- Software version identification.
- Evidence authentication keys, stored securely.
- The corresponding software installation artifact.

Retaining the software version and the authentication key supports subsequent evidence verification.

## 13. Qualification scope

The experimental evaluation of version 0.3.0rc4.post1 demonstrated installation, use, uninstallation and reinstallation through pip in a controlled Windows environment.

This does not establish universal platform compatibility, uninterrupted upgrades, compatibility across all software versions or production deployment readiness.

Consult the Evaluation Guide for the scope of the available evidence.

## Further reading

- Quick Start
- Configuration Guide
- Integration Guide
- API &amp; CLI Reference
- Troubleshooting &amp; Recovery
- Security &amp; Limitations
- Evaluation Guide
