Scenario Title: Large-Scale Phishing Attack Involving Compromised Credentials and Malware
Incident Overview:

Your organization has detected a large-scale phishing campaign that successfully targeted multiple employees. The phishing emails contain links to malicious websites that distribute malware and trick users into entering their corporate credentials.

The SIEM (e.g., Splunk, QRadar) has flagged multiple incidents of suspicious email activity, unusual login attempts from various locations, and malware alerts from endpoint detection systems (CrowdStrike). The incident response (IR) team needs to quickly triage the phishing emails, extract key indicators of compromise (IOCs), verify whether any credentials have been compromised, and detect if any malicious activity or malware infections have occurred.

The sheer scale of the incident (hundreds of users) and the complexity of managing phishing emails, compromised credentials, and malware analysis require an automated solution. The team will need a Python script that automates several steps in the response process.

Python Script Requirements:
This complex Python script would perform the following tasks:

Extract and Analyze Phishing Emails:

Parse emails to extract links (URLs), email headers, and attachments.
Check URLs and attachments against multiple Threat Intelligence feeds (e.g., VirusTotal, Proofpoint) to identify known malicious indicators.
Verify Compromised Credentials:

Automatically cross-check affected users' credentials against internal logs for unusual login attempts (e.g., failed logins, logins from unexpected IP addresses or geolocations).
Query the company's cloud-based authentication service (e.g., Okta, Azure AD) for suspicious login patterns, such as multiple attempts from different geographic locations in a short time span.
Endpoint Malware Detection:

Query endpoint detection and response (EDR) tools (e.g., CrowdStrike) to check for malware activity on any affected endpoints. This includes verifying file hashes and process behaviors identified as suspicious from the phishing emails.
Automate Malware Removal and Account Locking:

If malware is confirmed on an endpoint, trigger CrowdStrike or another EDR solution to automatically isolate and remediate the compromised system.
If compromised credentials are detected, automatically lock the user’s account and notify the user and the security team.
Generate Incident Reports:

Summarize the IOCs and actions taken (e.g., URLs, file hashes, locked accounts, isolated endpoints) into a report.
Log the entire process in the ticketing system (e.g., ServiceNow, Jira, or RequestTracker).