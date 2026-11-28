# Security Policy

## Supported versions

This repository is a DevOps training project, not a production service. Security maintenance targets the current supported code on the default branch and the active training branch. Historical module branches, demonstration branches, and old image tags are not maintained releases. Do not deploy demonstration images or intentionally vulnerable examples.

## Reporting a vulnerability

Do not publish credentials, exploit details, or sensitive logs in public issues or pull requests. Use GitHub's private vulnerability reporting feature under the Security tab if enabled. Otherwise, contact the repository maintainer privately to agree on a secure reporting channel.

Include the affected component and version, commit or image digest if known, impact, reproduction details using safe test data, and any proposed mitigation. Never include live secrets. The maintainer should acknowledge reports promptly, assign an owner, and coordinate remediation and disclosure.

## Security controls

- **Trivy:** scan the final local Docker image for OS and application dependency vulnerabilities; retain a complete informational JSON report.
- **Blocking image gate:** fail on HIGH or CRITICAL findings with an available fix (Trivy `severity: HIGH,CRITICAL`, `ignore-unfixed: true`, `exit-code: '1'`). Scanner errors must prevent publishing.
- **Syft:** generate an SPDX JSON SBOM from the same scanned image, record Git commit SHA and local Docker image ID, validate the output, and upload both files before publishing. Pin and verify the Syft archive checksum.
- **Build once:** publish only the verified local image, without rebuilding after scanning. Record and compare registry manifest digests for traceability. Do not confuse the Git SHA, image ID, and registry digest.
- **Secret scanning and push protection:** enable repository-level controls where supported; use secret stores and short-lived identities rather than hardcoded credentials. Never bypass a real credential finding.
- **Dependabot:** enable dependency graph, alerts and security updates where supported. Use the checked-in configuration for weekly version updates once it is on the default branch. Review updates and run tests; do not blindly merge updates.
- **Dependency Review:** check newly introduced HIGH/CRITICAL vulnerable dependencies in pull requests to the default branch. Configure the check as required to enforce merge blocking; the workflow alone is not a branch protection rule.
- **Continuous monitoring:** triage new advisories for already deployed images, using saved SBOMs and repeat scans as appropriate. Scheduled rescans and deployment controls are follow-up production requirements, not claims about existing automation.

## Blocking and remediation policy

| Finding | Automated image gate | Response / target |
| --- | --- | --- |
| CRITICAL, fix available | Block | Remediate within 24 hours |
| HIGH, fix available | Block | Remediate within 7 days |
| CRITICAL, no fix available | Report; not blocked by current gate | Escalate immediately, assess and mitigate before release |
| HIGH, no fix available | Report; not blocked by current gate | Triage within 7 days; mitigate and monitor upstream |
| MEDIUM | Report and triage | Remediate within 30 days when a fix is available |
| LOW | Report and track | Remediate within 90 days when a fix is available |
| UNKNOWN | Report and classify | Assess severity and assign an owner |

These are proposed training remediation targets measured from detection; they are not a production SLA or guarantee. Assess exposure, reachability, known exploitation, CVSS, EPSS, business impact and fix availability. An actively exploited or otherwise unacceptable risk may require stopping a release even if the automated gate passes. An unfixed vulnerability is not automatically accepted. Scanner or required evidence generation/upload errors fail closed.

## Exceptions and risk acceptance

A temporary exception requires a documented vulnerability identifier, affected package/version and artifact, owner, reason, exposure and impact assessment, compensating controls, approval by the responsible security owner, expiration date and follow-up action. Reassess before expiry and remove the exception when no longer needed. Do not silently suppress findings, bypass failed security checks, or dismiss alerts merely to obtain a green build. For findings without a fix, consider removing or replacing the dependency, using an alternative supported base image, disabling affected functionality, restricting exposure or delaying release.

## Secret leakage response

1. Treat an exposed live credential as compromised. Revoke or rotate it immediately and update dependent services through the appropriate secret manager.
2. Investigate access logs, scope, permissions and possible unauthorized activity; notify the appropriate incident owner.
3. Remove the credential from code and configuration. Coordinate Git history cleanup only if necessary; it cannot erase external copies. Never force-push shared history without approval.
4. Verify that the old credential is invalid, affected services work, and the alert is resolved with an accurate reason.

For a blocked unpublished commit, remove the secret and amend or rewrite only the affected local commits before retrying. Use official nonfunctional dummy credentials for training tests only.

## Production verification

A merged dependency update or closed alert does not prove that production is remediated. Build a new image, run tests and the Trivy gate, generate and retain its SBOM, publish the verified image, then deploy it through the approved CD process. Verify the running registry digest, health and rollout status, and confirm that vulnerable instances are no longer serving traffic. Recheck the relevant vulnerability against the deployed artifact.

Retain SBOMs and vulnerability reports for the supported release lifecycle; the training workflow requests 90-day artifact retention. Production repository security settings, release approvals and incident response processes must be independently verified and approved by the responsible owners.
