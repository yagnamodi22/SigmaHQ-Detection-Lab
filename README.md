# SigmaHQ Detection Engineering Lab

## Project Overview

A hands-on cybersecurity detection engineering
project focused on developing Sigma rules,
converting them into Lucene queries, integrating
custom detection rules with Wazuh, and validating
security alerts using Windows endpoint events.

## Project Objectives

- Develop custom Sigma detection rules.
- Collect Windows Security and Sysmon logs.
- Convert Sigma rules into Lucene queries.
- Develop a custom Wazuh processing pipeline.
- Integrate custom XML rules with Wazuh.
- Simulate and detect security events.
- Map detections to MITRE ATT&CK techniques.

## Tools and Technologies

- SigmaHQ
- Sigma CLI
- Wazuh SIEM
- Windows Sysmon
- Windows Event Viewer
- Windows PowerShell
- Ubuntu Linux
- VMware Workstation
- Lucene
- YAML
- XML
- MITRE ATT&CK

## Detection Architecture

Windows Endpoint
    |
    v
Windows Security Logs / Sysmon
    |
    v
Wazuh Agent
    |
    v
Wazuh Manager
    |
    v
Custom Detection Rules
    |
    v
Wazuh Indexer
    |
    v
Wazuh Dashboard

## Implemented Detection Rules

| Detection | Rule ID | Level | MITRE ATT&CK |
|---|---|---|---|
| Encoded PowerShell Execution | 100101 | 12 | T1059.001 |
| Local User Account Creation | 100102 | 8 | T1136.001 |
| Local Administrators Group Modification | 100103 | 12 | T1098 |

## Detection Engineering Workflow

1. Identify suspicious endpoint activity.
2. Develop Sigma rules in YAML format.
3. Validate rules using Sigma CLI.
4. Configure field mappings.
5. Convert Sigma rules into Lucene queries.
6. Develop corresponding Wazuh XML rules.
7. Validate Wazuh configuration.
8. Generate controlled test events.
9. Investigate alerts in Wazuh Dashboard.
10. Verify MITRE ATT&CK mappings.

## Repository Structure

- rules/ - Custom Sigma detection rules
- converted-rules/ - Converted Lucene queries
- pipelines/ - Wazuh field mapping pipeline
- wazuh-rules/ - Custom Wazuh XML rules
- screenshots/ - Project evidence
- documentation/ - Project documentation

## Testing Results

All three custom detection rules successfully
generated alerts in the Wazuh Dashboard during
controlled testing.

- Encoded PowerShell Execution: Passed
- Local User Account Creation: Passed
- Administrators Group Modification: Passed

## Technical Challenges

During implementation, the installed Wazuh MITRE
ATT&CK database did not recognize T1098.007.

The Wazuh rule was updated to use the supported
parent technique T1098 (Account Manipulation).
The updated mapping was successfully verified
through a fresh detection event.

## Skills Demonstrated

- Detection Engineering
- SIEM Rule Development
- Threat Hunting
- Windows Event Log Analysis
- Sigma Rule Development
- Wazuh Integration
- MITRE ATT&CK Mapping
- Security Alert Validation
- Detection Troubleshooting

## Disclaimer

This project was developed for educational and
defensive cybersecurity purposes. All tests
were performed in an authorized lab environment.

## Author

Yagna Modi
M.Tech Cybersecurity Student

## Project Screenshots

### 1. Project Directory Structure

![Project Structure](screenshots/01_Environment_Setup/04_Project_Directory_Structure.png)

### 2. Custom Wazuh Processing Pipeline

![Processing Pipeline](screenshots/04_Rule_Conversion/36_Updated_Wazuh_Processing_Pipeline.png)

### 3. Custom Wazuh Rules Verification

![Wazuh Rules](screenshots/05_Wazuh_Integration/Final_Wazuh_Rules_Verification.png)

### 4. Encoded PowerShell Detection

![PowerShell Detection](screenshots/06_Detection_Testing/19_Custom_Sigma_Wazuh_Alert.png)

### 5. Windows User Account Creation Detection

![User Creation Detection](screenshots/06_Detection_Testing/31_Custom_User_Creation_Alert.png)

### 6. Local Administrators Group Modification Detection

![Admin Group Detection](screenshots/06_Detection_Testing/49_Custom_Admin_Group_Detection_Alert.png)

### 7. Final MITRE ATT&CK Mapping

![MITRE ATT&CK Mapping](screenshots/07_MITRE_ATTACK_Mapping/54_Final_Validated_Sigma_Detection_Mapping.png)

