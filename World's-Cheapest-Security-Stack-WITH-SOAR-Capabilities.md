# World's Cheapest Security Stack WITH SOAR Capabilities

In today's rapidly evolving security landscape, deploying a full-fledged SOAR (Security Orchestration, Automation, and Response) solution can be expensive. However, by combining a set of **open-source tools**, we can achieve a **cost-effective, scalable, and flexible security stack** that covers the entire spectrum of detection, response, and orchestration needs.

## Tools Chosen

This stack leverages the following tools:

- **Ansible** – Automation and orchestration of responses.
- **Suricata** – Network-based Intrusion Detection System (NIDS).
- **Wazuh** – Host-based Intrusion Detection System (HIDS) and SIEM.
- **Grafana** – Visualization and dashboards for security alerts.
- **CrowdSec** – Collaborative IP reputation and threat detection.
- **Python & PowerShell** – Scripting for customized incident response.
- **Jenkins** – Open-source CI/CD for automating playbook updates and security infrastructure changes.

## Overview of the Stack

Here’s how each component works with the others to create a **fully integrated SOAR solution**:

### 1. Ansible
- **Role**: Orchestrates responses to security incidents across the entire stack.
- **Integration**:
    - Triggers incident response playbooks based on alerts from **Wazuh** or **Suricata**.
    - Automatically configures firewall rules using intelligence from **CrowdSec**.
    - Can run **Python** or **PowerShell** scripts on remote systems for investigation and remediation.
    - Integrates with **Jenkins** for automating the deployment and testing of security playbooks.

### 2. Suricata
- **Role**: Network-based Intrusion Detection System (NIDS) that detects malicious network traffic.
- **Integration**:
    - Sends alerts about suspicious network activity to **Wazuh**.
    - Triggers automated responses in **Ansible** based on detected anomalies.
    - Shares detected malicious IP addresses with **CrowdSec** to block repeat offenders.

### 3. Wazuh
- **Role**: Host-based Intrusion Detection System (HIDS) and SIEM.
- **Integration**:
    - Centralized alerting system, collecting logs and security events from **Suricata**, endpoints, and servers.
    - Provides dashboards in **Grafana** for real-time visibility.
    - Sends alert triggers to **Ansible** to automate incident response actions.
    - Works with **Python** or **PowerShell** for deeper investigation and forensic analysis of hosts.

### 4. Grafana
- **Role**: Visualization and monitoring tool that provides real-time dashboards.
- **Integration**:
    - Visualizes security alerts, incident response status, and key metrics from **Wazuh** and **Suricata**.
    - Alerts security teams via email or messaging platforms (e.g., Slack) when incidents occur.
    - Provides historical data to support post-incident reviews and trend analysis.

### 5. CrowdSec
- **Role**: Collaborative threat detection and IP reputation service.
- **Integration**:
    - Receives logs and analysis from **Wazuh** and **Suricata** to detect malicious IPs.
    - Automates the blocking of IP addresses by updating firewall rules through **Ansible**.
    - Shares threat intelligence with the global **CrowdSec** network to improve detection accuracy.

### 6. Python & PowerShell
- **Role**: Scripting languages used for customized incident response tasks.
- **Integration**:
    - Used by **Ansible** to automate custom tasks like forensic data collection (e.g., memory dumps, log retrieval).
    - Enables deeper investigations on Windows (via **PowerShell**) and Linux (via **Python**) systems.
    - Can trigger actions within the SOAR environment based on security incidents detected by **Wazuh** or **Suricata**.

### 7. Jenkins
- **Role**: CI/CD pipeline tool for automating the testing and deployment of security playbooks and configurations.
- **Integration**:
    - Automates the deployment of updated **Ansible** playbooks or **Python/PowerShell** scripts.
    - Ensures that security configurations are automatically updated based on new threat intelligence.
    - Runs tests on security playbooks to ensure they operate as expected before deployment.

---

## Matrix of Tool Interactions

Below is a matrix showing the interactions between the tools in the stack:

