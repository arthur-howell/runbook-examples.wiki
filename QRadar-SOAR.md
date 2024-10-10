# QRadar SOAR Malware Detection and Remediation Runbook

## Overview
This runbook details the steps taken in **QRadar SOAR** to automate the detection, isolation, remediation, documentation, and review process for a malware incident detected in the organization. The steps describe the entire incident lifecycle, from initial detection via a SIEM (QRadar) to post-incident review.

---

## 1. SIEM Detection

### Trigger:
- **Event**: Malware detected via QRadar SIEM.
- **Input**: QRadar SIEM generates an alert for suspicious activity such as malware on an endpoint or unusual network behavior.

### Actions:
- **Triage Alert**:
   1. QRadar SOAR automatically ingests the alert from QRadar SIEM.
   2. Security Analyst reviews the alert details in QRadar SOAR, including source IP, affected endpoint, and the malware signature.
   3. QRadar SOAR assigns the event severity and confidence score.

### Output:
Confirmation of malware-related activity requiring further investigation.

---

## 2. Threat Intelligence Corroboration

### Trigger:
- **Event**: Cross-checking the detection with Threat Intelligence feeds.

### Actions:
- **Threat Intel Query**:
   1. QRadar SOAR queries Threat Intelligence feeds (e.g., IBM X-Force, VirusTotal, CrowdStrike) to gather intelligence on the file hash, URLs, or IP addresses involved.
   2. QRadar SOAR enriches the alert with the findings from Threat Intelligence.

- **Corroborate Data**:
   1. QRadar SOAR checks if the malware is classified as malicious based on Threat Intelligence data.
   2. If confirmed as malicious, proceed to the next step to isolate the endpoint.

### Output:
Confirmed malware threat based on Threat Intelligence data.

---

## 3. Isolate the Endpoint (CrowdStrike)

### Trigger:
- **Event**: The malware is confirmed to be malicious.

### Actions:
- **Isolate the Affected Endpoint**:
   1. QRadar SOAR triggers **CrowdStrike** to isolate the infected endpoint to prevent further spread.
   2. The endpoint is restricted to only allow necessary communication for remediation.

- **Generate CrowdStrike Report**:
   1. QRadar SOAR retrieves the CrowdStrike report detailing the malware, affected files, processes, and user activity.

### Output:
Endpoint is isolated, and a report on malware activity is generated for further analysis.

---

## 4. Malware Removal (CrowdStrike)

### Trigger:
- **Event**: The endpoint has been isolated and is ready for remediation.

### Actions:
- **Use CrowdStrike Remediation Tools**:
   1. QRadar SOAR triggers **CrowdStrike** to automatically execute the malware removal process.
   2. A full system scan is performed to ensure no residual malware remains.

- **Unisolate the Endpoint**:
   1. Once remediation is complete, QRadar SOAR triggers **CrowdStrike** to unisolate the endpoint and restore network connectivity.

### Output:
Malware is removed, and the endpoint is restored to operational status.

---

## 5. Documentation in RequestTracker (RT)

### Trigger:
- **Event**: Malware has been successfully removed from the endpoint.

### Actions:
- **Create or Update a Ticket in RequestTracker**:
   1. QRadar SOAR automatically creates or updates a ticket in **RequestTracker** (RT).
   2. The ticket documents the entire incident lifecycle, including:
      - SIEM alert
      - Threat Intelligence corroboration
      - CrowdStrike actions (isolation/removal)
      - Endpoint status

- **Tag Incident for Review**:
   1. QRadar SOAR assigns the RT ticket to the appropriate team for post-incident review.

### Output:
Incident ticket is created or updated in RT, and the event is tagged for review.

---

## 6. Notify the Security Team

### Trigger:
- **Event**: Malware has been removed, and the incident is documented.

### Actions:
- **Send an Email to Security Team**:
   1. QRadar SOAR automatically sends an email to `security@company.com` with details of the malware detection and remediation.
   2. Key details such as the QRadar SIEM alert ID, Threat Intelligence findings, CrowdStrike actions, and RT ticket number are included.
   3. QRadar SOAR schedules a post-incident review meeting with all stakeholders.

### Example Email:
```
Subject: Malware Incident: Remediation Complete - Post-Incident Review Scheduled

Hi Team,

A malware threat was detected on endpoint [hostname] and corroborated via Threat Intelligence feeds (IBM X-Force, CrowdStrike). The malware has been successfully removed using CrowdStrike, and the endpoint has been restored to operational status.

Key Details:

QRadar SIEM Alert ID: [ID]
Endpoint: [hostname/IP]
Malware: [Malware Name/Hash]
RequestTracker Ticket: [RT Ticket Number]
A post-incident review meeting has been scheduled for [Date/Time] to discuss the event and any follow-up actions.

Best regards,
[Your Name]
Security Operations Team
```

### Output:
Notification sent to the security team, and a review meeting is scheduled.

---

## 7. Post-Incident Review

### Trigger:
- **Event**: Post-incident meeting to review actions.

### Actions:
- **Incident Review**:
   1. QRadar SOAR facilitates the post-incident review meeting with relevant data from the QRadar SIEM, CrowdStrike, and Threat Intelligence feeds.
   2. The team reviews the incident's root cause, remediation effectiveness, and response time.

- **Lessons Learned**:
   1. Document improvements for future response procedures in **QRadar SOAR** playbooks.
   2. Update workflows and enrich Threat Intelligence feeds where necessary.

- **Close the Ticket**:
   1. Once the review is completed, QRadar SOAR automatically closes the RT ticket.

### Output:
Review completed, ticket closed, and process improvements documented in QRadar SOAR.

---

## Workflow Summary:
- **Detection**: QRadar SIEM alert triggers investigation in QRadar SOAR.
- **Corroboration**: Threat Intelligence confirms the malware via QRadar SOAR integrations.
- **Isolation**: Endpoint is isolated using CrowdStrike through QRadar SOAR orchestration.
- **Removal**: Malware is removed and the endpoint is unisolated using CrowdStrike via QRadar SOAR.
- **Documentation**: Incident is documented in RequestTracker through QRadar SOAR.
- **Notification**: Security team is notified via email, and a post-incident review is scheduled.
- **Review**: Incident is reviewed, lessons are documented, and workflows are improved in QRadar SOAR.