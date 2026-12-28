# Evaluation &amp; Evidence

## 1. Evaluation objectives

The evaluation programme for CROA Runtime Harness examines the implementation's ability to:

- Evaluate agent actions against configured governance policies.
- Enforce cumulative constraints across execution trajectories.
- Refuse actions outside the authorized perimeter.
- Apply controlled authorization mechanisms.
- Generate and verify governance evidence.
- Preserve workspace state across software installation and lifecycle operations.
- Integrate with applications through its command-line and Python interfaces.

The evaluation of the software is distinct from assessment of conformance to the CROA framework.

## 2. Experimental environment

The experimental qualification conducted on 23 December 2026 used the following environment.

| **Parameter** | **Configuration** |
| --- | --- |
| Product version | 0.3.0rc4.post1 |
| Reference candidate | 0.3.0rc4 |
| Governance engine | 0.2.2 |
| Operating system | Windows 11 |
| Python | CPython 3.14.11 |
| Execution environment | Windows Sandbox |
| Installation method | Local Python wheel |
| Network configuration | Offline |
| Evaluation mode | Supervised experimental session |

The results describe the software and environment actually evaluated.

## 3. Evaluation results

| **Evaluation area** | **Observed result** |
| --- | --- |
| RC4 Python package lifecycle | Pass |
| Post1 Python package lifecycle | Pass |
| Applicable functional tests on post1 | 58 passed |
| Mixed installation-path test | Reached standalone installer boundary |
| Standalone-installer-specific tests | 5 outside the pip evaluation |
| Decision benchmark | 24,000 expected outcomes matched |
| Evidence integrity | Verified against session manifests |

These findings establish successful results within the defined experimental scope.

They do not constitute a general certification of the software.

## 4. Package lifecycle validation

Both candidate versions completed the evaluated Python package lifecycle.

The lifecycle included:

1. Wheel construction.
2. Installation into a dedicated Python environment.
3. Workspace initialization.
4. Governance operations.
5. Evidence generation and verification.
6. Software uninstallation.
7. Verification of package removal.
8. Workspace preservation.
9. Software reinstallation.
10. Continued use of the retained workspace.

The evaluation confirmed that uninstalling the package did not remove the workspace or its evidence.

Existing evidence was preserved during the tested lifecycle. The evidence history increased from 59 to 64 recorded events following subsequent operations, with the original history retained as a prefix.

## 5. Functional evaluation

The product evaluation covers governance behavior and operational functionality.

| **Functional domain** | **Evaluation focus** |
| --- | --- |
| Policy and configuration | Validation of governance configuration and rules |
| Action admission | Permit and deny decisions |
| Trajectory governance | Enforcement of cumulative constraints |
| Authorization | Controlled exceptions and authorization consumption |
| Execution interfaces | Command-line operations and adapter integration |
| Evidence | Record generation and integrity verification |
| Workspace lifecycle | Initialization, suspension and restart |
| Recovery | Evidence rejection and controlled recovery behavior |

### Results on the Python package

The original product suite contains 64 tests.

The pip evaluation distinguished between tests applicable to the installed package and tests requiring the standalone installer.

| **Category** | **Number** | **Result** |
| --- | --- | --- |
| Fully applicable tests | 58 | Passed |
| Mixed installation-path test | 1 | Applicable stages completed; stopped at standalone installer assertion |
| Standalone-installer-specific tests | 5 | Not applicable |
| **Total classified** | **64** |  |

The mixed test generated one expected assertion failure because the standalone installer is not part of the pip distribution.

Its seven applicable stages were observed before that boundary.

Accordingly, the result is 58 successful applicable tests, one mixed test and five exclusions, rather than a claim that all 64 tests passed under pip.

## 6. Decision benchmark

A separate experimental benchmark evaluated the consistency of governance decisions across repeated execution series.

| **Parameter** | **Observed value** |
| --- | --- |
| Compared configurations | 4 |
| Repetitions per configuration | 3 |
| Total execution series | 12 |
| Decisions per series | 2,000 |
| Permit scenarios | 12,000 |
| Deny scenarios | 12,000 |
| Total decisions | 24,000 |
| Decisions matching expected outcomes | 24,000 |
| Observed decision mismatches | 0 |

All recorded decisions matched their expected outcomes within the benchmark scenarios.

