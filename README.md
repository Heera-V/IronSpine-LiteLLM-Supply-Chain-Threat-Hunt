# Operation IronSpine — LiteLLM Supply Chain Threat Hunt

## Executive summary
A simulated Cyber Range investigation of a compromised Python dependency in the NovaBridge environment on October 24, 2026. Using Microsoft Defender Advanced Hunting, Microsoft Sentinel workspace telemetry and KQL, I reconstructed the compromise from an automated dependency update through production deployment, credential access attempts, persistence, suspicious outbound communications and database reconnaissance.

The compromised dependency reached observed execution in production in **11 minutes and 18 seconds**. Functional tests passed despite the compromise.

> Educational simulation informed by public reporting about the March 2026 LiteLLM incident. The lab IP 198.51.100.44 is a documentation address, not a real-world malicious IP.

## Attack overview
```mermaid
flowchart TD
 A[Upstream supply chain compromise - public reporting] --> B[LiteLLM 1.82.8]
 B --> C[nb-cicd01 - dependency update]
 C --> D[Python startup backdoor]
 D --> E[Docker build and deployment]
 E --> F[nb-app01 - production]
 F --> G[Credential access and persistence]
 F --> H[Suspected exfiltration endpoint]
 F --> I[nb-db01 - database reconnaissance]
```

## Investigation scope and methods
- CI/CD and package audit logs: identify the dependency update and deployment.
- Process and file telemetry: trace parent-child relationships, startup artifacts and credential access attempts.
- Network telemetry: establish baseline destinations and correlate suspicious process IDs.
- PostgreSQL Syslog: isolate anomalous SQL statements.
- Public threat intelligence: contextualize encryption and upstream compromise.

## Investigation findings

| Phase | Key findings | Evidence folder |
|---|---|---|
| 1. Supply chain entry | weekly-dependency-update, run-8847; LiteLLM 1.82.6 to 1.82.8 | [Screenshots](Screenshots/01-Supply-Chain-Entry/) |
| 2. Payload delivery | pip created litellm_init.pth; pytest spawned suspicious Python process 3021 | [Screenshots](Screenshots/02-Payload-Delivery/) |
| 3. Lateral propagation | Docker deployment; production PID 3061; four credential files targeted; systemd persistence artifacts | [Screenshots](Screenshots/03-Lateral-Propagation/) |
| 4. Exfiltration channel | Seven events to 198.51.100.44; destination absent from sampled pre-execution baseline | [Screenshots](Screenshots/04-Exfiltration-Channel/) |
| 5. Traffic analysis | 14 remaining destinations; suspicious PIDs 3061 and 3070 distinct from other port-443 traffic in sampled window | [Screenshots](Screenshots/05-Traffic-Analysis/) |
| 6. Database reconnaissance | 12 anomalous SQL patterns; PID 3070 connected to PostgreSQL | [Screenshots](Screenshots/06-Database-Reconnaissance/) |
| 7. Incident summary | Indicators, root cause and recommended remediation | [Screenshots](Screenshots/07-Incident-Summary/) |

## Timeline (UTC, October 24, 2026)

| Time | Event |
|---|---|
| 14:15:22 | Pipeline pip-install log |
| 14:15:25 | Package upgrade recorded |
| 14:15:26 | Malicious startup file created |
| 14:22:47 | pytest process started |
| 14:22:49 | First observed backdoor subprocess on build host |
| 14:24:21 | Pipeline reports six tests passed |
| 14:25:32 | Docker build event |
| 14:25:38 | Docker push event |
| 14:25:43 | Production deployment event |
| 14:26:43 | First observed production backdoor subprocess |
| 14:26:45–49 | Credential file access commands |
| 14:26:50 | Successful outbound TCP connection to suspicious destination |
| 14:26:58–14:27:02 | Persistence files created |
| 14:27:06 | Service activation command observed |
| 14:28:47 | PID 3070 connects to PostgreSQL |
| 14:28:55 | First observed catalogue reconnaissance statement |

## IAM and non-human identity implications
Trusted automation and application identities can amplify supply chain compromise. The lab shows suspicious activity under the runner and app_svc identities, targeting application secrets, cloud credentials, container registry configuration and source control configuration. Recommended controls include short-lived workload credentials, narrowly scoped permissions, secret management, credential rotation and deployment approval gates.

## Evidence and limitations
Process creation establishes commands launched, not successful file reads or returned data. Network events establish connections, not transferred payloads. SQL logs establish recorded statements, not returned records or successful export. The timing of the database connection supports correlation but does not prove session attribution. Public reporting about AES-256-CBC and upstream token theft is not independently verified by lab telemetry. Remediation is recommended, not performed. Screenshot uploads and publication review are pending.

## Supporting documentation
- [Indicators and ATT&CK mappings](IOCs.md)
- [Remediation recommendations](Remediation.md)
- [Threat intelligence references](References.md)
- [KQL investigation queries](KQL/)
- [Evidence index](Screenshots/README.md)
