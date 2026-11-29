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

## Investigation evidence

Query and result images are paired below. Expand each evidence group to inspect the methodology and output. External article captures are linked separately as reference material.

### 01 — Supply chain entry

The pipeline job run-8847 installed the compromised version. Package audit corroborates the upgrade; the two log timestamps differ by three seconds, not necessarily the installation duration.

<details>
<summary>S01 Q01 Pipeline Job</summary>

**KQL query**

![S01-Q01-Pipeline-Job query](Screenshots/01-Supply-Chain-Entry/S01-Q01-Pipeline-Job-Query.png)

**Results**

![S01-Q01-Pipeline-Job results](Screenshots/01-Supply-Chain-Entry/S01-Q01-Pipeline-Job-Results.png)

</details>

<details>
<summary>S01 Q02 Package Version</summary>

**KQL query**

![S01-Q02-Package-Version query](Screenshots/01-Supply-Chain-Entry/S01-Q02-Package-Version-Query.png)

**Results**

![S01-Q02-Package-Version results](Screenshots/01-Supply-Chain-Entry/S01-Q02-Package-Version-Results.png)

</details>

<details>
<summary>S01 Q03 Automation Gap</summary>

**KQL query**

![S01-Q03-Automation-Gap query](Screenshots/01-Supply-Chain-Entry/S01-Q03-Automation-Gap-Query.png)

**Results**

![S01-Q03-Automation-Gap results](Screenshots/01-Supply-Chain-Entry/S01-Q03-Automation-Gap-Results.png)

</details>


### 02 — Payload delivery

The startup file was created by pip. Rare Python command analysis and process correlation identify the suspicious subprocess during pytest.

<details>
<summary>S02 Q01 Trigger File</summary>

**KQL query**

![S02-Q01-Trigger-File query](Screenshots/02-Payload-Delivery/S02-Q01-Trigger-File-Query.png)

**Results**

![S02-Q01-Trigger-File results](Screenshots/02-Payload-Delivery/S02-Q01-Trigger-File-Results.png)

</details>

<details>
<summary>S02 Q02 First Backdoor Execution</summary>

**KQL query**

![S02-Q02-First-Backdoor-Execution query](Screenshots/02-Payload-Delivery/S02-Q02-First-Backdoor-Execution-Query.png)

**Results**

![S02-Q02-First-Backdoor-Execution results](Screenshots/02-Payload-Delivery/S02-Q02-First-Backdoor-Execution-Results.png)

</details>

<details>
<summary>S02 Q02 Process Anomaly</summary>

**KQL query**

![S02-Q02-Process-Anomaly query](Screenshots/02-Payload-Delivery/S02-Q02-Process-Anomaly-Query.png)

**Results**

![S02-Q02-Process-Anomaly results](Screenshots/02-Payload-Delivery/S02-Q02-Process-Anomaly-Results.png)

</details>

<details>
<summary>S02 Q03 Delivery Process</summary>

**KQL query**

![S02-Q03-Delivery-Process query](Screenshots/02-Payload-Delivery/S02-Q03-Delivery-Process-Query.png)

**Results**

![S02-Q03-Delivery-Process results](Screenshots/02-Payload-Delivery/S02-Q03-Delivery-Process-Results.png)

</details>

<details>
<summary>S02 Q04 Execution Delay</summary>

**KQL query**

![S02-Q04-Execution-Delay query](Screenshots/02-Payload-Delivery/S02-Q04-Execution-Delay-Query.png)

**Results**

![S02-Q04-Execution-Delay results](Screenshots/02-Payload-Delivery/S02-Q04-Execution-Delay-Results.png)

</details>


### 03 — Lateral propagation

The pipeline built and deployed a Docker image to production. The production backdoor targeted four credential files and created two persistence artifacts. First observed backdoor executions on the two hosts were 3 minutes 54 seconds apart.

<details>
<summary>S03 Q01 Propagation Mechanism</summary>

**KQL query**