These results describe decision correctness relative to the configured test expectations.

The benchmark was conducted in a single environment, using successive execution series. The individual samples should not be interpreted as independent repetitions across different machines or deployments.

Production performance and statistical generalization require further evaluation.

## 7. Review methodology

The evaluation combined:

- Defined test criteria.
- Controlled execution.
- Recorded functional outcomes.
- Replayed test scenarios.
- Examination of raw benchmark records.
- Cryptographic integrity checks.
- Review of the resulting evidence.

Review and replay were AI-assisted, conducted separately from the primary implementation work and supervised by the programme owner.

The review process involved prior interactions between implementation and evaluation activities. It should therefore not be interpreted as a fully independent third-party audit.

The evaluation does not constitute certification by an external human auditor.

## 8. Evidence integrity and traceability

The evaluation records were checked after completion of the experimental session.

The integrity examination included two SHA-256 passes across the recorded output files, together with comparisons against the corresponding session manifests.

| **Verification** | **Result** |
| --- | --- |
| Output files examined | 120 |
| Output manifest entries matching | 119/119 |
| Cycle manifest entries matching | 16/16 |
| Differences between SHA-256 passes | None observed |

The output manifest itself accounts for the additional file outside its own list of entries.

These checks establish concordance between the recorded files and the session manifests at the observed verification points.

They do not establish independently authenticated provenance or guarantee the absence of changes outside those observation points.

### Qualified artifact

The following identifiers refer specifically to the package examined on 23 December 2026.

### Wheel

~~~text
croa_runtime_harness-0.3.0rc4.post1-py3-none-any.whl
~~~

### SHA-256

~~~text
22ebc4ba683d56c6a08efdc87d183e5ee86ce37845b9689143ab0626a76bbd99
~~~

### Source manifest SHA-256

~~~text
b137f4fac0cfdc5f6bf5c788d6dea7e66d1f39589a8410d45dc283aac7cedafe
~~~

These identifiers apply to the historical qualified artifacts. Subsequent packaging or documentation revisions require their own artifact identifiers and appropriate verification.

## 9. Reproducing basic functionality

Once the package is published, users will be able to perform an initial verification using the distributed package and examples.

The Quick Start provides a practical sequence for:

1. Installing the package.
2. Verifying the software version.
3. Initializing a workspace.
4. Submitting a permitted action.
5. Submitting an action that violates a configured invariant.
6. Verifying the resulting evidence.
7. Uninstalling the software.

The complete qualification suite, replay driver and raw experimental records are not included in the initial public distribution.

The Quick Start is a functional demonstration, not a complete reproduction of the qualification campaign.

## 10. Evaluation boundaries

The following areas require additional evaluation.

| **Area** | **Status** |
| --- | --- |
| Windows 11 / CPython 3.14.11 | Experimentally evaluated |
| Linux and macOS | Not yet qualified |
| Other declared Python versions | Not yet qualified |
| Installation from a public package index | Not evaluated |
| Distributed enforcement | Not evaluated |
| Concurrent presentation guarantees | Requires dedicated evaluation |
| P4 deployment containment | Not validated by this campaign |
| Live enterprise-system integration | Not evaluated |
| Production performance | Not established |
| Formal CROA specification conformance | Not assessed |

The standalone installer was previously exercised on RC4, separately from the post1 pip qualification.

## 11. Continuing evaluation

Future evaluation activities will focus on:

- Publicly reproducible functional test suites.
- Cross-platform compatibility.
- Broader Python version compatibility.
- Concurrency and distributed execution scenarios.
- Deployment-level enforcement and containment.
- Real-world application and orchestration integrations.
- Performance and scalability under representative workloads.
- Formal assessment against the CROA specification.

These activities represent future evaluation objectives, not capabilities already established by the current results.

## 12. Conclusion

The experimental evaluation demonstrates that CROA Runtime Harness can be installed and exercised as a Python package, apply configured governance decisions, maintain verifiable local evidence and preserve workspace state through the tested software lifecycle.

The recorded functional results and decision benchmark provide a concrete technical foundation for continued experimentation and integration.

The next stage is to broaden the evaluation across environments, execution models and real deployment conditions.

CROA Runtime Harness remains an experimental implementation targeting CROA specification v1.0.1. Formal conformance and production readiness remain separate evaluation objectives.
