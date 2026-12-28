# Troubleshooting &amp; Recovery Guide

## 1. Understand the result

CROA Runtime Harness distinguishes between a governance decision, an operational failure and an evidence integrity problem.

A denied action does not necessarily indicate a malfunction. It may demonstrate that a governance invariant is being enforced as intended.

CLI responses provide structured information, including the decision, reason code and relevant error details.

| **Result** | **Meaning** |
| --- | --- |
| Permit | The action has been authorized within the configured governance boundaries. |
| Deny | The action has been refused. |
| Indeterminate | The engine could not establish that the action was permitted. |
| Stopped | The workspace is not accepting new actions. |
| Evidence rejected | The workspace cannot be admitted because its evidence or recovery state requires investigation. |
| Host execution failure | An authorized action could not be completed successfully by the connected host. |

A permit is not, on its own, confirmation that an external operation succeeded.

## 2. Common issues

### Configuration and governance

| **Symptom or reason code** | **Recommended action** |
| --- | --- |
| no croa.json | Confirm that the selected directory is a CROA workspace. |
| valid: false | Review the reported configuration and policy errors. |
| SURFACE: | Verify the subject, its declared roles and its authorized action perimeter. |
| C3:NOT\_GROUNDED | Verify that the requested resource is correctly identified and registered. |
| C2:INVARIANT\_VIOLATED | Review the applicable invariant and its conditions. |
| C2:TRAJECTORY\_LIMIT | Inspect the cumulative state of the trajectory. |
| C2:AMBIGUOUS | Supply the required validated information or semantic verdict through the configured mechanism. |
| C7:AUTHORIZATION\_INVALID | Verify the authorization's scope, validity and single-use status. |
| PRODUCT:STOPPED | Establish why the workspace was stopped before authorizing its restart. |

Do not weaken a policy, increase a limit or create a new trajectory solely to bypass an existing governance decision.

### Integration and installation

| **Symptom** | **Recommended action** |
| --- | --- |
| Workspace in use by another process | Allow the active operation to complete. Investigate persistent contention. |
| ADAPTER:UNMAPPED | Verify that the adapter supports the requested native operation. |
| Host effect reports ok: false | Investigate the external operation and its actual state before attempting another governed action. |
| Package manifest mismatch | Obtain and verify an authentic, unmodified copy of the package. |
| Installation directory already populated | Select an appropriate dedicated installation directory. |
| Evidence verification takes progressively longer | Consider a persistent runtime integration rather than repeatedly opening the workspace for individual commands. |

Retries must remain subject to normal governance checks. An authorization must not be reused merely because the external operation failed.

## 3. Initial diagnostic commands

Identify the installed software and inspect the workspace.

~~~bash
croa version

croa status -w <workspace>

croa evidence diagnose -w <workspace>
~~~

For configuration problems:

~~~bash
croa validate -w <workspace> --explain
~~~

For standalone installations:

~~~bash
python install.py verify --prefix <prefix>
~~~

See the API &amp; CLI Reference for command options and exit codes.

## 4. Evidence integrity incidents

The runtime refuses to admit actions when the workspace evidence cannot be validated.

Possible causes include:

- An unavailable or incorrect evidence authentication key.
- Missing or modified evidence records.
- An interrupted write.
- An absent or damaged evidence marker.
- An incomplete or inconsistent recovery history.

When an evidence problem occurs:

1. Prevent new actions and close active runtime instances.
2. Preserve the affected workspace.
3. Establish whether the correct evidence authentication key is available.
4. Inspect the evidence state using the diagnostic command.
5. Investigate the cause before attempting recovery.

Never manually modify or delete evidence records, markers or recovery history to make a workspace operational again.

## 5. Evidence diagnosis

~~~bash
croa evidence diagnose -w <workspace>
~~~

This command inspects the evidence without modifying the workspace. Run it when no action is in flight.

It reports the state of the evidence log, its marker, integrity checks and recovery history.

| **Diagnostic state** | **Meaning** |
| --- | --- |
| NEW | Newly initialized workspace. |
| VALID | Evidence satisfies the runtime's integrity checks. |
| MARKER\_ABSENT | The evidence marker is missing. |
| MARKER\_UNREADABLE | The evidence marker cannot be read. |
| MARKER\_INVALID | The evidence marker is invalid. |
| LOG\_MISSING | The expected evidence log is missing. |
| LOG\_UNREADABLE | The evidence log cannot be read. |
| LOG\_SHORTENED | Evidence records appear to be missing. |
| LOG\_CHANGED | The evidence differs from the expected recorded state. |
| LOG\_TORN | An evidence record is incomplete. |
| LOG\_REJECTED | Evidence verification failed. |
| RECOVERY\_INCOMPLETE | A recovery operation was not completed. |
| RECOVERY\_HISTORY\_UNREADABLE | Recovery history cannot be read or interpreted. |
| RECOVERY\_HISTORY\_INCONSISTENT | Recovery history does not satisfy the expected consistency rules. |

Only NEW and VALID are acceptable evidence states for normal operation, subject to all other governance and workspace checks.

## 6. Recovery decisions

Recovery is an explicit operational decision, not an automatic reset of governance state.