| Tool         | Ansible | Suricata | Wazuh  | Grafana | CrowdSec | Python/PowerShell | Jenkins |
|--------------|---------|----------|--------|---------|----------|-------------------|---------|
| **Ansible**  |   --    |   Yes    |  Yes   |   No    |   Yes    |       Yes         |   Yes   |
| **Suricata** |   Yes   |    --    |  Yes   |   Yes   |   Yes    |       No          |   No    |
| **Wazuh**    |   Yes   |   Yes    |   --   |   Yes   |   Yes    |       Yes         |   No    |
| **Grafana**  |   No    |   Yes    |  Yes   |   --    |   No     |       No          |   No    |
| **CrowdSec** |   Yes   |   Yes    |  Yes   |   No    |   --     |       No          |   No    |
| **Python/PowerShell** | Yes | No  | Yes   |   No    |   No     |       --          |   Yes   |
| **Jenkins**  |   Yes   |   No     |  No    |   No    |   No     |       Yes         |   --    |

---

## Workflow Example: Incident Response

### Step 1: Detection
- **Suricata** detects suspicious network traffic, such as a port scan or DDoS attempt.
- **Wazuh** aggregates logs from endpoints, detecting a potential malware infection based on abnormal process behavior.

### Step 2: Alerting
- **Wazuh** sends an alert to **Ansible**, which triggers a playbook to isolate the affected host.
- **CrowdSec** flags the IP involved in the network traffic as potentially malicious, and updates the firewall via **Ansible**.

### Step 3: Automated Response
- **Ansible** runs **Python** scripts to gather forensic evidence from the compromised host, such as logs, memory dumps, and process lists.
- **Ansible** updates firewall rules to block the malicious IP detected by **CrowdSec**.

### Step 4: Visualization & Reporting
- **Grafana** displays real-time dashboards showing the incident response actions and network traffic analysis.
- **Jenkins** ensures that any new playbook or script updates are tested and deployed automatically, ensuring quick response to new threats.

---

## SOAR Stack Tool Relationships Visualization


```WORK IN PROGRESS```

## Explanation of the Visualization:

- **Ansible** overlaps with **Suricata**, **Wazuh**, **CrowdSec**, **Python/PowerShell**, and **Jenkins** because it orchestrates automation and response actions across all of these tools.
  
- **Suricata** overlaps with **Ansible**, **Wazuh**, **CrowdSec**, and **Grafana** because it provides network intrusion detection that integrates with these tools for alerting, visualization, and response.
  
- **Wazuh** overlaps with **Ansible**, **Suricata**, **CrowdSec**, **Grafana**, and **Python/PowerShell** because it acts as the central SIEM, forwarding alerts to these systems for action and visualization.
  
- **Grafana** overlaps with **Suricata** and **Wazuh** because it visualizes data and alerts collected from these sources.
  
- **CrowdSec** overlaps with **Ansible**, **Suricata**, and **Wazuh** by sharing reputation data and automating IP blocklists via Ansible.
  
- **Python/PowerShell** overlaps with **Ansible**, **Wazuh**, and **Jenkins** because it's used for custom incident response tasks and automations.
  
- **Jenkins** overlaps with **Ansible** and **Python/PowerShell** because it automates playbook testing, deployments, and script updates for incident response.

[[Directory Structure - WCSS]]
[[Ansible - inventory]]
[[Ansible - hosts.ini]]
[[Ansible - response_playbook.yml]]
[[Ansible - setup_playbook.yml]]
[[Ansible - ansible.cfg]]

[[Suricata - suricata.yaml]]
[[Suricata - custom.rules]]

[[Wazuh - ossec.conf]]
[[Wazuh - custom_rules.xml]]

[[Grafana - grafana.ini]]

[[CrowdSec - config.yaml]]
[[CrowdSec - mycollection.yaml]]

[[Scripts Dir - incident_response.py]]
[[Scripts Dir - resonse_script.ps1]]

[[Jenikins - Jenkinsfile]]

[[Logs - response.log]]