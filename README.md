# Suricata IDS Integration with Wazuh SIEM

**ET Open Ruleset Installation and Real-Time Alert Monitoring**

A hands-on home lab demonstrating how to deploy Suricata IDS on Kali Linux, enable the Emerging Threats (ET) Open ruleset, collect EVE JSON events with the Wazuh Agent, and monitor Suricata detections centrally in the Wazuh Dashboard.

> **Lab status:** Completed and validated. A Suricata ET Open detection was recorded in `eve.json` and successfully received by Wazuh.

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Lab Environment](#lab-environment)
- [Architecture](#architecture)
- [Tools and Technologies](#tools-and-technologies)
- [Implementation](#implementation)
- [Detection Validation](#detection-validation)
- [Troubleshooting](#troubleshooting)
- [Key Results](#key-results)
- [Screenshots](#screenshots)
- [Article](#article)
- [Disclaimer](#disclaimer)



## Project Overview

Suricata is an open-source Network Intrusion Detection System (NIDS) that inspects network traffic and generates security events. In this lab, Suricata uses the ET Open ruleset and writes structured events to its EVE JSON log.

The Wazuh Agent on the Kali endpoint monitors that JSON log and forwards events to the Wazuh Manager. The Wazuh Dashboard is then used to search, review, and investigate Suricata alerts.

This project documents a controlled home-lab implementation for learning network security monitoring and SIEM integration. It is not a production deployment guide.

## Objectives

- Install and configure Suricata IDS on Kali Linux.
- Download and enable the Emerging Threats (ET) Open ruleset.
- Validate the Suricata configuration and service.
- Verify EVE JSON event logging.
- Enroll the Kali endpoint with Wazuh.
- Configure the Wazuh Agent to collect `/var/log/suricata/eve.json`.
- Forward Suricata events to the Wazuh Manager.
- Generate controlled test traffic and verify a matching alert in Wazuh.

## Lab Environment

| Component | Lab details |
|---|---|
| IDS endpoint | Kali Linux |
| Suricata | 8.0.8 |
| Wazuh Agent | 4.14.10 |
| Wazuh endpoint name | `kali-agent-01` |
| Ruleset | Emerging Threats (ET) Open |
| Suricata rules file | `/var/lib/suricata/rules/suricata.rules` |
| Suricata EVE log | `/var/log/suricata/eve.json` |
| Wazuh Manager | Wazuh 4.14.10, hosted on AWS |
| Monitored interface | `eth0` (as configured in this lab) |

IP addresses and cloud access details are intentionally not published. Your interface names, addresses, and manager connection settings may differ.

## Architecture

```mermaid
flowchart LR
    A[Test traffic] --> B[Kali Linux endpoint]
    B --> C[Suricata IDS + ET Open rules]
    C --> D[EVE JSON: eve.json]
    D --> E[Wazuh Agent]
    E --> F[Wazuh Manager]
    F --> G[Wazuh Dashboard]
```

## Tools and Technologies

- **Suricata IDS** — network traffic inspection and signature-based detection.
- **Emerging Threats ET Open** — community ruleset used for detection.
- **Kali Linux** — lab endpoint hosting Suricata and the Wazuh Agent.
- **Wazuh Agent and Manager** — log collection, event processing, and centralized monitoring.
- **Wazuh Dashboard** — alert search and investigation.
- **EVE JSON** — structured Suricata event output.

## Implementation

The following summarizes the configuration performed in the lab. Review paths and interface settings before applying these steps on another system.

### 1. Install Suricata and suricata-update

On Kali Linux, install the required packages using APT:

```bash
sudo apt update
sudo apt install suricata suricata-update
```

Verify the installed versions:

```bash
suricata --build-info
suricata-update --version
```

### 2. Enable and download ET Open rules

Enable the ET Open source and download its rules:

```bash
sudo suricata-update enable-source et/open
sudo suricata-update
sudo suricata-update list-sources --enabled
```

The lab rules file is:

```text
/var/lib/suricata/rules/suricata.rules
```

### 3. Configure and validate Suricata

The relevant rules configuration in `/etc/suricata/suricata.yaml` was set to use the downloaded rules:

```yaml
default-rule-path: /var/lib/suricata/rules

rule-files:
  - suricata.rules
```

The monitored interface in this lab was `eth0`. Confirm the correct interface on your own endpoint before using the configuration.

Validate the configuration:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

A successful validation reports that the configuration was successfully loaded.

### 4. Verify Suricata service and EVE JSON logging

Check the service:

```bash
sudo systemctl status suricata
```

Check that the EVE JSON log exists and contains events:

```bash
sudo ls -lh /var/log/suricata/eve.json
sudo tail -n 10 /var/log/suricata/eve.json
```

### 5. Enroll and verify the Wazuh Agent

Install and enroll the Wazuh Agent on the Kali endpoint using the official Wazuh installation instructions for your environment. In this lab, the endpoint appeared in the Wazuh Dashboard as:

```text
kali-agent-01
```

Confirm that the agent is active before continuing.

### 6. Configure Wazuh to collect Suricata logs

Edit the Wazuh Agent configuration:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add the following `localfile` block inside the existing `<ossec_config>` section:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Save the configuration and restart the agent:

```bash
sudo systemctl restart wazuh-agent
sudo systemctl status wazuh-agent
```

### 7. Generate controlled test traffic

The lab used an HTTP request with a test User-Agent string that matched an enabled ET Open rule. Run this only in an authorized lab environment with internet connectivity:

```bash
curl -A "Mozilla/5.0 Nmap NSE" -I --connect-timeout 10 http://example.com/
```

The request is a controlled signature-validation test. It does not run an Nmap scan.

## Detection Validation

Suricata generated the following alert in `/var/log/suricata/eve.json`:

| Field | Observed value |
|---|---|
| Suricata signature | `ET SCAN Possible Nmap User-Agent Observed` |
| Suricata signature ID (SID) | `2024364` |
| Source endpoint | `10.0.2.15` (lab observation) |
| Destination hostname | `example.com` |
| HTTP User-Agent | `Mozilla/5.0 Nmap NSE` |
| Event type | `alert` |

The alert was then visible in Wazuh Threat Hunting with these observed values:

| Field | Observed value |
|---|---|
| Agent | `kali-agent-01` |
| Wazuh rule description | `Suricata: Alert - ET SCAN Possible Nmap User-Agent Observed` |
| Wazuh rule ID | `86601` |
| Wazuh rule level | `3` |

To find Suricata-related events in the Wazuh Dashboard, use this DQL query:

```text
rule.groups:suricata
```

**Verification outcome:** The matching alert in the Wazuh Dashboard confirms that Suricata generated the detection, the event was written to EVE JSON, and the Wazuh Agent forwarded it to the Wazuh Manager.

> Rule IDs, alert descriptions, timestamps, and event details can vary with software versions and rule configuration. The values above are the results observed in this lab.

## Troubleshooting

| Issue | Recommended check |
|---|---|
| `suricata-update: command not found` | Install `suricata-update` using APT. |
| Rules download fails | Check internet connectivity and DNS resolution. |
| Rules file missing | Run `sudo suricata-update`. |
| Configuration test fails | Check YAML indentation, rule paths, and interface configuration. |
| Suricata service fails | Inspect `sudo journalctl -u suricata -n 50 --no-pager`. |
| ET Open not enabled | Run `sudo suricata-update enable-source et/open`. |
| EVE JSON file missing | Verify the `eve-log` output configuration in `suricata.yaml`. |
| Wazuh Agent is disconnected | Verify the Manager address, enrollment, and network connectivity. |
| Wazuh does not collect Suricata logs | Check the JSON `localfile` block and confirm the log path is accessible. |
| No Suricata alerts appear in Wazuh | Confirm EVE alert output and generate traffic that matches an enabled rule. |

## Key Results

- Suricata 8.0.8 was installed and configured on Kali Linux.
- ET Open rules were enabled and loaded.
- Suricata EVE JSON logging was verified.
- The Wazuh Agent collected the Suricata JSON log.
- A matching ET Open detection (SID `2024364`) was generated.
- The corresponding Wazuh alert (rule `86601`, level `3`) was visible in Threat Hunting.

## Screenshots

### 1. Suricata Installation Verification
![Suricata Installation Verification](./01-suricata-installation-verification.PNG)

### 2. Available Suricata Rule Sources
![Available Suricata Rule Sources](./02-available-suricata-rule-sources.PNG)

### 3. Emerging Threats Rules Download
![Emerging Threats Rules Download](./03-emerging-threats-rules-download.PNG)

### 4. Downloaded Suricata Rules Verification
![Downloaded Suricata Rules Verification](./04-downloaded-suricata-rules-verification.PNG)

### 5. Suricata Rules Configuration
![Suricata Rules Configuration](./05-suricata-rules-configuration.PNG)

### 6. Suricata Configuration Validation
![Suricata Configuration Validation](./06-suricata-configuration-validation.PNG)

### 7. Suricata Service Running
![Suricata Service Running](./07-suricata-service-running.PNG)

### 8. Final Suricata Ruleset Verification
![Final Suricata Ruleset Verification](./08-final-suricata-ruleset-verification.PNG)

### 9. Wazuh Agent Connected
![Wazuh Agent Connected](./09-wazuh-agent-connected.PNG)

### 10. Suricata EVE JSON Logging
![Suricata EVE JSON Logging](./10-suricata-eve-json-logging.PNG)

### 11. Wazuh Suricata Log Configuration
![Wazuh Suricata Log Configuration](./11-wazuh-suricata-log-configuration.PNG)

### 12. Wazuh Agent Suricata Log Collection
![Wazuh Agent Suricata Log Collection](./12-wazuh-agent-suricata-log-collection.PNG)

### 13. Suricata Alerts in Wazuh Dashboard
![Suricata Alerts in Wazuh Dashboard](./13-suricata-alerts-in-wazuh-dashboard.PNG)

## Article

For the full walkthrough and lab documentation, read the accompanying Medium article:

[Suricata IDS Integration with Wazuh SIEM: ET Open Ruleset Installation and Real-Time Alert Monitoring](https://faisalcyberx.medium.com/suricata-ids-integration-with-wazuh-siem-et-open-ruleset-installation-and-real-time-alert-0f9c52c6e443)

## Disclaimer

This project was performed in an authorized home-lab environment for educational purposes. Use network monitoring and test traffic only on systems and networks you own or have explicit permission to assess. Review vendor documentation and adapt configurations to your own environment before deployment.