![S03-Q01-Propagation-Mechanism query](Screenshots/03-Lateral-Propagation/S03-Q01-Propagation-Mechanism-Query.png)

**Results**

![S03-Q01-Propagation-Mechanism results](Screenshots/03-Lateral-Propagation/S03-Q01-Propagation-Mechanism-Results.png)

</details>

<details>
<summary>S03 Q02 Credential Access</summary>

**KQL query**

![S03-Q02-Credential-Access query](Screenshots/03-Lateral-Propagation/S03-Q02-Credential-Access-Query.png)

**Results**

![S03-Q02-Credential-Access results](Screenshots/03-Lateral-Propagation/S03-Q02-Credential-Access-Results.png)

</details>

<details>
<summary>S03 Q02 Production Backdoor</summary>

**KQL query**

![S03-Q02-Production-Backdoor query](Screenshots/03-Lateral-Propagation/S03-Q02-Production-Backdoor-Query.png)

**Results**

![S03-Q02-Production-Backdoor results](Screenshots/03-Lateral-Propagation/S03-Q02-Production-Backdoor-Results.png)

</details>

<details>
<summary>S03 Q03 Persistence Artifacts</summary>

**KQL query**

![S03-Q03-Persistence-Artifacts query](Screenshots/03-Lateral-Propagation/S03-Q03-Persistence-Artifacts-Query.png)

**Results**

![S03-Q03-Persistence-Artifacts results](Screenshots/03-Lateral-Propagation/S03-Q03-Persistence-Artifacts-Results.png)

</details>

<details>
<summary>S03 Q04 First Execution</summary>

**KQL query**

![S03-Q04-First-Execution query](Screenshots/03-Lateral-Propagation/S03-Q04-First-Execution-Query.png)

**Results**

![S03-Q04-First-Execution results](Screenshots/03-Lateral-Propagation/S03-Q04-First-Execution-Results.png)

</details>


### 04 — Exfiltration channel

The anomalous destination was absent from the sampled baseline. PID 3061 initiated a successful connection. External reporting describes AES-256-CBC encryption; the available network records cannot establish payload contents.

<details>
<summary>S04 Q01 Exfiltration Destination</summary>

**KQL query**

![S04-Q01-Exfiltration-Destination query](Screenshots/04-Exfiltration-Channel/S04-Q01-Exfiltration-Destination-Query.png)

**Results**

![S04-Q01-Exfiltration-Destination results](Screenshots/04-Exfiltration-Channel/S04-Q01-Exfiltration-Destination-Results.png)

</details>

<details>
<summary>S04 Q01 Network Baseline</summary>

**KQL query**

![S04-Q01-Network-Baseline query](Screenshots/04-Exfiltration-Channel/S04-Q01-Network-Baseline-Query.png)

**Results**

![S04-Q01-Network-Baseline results](Screenshots/04-Exfiltration-Channel/S04-Q01-Network-Baseline-Results.png)

</details>

<details>
<summary>S04 Q02 Pre Compromise Baseline</summary>

**KQL query**

![S04-Q02-Pre-Compromise-Baseline query](Screenshots/04-Exfiltration-Channel/S04-Q02-Pre-Compromise-Baseline-Query.png)

**Results**

![S04-Q02-Pre-Compromise-Baseline results](Screenshots/04-Exfiltration-Channel/S04-Q02-Pre-Compromise-Baseline-Results.png)

</details>

- [External research capture: S04-Q03-Payload-Encryption-Threat-Intel](Screenshots/04-Exfiltration-Channel/S04-Q03-Payload-Encryption-Threat-Intel.png)

### 05 — Traffic analysis

The destination count was 14 after the lab exclusions. The port-443 comparison showed 6,688 other events and seven suspicious events, with no PID overlap in that window. Cross-table timestamp correlation returned 678 seconds.

<details>
<summary>S05 Q01 Legitimate Destination Count</summary>

**KQL query**

