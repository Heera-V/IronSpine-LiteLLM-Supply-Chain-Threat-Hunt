# Prioritized remediation recommendations

These actions are proposed, not performed in the lab.

| Priority | Action | Risk addressed |
|---|---|---|
| P1 | Isolate affected build and production hosts, suspend affected deployments and block verified malicious egress; preserve volatile and durable evidence | Ongoing compromise and suspected exfiltration |
| P2 | Revoke exposed tokens and rotate application, cloud, registry, source control and database credentials from clean systems; assess customer encryption key exposure and plan safe rekeying | Continued identity abuse |
| P3 | Rebuild affected hosts and images from known-good sources, remove compromised dependencies and persistence, verify integrity before restoring service | Reinfection and persistent execution |
| P4 | Scope database, cloud, registry and application audit activity; assess customer data exposure and notification obligations | Unrecognized downstream compromise |
| P5 | Pin reviewed dependencies and actions, use trusted publishing and short-lived scoped workload credentials, enforce deployment gates and monitor egress | Future supply chain compromise |

Impact assessment and evidence preservation should start during containment. Validate remediation through clean scans, credential revocation checks, process/file monitoring and approved deployment tests.
