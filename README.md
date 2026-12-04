# Automated SOC Triage & Incident Response Pipeline (Wazuh + Shuffle + VirusTotal + TheHive)

## Overview
Security Operations Center (SOC) analysts routinely handle repetitive Tier-1 alert triage—extracting indicators from SIEM alerts, checking threat intelligence reputation, logging structured incidents, and notifying analysts. This project implements an automated **Security Orchestration, Automation, and Response (SOAR)** workflow hosted on an **AWS EC2 Ubuntu** environment (`ip-172-31-17-26`) to automate detection-to-notification handling for simulated **Mimikatz** credential-access activity.

## Architecture & Data Flow
1. **Detection (Wazuh SIEM):** Custom rule `100200` triggers on simulated Mimikatz credential-access telemetry and sends the alert JSON via webhook to Shuffle.
2. **Indicator Extraction (Regex):** A Shuffle regex step extracts the 64-character SHA-256 file hash (`\b([0-9a-fA-F]{64})\b`) from the raw alert data.
3. **Threat Intelligence Enrichment (VirusTotal):** Shuffle queries VirusTotal using the extracted SHA-256 hash to check reputation and detection history.
4. **Incident Alert Creation (TheHive 5 REST API):** Shuffle sends an authenticated `HTTP POST` request to `http://<EC2_PUBLIC_IP>:9000/api/v1/alert` to create a structured, tagged alert inside organization `SOC-Lab`.
5. **Analyst Notification (Email):** After alert creation succeeds, Shuffle dispatches an email containing the host name, rule ID, SHA-256 hash, VirusTotal result, and TheHive portal URL.

## System Components
* **SIEM & Telemetry:** Wazuh Manager, Sysmon, OSSEC (Ubuntu on AWS EC2)
* **SOAR Orchestration:** Shuffle.io
* **Threat Intelligence:** VirusTotal API
* **Incident Response Platform:** TheHive 5 & Cassandra (Docker containers listening on port `9000`)
* **Notification Layer:** SMTP / Email node in Shuffle

## Step-by-Step Implementation Summary

### 1. Alert Trigger & Webhook Ingestion
* Configured a Shuffle webhook listener to receive incoming alert payloads from Wazuh when rule `100200` fires on host `ip-172-31-17-26`.
* Validated incoming JSON fields and test data, including sample SHA-256 hash `c5a6fb7ed160ff630188a095ff6c2212f45fc826de87c2dbfebfd03db3a1adc8`.

### 2. SHA-256 Extraction with Regex
* Used a regular expression pattern (`\b([0-9a-fA-F]{64})\b`) to match a standalone 64-character hexadecimal string and isolate the SHA-256 indicator for downstream enrichment.

### 3. Threat Intelligence Lookup (VirusTotal)
* Passed the extracted SHA-256 hash into the VirusTotal lookup step.
* For the synthetic test hash, VirusTotal returned `404 NotFoundError`—indicating no prior public submission record. In SOC triage, an unknown hash tied to credential-access telemetry is treated as high-risk/unseen and requires investigation rather than dismissal.

### 4. Direct REST API Alert Creation in TheHive 5
* Verified TheHive (`thehive` and `hive-cassandra`) containers were running and listening on port `9000` on the EC2 host (`13.51.6.60`).
* Replaced a failing built-in TheHive action wrapper (`post_create_alert() got an unexpected keyword argument 'sour...'`) with a direct `HTTP POST` call to `/api/v1/alert`.
* Configured request headers (`Authorization: Bearer <THEHIVE_API_KEY>` and `Content-Type: application/json`) and JSON body fields (`title`, `description`, `type`, `source`, `sourceRef`, `severity`, and `tags`) targeting organization `SOC-Lab`.

### 5. Automated Email Alerting
* Connected an Email node downstream of the TheHive alert creation step.
* Configured the subject (`Mimikatz Alert - Rule 100200`) and body with the affected host, rule ID, SHA-256 hash, VirusTotal status, and link to TheHive (`http://13.51.6.60:9000`), and verified end-to-end delivery.

## Key Troubleshooting & Engineering Lessons
* **Network Reachability (`ConnectTimeout`):** Checked EC2 public IP, security group inbound rules on port `9000`, host firewall status, and container port bindings so Shuffle could reach TheHive.
* **Connector Wrapper Bug:** Identified a parameter mismatch in Shuffle's native TheHive node and moved to a direct REST API `POST` request for full control over headers and payload fields.
* **Authentication (`401`) & Header Hygiene:** Verified the API key directly against TheHive via `curl`, confirmed organization membership in `SOC-Lab`, added the `Authorization: Bearer` header, and cleared leftover Basic Auth and proxy values (`192.168.0.1:8080`) in the HTTP node.
* **Alert Deduplication (`400 CreateError`):** Handled TheHive's duplicate `sourceRef` rejection (`Alert ... already exists in organisation SOC-Lab`) by using unique/dynamic `sourceRef` values across test runs.
