# Splunk Dataset Analysis – Security Investigation

## Project Overview

This project documents a cybersecurity investigation conducted using **Splunk Enterprise** and security-related datasets provided by 1337Corp.

The objective was to investigate network and system activity, identify potentially suspicious events, correlate relevant log entries, and determine whether the observed behavior warranted further security investigation.

The analysis was presented as a structured security investigation, emphasizing evidence collection, event correlation, and analytical reasoning rather than simply demonstrating Splunk functionality.

## Objectives

- Analyze multiple security-related datasets using Splunk.
- Identify unusual network traffic and potentially suspicious system activity.
- Develop SPL queries to filter, correlate, and investigate log events.
- Establish a timeline of relevant security events.
- Evaluate indicators of compromise while distinguishing confirmed findings from unverified suspicions.
- Document investigative findings and their potential cybersecurity implications.

## Tools & Technologies

- **Splunk Enterprise** – Log ingestion, searching, filtering, and event analysis
- **Search Processing Language (SPL)** – Query development and investigation
- **Windows / System Logs** – Account activity and system event analysis
- **Firewall Logs** – Network traffic and connection analysis
- **VirusTotal** – External IP reputation research
- **AbuseIPDB** – Threat intelligence and IP reputation research

## Datasets

The investigation utilized four datasets supplied as part of the 1337Corp security investigation exercise.

The analysis included:
- Firewall and network traffic logs
- System activity and event logs
- Authentication and account-related activity
- Additional security telemetry for investigative correlation

## Investigation Methodology

The investigation followed a structured workflow:

1. **Dataset Validation** – Inspected ingested data, field structures, timestamps, and available event information.
2. **Timestamp Correction** – Identified discrepancies between Splunk ingestion timestamps and timestamps embedded within the source data. Corrected the search-time interpretation to reconstruct the original event timeline.
3. **Baseline Analysis** – Established an understanding of normal recorded activity before investigating anomalies.
4. **Threat Hunting** – Developed SPL queries to identify unusual account activity, outbound network connections, and potentially suspicious events.
5. **Event Correlation** – Compared system and network activity to identify possible relationships between events.
6. **Threat Intelligence Research** – Evaluated external IP addresses using available reputation and threat intelligence resources.
7. **Findings & Assessment** – Documented relevant evidence, evaluated its significance, and identified areas requiring additional investigation.

## Key Findings

### Local Account Creation

- A local account named `ADM1N` was created on `TestSystem1`.
- The account was created by user `PCannon`.
- The event was recorded on April 2, 2019, at approximately 14:16:43.
- Subsequent account activity was investigated to determine whether the account's behavior was consistent with legitimate administration or potentially unauthorized activity.

### FTP Activity & Outbound Network Traffic

- Firewall logs revealed a substantial outbound data transfer involving internal IP `10.1.5.100` and external IP `74.68.211.171`.
- Approximately 1.26 GB of outbound traffic was recorded over port 20.
- Related system and FTP activity was examined to determine whether the events could be correlated.
- The relationship between the internal IP address and `TestSystem1` was not conclusively established.

### Threat Intelligence Assessment

- External IP reputation checks were conducted using VirusTotal and AbuseIPDB.
- The available reputation data did not independently establish that the destination was malicious.
- The observed network activity was treated as an investigative lead rather than definitive evidence of compromise.

## Conclusion

This investigation demonstrated how Splunk can be used to examine security telemetry, identify anomalous activity, and reconstruct an event timeline from multiple sources.

The analysis identified several events of potential security interest, including local account creation, FTP activity, and unusually large outbound network traffic.

However, identifying anomalous behavior does not automatically establish malicious intent. Additional endpoint telemetry, network context, asset identification, and user activity records would be needed to conclusively determine whether the observed events represented legitimate activity or a security incident.

The project reinforced the importance of evidence-based threat hunting, log correlation, and careful interpretation of security events.

## Skills Demonstrated

- Splunk Enterprise log analysis
- SPL query development
- Security event investigation
- Firewall and network traffic analysis
- Event correlation and timeline reconstruction
- Threat intelligence research
- Anomaly detection and threat hunting
- Incident investigation and documentation
- Analytical reasoning and evidence-based assessment

## Portfolio Presentation

This investigation was also developed into a technical presentation documenting the investigation process, supporting evidence, key findings, and cybersecurity implications.