![S05-Q01-Legitimate-Destination-Count query](Screenshots/05-Traffic-Analysis/S05-Q01-Legitimate-Destination-Count-Query.png)

**Results**

![S05-Q01-Legitimate-Destination-Count results](Screenshots/05-Traffic-Analysis/S05-Q01-Legitimate-Destination-Count-Results.png)

</details>

<details>
<summary>S05 Q02 Traffic Comparison</summary>

**KQL query**

![S05-Q02-Traffic-Comparison query](Screenshots/05-Traffic-Analysis/S05-Q02-Traffic-Comparison-Query.png)

**Results**

![S05-Q02-Traffic-Comparison results](Screenshots/05-Traffic-Analysis/S05-Q02-Traffic-Comparison-Results.png)

</details>

<details>
<summary>S05 Q03 End to End Propagation</summary>

**KQL query**

![S05-Q03-End-to-End-Propagation query](Screenshots/05-Traffic-Analysis/S05-Q03-End-to-End-Propagation-Query.png)

**Results**

![S05-Q03-End-to-End-Propagation results](Screenshots/05-Traffic-Analysis/S05-Q03-End-to-End-Propagation-Results.png)

</details>


### 06 — Database reconnaissance

SQL extraction revealed 21 distinct patterns, 12 anomalous. PID 3070 connected to PostgreSQL eight seconds before the first catalogue query; this is temporal association, not definitive session attribution.

<details>
<summary>S06 Q01 Database Query Analysis</summary>

**KQL query**

![S06-Q01-Database-Query-Analysis query](Screenshots/06-Database-Reconnaissance/S06-Q01-Database-Query-Analysis-Query.png)

**Results**

![S06-Q01-Database-Query-Analysis results](Screenshots/06-Database-Reconnaissance/S06-Q01-Database-Query-Analysis-Results.png)

</details>

<details>
<summary>S06 Q02 Database Connection</summary>

**KQL query**

![S06-Q02-Database-Connection query](Screenshots/06-Database-Reconnaissance/S06-Q02-Database-Connection-Query.png)

**Results**

![S06-Q02-Database-Connection results](Screenshots/06-Database-Reconnaissance/S06-Q02-Database-Connection-Results.png)

</details>

<details>
<summary>S06 Q03 Database Reconnaissance</summary>

**KQL query**

![S06-Q03-Database-Reconnaissance query](Screenshots/06-Database-Reconnaissance/S06-Q03-Database-Reconnaissance-Query.png)

**Results**

![S06-Q03-Database-Reconnaissance results](Screenshots/06-Database-Reconnaissance/S06-Q03-Database-Reconnaissance-Results.png)

</details>


### 07 — Incident summary

Public reporting describes upstream token theft and compromise of Trivy and LiteLLM. See the linked IOC and remediation documents for the defensive response.

- [External research capture: S07-Q02-Initial-Breach-Threat-Intel](Screenshots/07-Incident-Summary/S07-Q02-Initial-Breach-Threat-Intel.png)
- [External research capture: S07-Q02-LiteLLM-Supply-Chain-Compromise](Screenshots/07-Incident-Summary/S07-Q02-LiteLLM-Supply-Chain-Compromise.png)
- [External research capture: S07-Q02-Trivy-Credential-Theft](Screenshots/07-Incident-Summary/S07-Q02-Trivy-Credential-Theft.png)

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
Process creation establishes commands launched, not successful file reads or returned data. Network events establish connections, not transferred payloads. SQL logs establish recorded statements, not returned records or successful export. The timing of the database connection supports correlation but does not prove session attribution. Public reporting about AES-256-CBC and upstream token theft is not independently verified by lab telemetry. Remediation is recommended, not performed. Screenshot files are present; final visual, privacy and publication-permission review remains pending.

## Supporting documentation
- [Indicators and ATT&CK mappings](IOCs.md)
- [Remediation recommendations](Remediation.md)
- [Threat intelligence references](References.md)
- [KQL investigation queries](KQL/)
- [Evidence index](Screenshots/README.md)