| **Situation** | **Recovery approach** |
| --- | --- |
| Incorrect or unavailable authentication key | Restore access to the correct key and repeat diagnosis. |
| Damaged evidence marker | Investigate whether the evidence log remains complete and valid. |
| Missing or corrupted records | Preserve the affected files and investigate available trusted backups. |
| Interrupted recovery | Identify and resolve the underlying failure before attempting another authorized recovery. |
| Inconsistent recovery history | Investigate the inconsistency and preserve the original history. |

A valid hash chain does not necessarily establish that no records have been removed from the end of the log.

Do not accept an evidence log as complete solely because its remaining records verify.

## 7. Authorized evidence reanchoring

When an authorized operator has established that the existing evidence log is complete and suitable for continued use, the evidence marker can be explicitly re-established.

~~~bash
croa evidence reanchor -w <workspace> --operator <operator-name>
~~~

The recovery procedure:

1. Verifies the evidence chain and record authentication.
2. Records the recovery intent.
3. Preserves the previous evidence marker where possible.
4. Establishes a new marker.
5. Records completion of the recovery operation.

Cumulative trajectory state and consumed authorizations are reconstructed from the accepted evidence log rather than reset.

The operator assumes responsibility for establishing the completeness of that log.

### Empty workspaces

The --empty option is reserved for a workspace in which no action has ever been recorded.

When the evidence log contains no record and --empty is not supplied, the reanchor operation is refused and reports the state LOG\_EMPTY.

It must not be used to recover a workspace with missing historical evidence or to discard previous governance state.

## 8. Interrupted recovery

A recovery operation can itself encounter an operational failure.

| **Result** | **Interpretation** |
| --- | --- |
| RECOVERY\_NOT\_STARTED | Required recovery preconditions could not be established. |
| RECOVERY\_FAILED | The recovery encountered a failure. Review the reported changes and the resulting workspace state. |
| RECOVERY\_INCOMPLETE | Recovery completion could not be established. The workspace remains refused. |

A failed recovery must not automatically be assumed to have left all files unchanged.

Preserve the resulting state, resolve the underlying cause and repeat diagnosis.

A further reanchoring operation requires an authorized recovery decision. It must not be used as an automatic retry mechanism.

## 9. Recovery history

The recovery history provides a local record of recovery attempts, failures and completed operations.

It distinguishes between:

- Recovery intent.
- Completed recovery.
- Failed recovery.
- Unresolved or inconsistent history.

An incomplete recovery prevents normal admission until an appropriate recovery has been completed.

A subsequent successful recovery can resolve an earlier incomplete recovery while preserving its historical traces.

The recovery history is stored alongside the evidence marker and must not be manually rewritten.

## 10. Resume operations

Before reconnecting an application to a recovered workspace:

- Confirm that the evidence state is NEW or VALID.
- Confirm that the recovery state is NONE or COMPLETE.
- Verify evidence integrity.
- Validate the workspace configuration and policies.
- Confirm that the expected cumulative governance state has been preserved.
- Ensure that no unresolved external operation remains.

~~~bash
croa evidence diagnose -w <workspace>

croa evidence verify -w <workspace>

croa validate -w <workspace>
~~~

If the workspace was explicitly stopped, restart it only after the authorized operator has accepted the recovery outcome.

~~~bash
croa start -w <workspace>
~~~

## 11. Compatibility with earlier versions

Earlier release candidates implemented different levels of recovery-history validation.

| **Version** | **Recovery-history behavior** |
| --- | --- |
| 0.3.0rc1 | Does not enforce recovery-history validation. |
| 0.3.0rc2 | Supports an earlier recovery-history format. |
| 0.3.0rc3 | Introduces recovery intent and completion tracking, with limited history validation. |
| 0.3.0rc4 | Introduces full recovery-history consistency checks. |

Rolling back to an earlier version may remove safeguards introduced by later versions.

Never use software rollback to circumvent an evidence rejection or an incomplete recovery.

See the Installation &amp; Lifecycle Guide before changing versions.

## 12. Security boundaries

Evidence verification and recovery provide integrity controls within the runtime's configured trust boundary.

They do not currently provide:

- Independent external evidence anchoring.
- Protection against coordinated replacement of all local evidence and associated metadata.
- Authentication of the declared recovery operator's identity.
- Guaranteed recovery following arbitrary storage or infrastructure failures.

The local recovery history is not cryptographically authenticated.

Deployments requiring stronger assurances should combine CROA Runtime Harness with appropriate access controls, protected evidence storage, externally retained integrity references and authenticated operational procedures.

## 13. Reporting an issue

When reporting an issue, include:

- Runtime Harness version.
- Operating system and Python version.
- Installation method.
- Command or API operation.
- Observed result and reason code.
- Expected behavior.
- Relevant, sanitized diagnostic information.

Do not disclose authentication keys, sensitive policy content or confidential evidence records.

Issues can be reported through the official GitHub repository.

## Further reading

- Installation &amp; Lifecycle Guide
- Configuration Guide
- Integration Guide
- API &amp; CLI Reference
- Security &amp; Limitations
- Evaluation Guide
