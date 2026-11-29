# Indicators and behavioral evidence

| Type | Indicator | Evidence |
|---|---|---|
| Package | litellm 1.82.8 | PackageAudit_CL |
| File | `/opt/venv/lib/python3.11/site-packages/litellm_init.pth` | DeviceFileEvents_CL |
| File | `/home/app_svc/.config/sysmon/sysmon.py` | DeviceFileEvents_CL |
| File | `/home/app_svc/.config/systemd/user/sysmon.service` | DeviceFileEvents_CL |
| IP | 198.51.100.44 (simulation only) | DeviceNetworkEvents_CL |
| Domain | models.litellm.cloud | Case alert and public reporting |
| Behavior | Python subprocess with Base64 decoding and exec | DeviceProcessEvents_CL |
| Behavior | Unexpected credential file access commands | DeviceProcessEvents_CL |
| Behavior | Unexpected systemd user service creation | Process and file telemetry |

## MITRE ATT&CK mapping

| ID | Technique | Basis |
|---|---|---|
| T1195.002 | Compromise Software Supply Chain | Compromised dependency |
| T1059.006 | Python | Suspicious subprocess |
| T1027 | Obfuscated Files or Information | Encoded command |
| T1552.001 | Credentials in Files | Credential file targeting |
| T1543.002 | Systemd Service | Service creation and activation attempt |
| T1078 | Valid Accounts | Suspected database identity abuse |

PIDs are temporary correlation identifiers, not durable IOCs. No file hashes were established. The simulated IP is not a real-world blocklist indicator.
