# Ubuntu File Integrity Monitoring (FIM) with Wazuh



## Project overview
# Project 01: File Integrity Monitoring and Security Event Investigation Using Wazuh

**Role:** Junior SOC Analyst (Simulated)  
**Category:** Security Operations / Blue Team  
**Tools:** Wazuh SIEM, Ubuntu Linux, Oracle VirtualBox

## Project Overview

This project demonstrates a simulated Security Operations Centre (SOC) investigation involving unexpected file changes on an Ubuntu Linux endpoint.

Using Wazuh File Integrity Monitoring (FIM), I monitored a test file, generated controlled file creation, modification, and deletion events, and analysed the resulting security alerts.

The investigation involved reviewing event details, identifying file integrity changes, interpreting security evidence, and determining whether the observed activity was expected or suspicious.

**Key Skills Demonstrated:**
- Security event monitoring and investigation
- File Integrity Monitoring (FIM)
- Linux command-line operations
- SIEM alert analysis
- Basic security event triage
- Incident documentation and reporting

## Objectives
- Configure and validate Wazuh monitoring on an Ubuntu endpoint.
- Monitor a designated file for integrity changes.
- Generate controlled file creation, modification, deletion, and recreation events.
- Review and interpret the resulting Wazuh events.
- Build an event timeline and document findings.
- Identify evidence limitations and recommend next investigative steps.

## Lab environment

| Component | Recorded configuration |
|---|---|
| SIEM | Wazuh 4.14.10 |
| Endpoint OS | Ubuntu 26.04.1 LTS |
| Virtualisation | Oracle VirtualBox |
| Host OS | Windows 11 |
| Wazuh manager | `wazuh-server` — `192.168.56.101` (Host-only) |
| Ubuntu endpoint | `ubuntu-lab` — agent ID `002` — `192.168.56.103` (Host-only) |
| Monitored file | `/etc/fim-test.txt` |
| Network adapters | NAT and Host-only on both VMs |

The Host-only addresses identify the VMs on their shared lab network. NAT provides network access; the Host-only network was used for manager-to-agent communication.

## Activities performed
1. Started the Wazuh manager virtual machine and verified dashboard availability.
2. Checked Ubuntu endpoint connectivity and Wazuh agent service status.
3. Created `/etc/fim-test.txt`.
4. Appended test content to the file.
5. Reviewed the resulting integrity-change events.
6. Deleted the test file and examined the deletion event.
7. Recreated the file and confirmed the File Added event.
8. Queried Threat Hunting → Events using `syscheck.path:"/etc/fim-test.txt"` and inspected event details.

## Key findings
Wazuh recorded integrity-checksum-change events, a file deletion event, and a subsequent file addition event for `/etc/fim-test.txt`. The final File Added event was associated with endpoint `ubuntu-lab`, agent ID `002`, and decoder `syscheck_new_entry`.

## SOC triage assessment
**Classification: EXPECTED — controlled lab activity.**

The file operations were intentionally generated during an authorised test. The events demonstrate that Wazuh FIM detected activity on the monitored path.

FIM events alone do not establish which human user or process performed an action, nor do they establish malicious intent or endpoint compromise.

## Evidence limitations
- Exact manual action times were not independently recorded for every test step.
- Available FIM events do not identify the responsible user or process.
- The File Added event timestamp and `syscheck.mtime_after` value differ; the cause was not established.
- This was a controlled educational lab, not a confirmed real-world incident.

## Recommended next steps
- Verify date, time, and timezone settings on the endpoint and manager.
- Correlate file-change timestamps with authentication logs, user sessions, and process-execution/audit records.
- Preserve relevant logs before changing an unexpectedly modified sensitive file.
- Compare changed files with an approved baseline.
- Escalate unexplained changes according to an incident-response process when independent evidence indicates unauthorised activity.

## Selected evidence

### Wazuh dashboard
![Wazuh dashboard](Screenshot/01-IMG_2341.png)

### Ubuntu agent and file test
![Agent connection and file creation](Screenshot/06-IMG_2346.png)

### FIM event search
![FIM event search](Screenshot/08-IMG_2348.png)

### Integrity event details
![Integrity event details](Screenshot/09-IMG_2349.png)

### File deletion
![File deletion confirmation](Screenshot/13-IMG_2353.png)

### File Added event
![File Added event results](Screenshot/18-IMG_2358.png)

## Repository contents
- `README.md` — project overview, methodology, findings, and evidence.
- `01-IMG_2341.png` to `20-IMG_2360.png` — 20 screenshots captured during the lab.
- `Wazuh_FIM_Investigation_Report_with_Evidence.pdf` — detailed investigation report with supporting evidence.

## Skills demonstrated
- Security Information and Event Management (SIEM)
- Wazuh monitoring and FIM event review
- Linux command-line operations
- Security event analysis and SOC triage
- Event timeline development
- Evidence interpretation and incident documentation

## Disclaimer
This project was completed in a simulated educational lab environment. Northstar Digital Services is a fictional organisation. All activities and events were generated for practical learning and demonstration purposes.
