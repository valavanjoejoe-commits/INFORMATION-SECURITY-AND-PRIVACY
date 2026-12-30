
# NEXAPAY – DIGITAL BANKING AND PAYMENTS SECURITY ARCHITECTURE

## Project Overview

NexaPay is a fintech organisation that provides digital banking and payment services to approximately 2 million customers through mobile applications, web portals and payment-gateway APIs.

This project focuses on developing an integrated information security framework to protect customer information, financial transactions, employee devices and digital services from cyber threats.

# TASK 1 – SECURITY REQUIREMENTS AND ARCHITECTURE BLUEPRINT

## 1.1 Security Requirements

The following security requirements are identified for NexaPay:

1. Authentication – Verify user identities using secure login and Multi-Factor Authentication (MFA).
2. Access Control – Restrict employees to authorised information and resources.
3. Data Encryption – Protect sensitive information during storage and transmission.
4. Data Integrity – Prevent unauthorised modification of financial transactions.
5. Availability – Ensure continuous access to banking services.
6. Monitoring – Monitor suspicious activities and security incidents.
7. Backup and Recovery – Maintain backups to recover from ransomware and system failures.
8. Compliance – Follow applicable financial and data protection regulations.

## 1.2 Identification of Six Assets

| Asset | Owner | Threats | Protection Constraints |
|---|---|---|---|
| Customer PII Database | Data Protection Officer | Data theft, insider attacks | High privacy requirements |
| Payment-Gateway API | API Security Team | API abuse, replay attacks | High traffic handling |
| Transaction Ledger | Finance and IT Team | Ransomware, data alteration | High integrity requirements |
| Public Website | Web Administration Team | DDoS, SQL injection | Public accessibility |
| Employee Laptops | IT Administration Team | Phishing, malware | 1,200 devices to manage |
| Audit Logs | Security Operations Team | Log deletion, modification | Reliable record keeping |

## 1.3 Asset-versus-CIA Priority Matrix

CIA stands for Confidentiality, Integrity and Availability.

| Asset | Confidentiality | Integrity | Availability |
|---|---|---|---|
| Customer PII Database | High | High | High |
| Payment-Gateway API | High | High | High |
| Transaction Ledger | High | High | High |
| Public Website | Low | High | High |
| Employee Laptops | High | Medium | Medium |
| Audit Logs | High | High | Medium |

### Justification

1. Customer PII Database: Customer information must remain private, accurate and accessible.
2. Payment-Gateway API: Payment information must be protected against disclosure, modification and service interruption.
3. Transaction Ledger: Financial records require high confidentiality, integrity and availability.
4. Public Website: Public information has low confidentiality requirements, but integrity and availability are important.
5. Employee Laptops: Employee credentials and business information must be protected.
6. Audit Logs: Logs contain sensitive security information and must remain accurate and protected.

## 1.4 Security Architecture Blueprint

The proposed security architecture follows the Defence in Depth approach.

### Preventive Controls
- Firewall
- Web Application Firewall (WAF)
- Multi-Factor Authentication (MFA)
- Data Encryption
- Role-Based Access Control (RBAC)
- Endpoint Protection

### Detective Controls
- Intrusion Detection System (IDS)
- Security Information and Event Management (SIEM)
- Log Monitoring
- Suspicious Activity Detection
- Security Alerts

### Corrective Controls
- Incident Response Plan
- Data Backup and Recovery
- Malware Removal
- System Restoration
- Security Patch Management

### Security Monitoring

Centralised security monitoring collects information from all NexaPay assets. It identifies suspicious activities, generates alerts and supports incident response.

### Architecture Workflow

Security Policies
        |
        v
Preventive Controls
        |
        v
NexaPay Platform Assets
        |
        v
Detective Controls
        |
        v
Security Monitoring
        |
        v
Corrective Controls
        |
        v
System Recovery and Improvement

## 1.5 Enquiry Questions

1. Which NexaPay asset has the highest annual financial risk?
2. How many accounts could be compromised without MFA compared with MFA?
3. Which security controls provide the best protection against phishing?
4. How can NexaPay prevent denial-of-service attacks?
5. How can transaction integrity be maintained?
6. What is the estimated cost of implementing the proposed security controls?

## 1.6 Acceptance Criteria

1. All six assets must be classified according to CIA requirements.
2. All identified security incidents must be correctly classified.
3. MFA must be implemented for privileged and customer authentication where appropriate.
4. Sensitive information must be encrypted during storage and transmission.
5. Suspicious activities must be detected and recorded.
6. Backup and recovery mechanisms must be tested.
7. Security controls must support expansion across multiple regions.

## 1.7 Rationale

The Defence in Depth approach is selected because a single security control cannot protect the entire platform. Multiple security layers reduce the possibility of one security failure exposing all NexaPay assets.

# TASK 2 – CLASSIFY SECURITY ATTACKS AND MAP THEM TO SECURITY GOALS

## 2.1 Introduction

A security attack is an attempt to compromise the confidentiality, integrity or availability of an information system.

Security attacks are classified into two major categories:

1. Passive Attacks
2. Active Attacks

### Passive Attacks

Passive attacks involve monitoring or observing information without changing it.

Examples:
- Eavesdropping
- Traffic Analysis
- Network Sniffing

### Active Attacks

Active attacks involve modifying, deleting, inserting or disrupting information or services.

Examples:
- Replay Attacks
- Ransomware
- Data Modification
- Denial-of-Service Attacks

## 2.2 Classification of Six Security Incidents

| No. | Incident | Classification | Attack Type |
|---|---|---|---|
| 1 | Sniffing unencrypted café Wi-Fi traffic | Passive | Eavesdropping |
| 2 | Alteration of beneficiary account number in transit | Active | Data Modification / Man-in-the-Middle |
| 3 | Fake login page harvesting credentials | Active | Phishing |
| 4 | Ransomware encrypting ledger servers | Active | Ransomware Attack |
| 5 | Re-submission of captured payment request | Active | Replay Attack |
| 6 | Support employee reading records outside their role | Passive | Insider Snooping |

## 2.3 Security Goals and X.800 Security Services

The X.800 security architecture defines security services that protect information and communication systems.

| Incident | Security Goal Violated | Security Service |
|---|---|---|
| Wi-Fi Sniffing | Confidentiality | Data Confidentiality |
| Beneficiary Alteration | Integrity | Data Integrity |
| Fake Login Page | Authentication | Authentication |
| Ransomware | Availability | Availability |
| Replay Payment Request | Integrity | Data Integrity and Authentication |
| Employee Reading Unauthorised Records | Confidentiality | Access Control |

### Explanation of Security Services

1. Data Confidentiality: Prevents unauthorised users from accessing sensitive information.

2. Data Integrity: Ensures information is not modified without authorisation.

3. Authentication: Confirms the identity of users and systems.

4. Access Control: Ensures users can access only permitted resources.

5. Availability: Ensures services remain accessible whenever required.

## 2.4 Difference Between Security Services, Attacks and Mechanisms

| Category | Meaning | NexaPay Example |
|---|---|---|
| Security Service | Protection provided to a system | Data Confidentiality |
| Security Attack | Action that compromises security | Phishing |
| Security Mechanism | Technique used to provide protection | MFA and Encryption |

### Example

A hacker attempts to steal customer passwords through phishing.

- Attack: Phishing
- Security Service: Authentication
- Security Mechanism: MFA and phishing-resistant authentication

## 2.5 Malware Classification

Malware refers to malicious software designed to damage, disrupt or gain unauthorised access to systems.

| Malware | Description | NexaPay Impact |
|---|---|---|
| Virus | Attaches to files and spreads when executed | Damages employee files |
| Worm | Self-replicates across systems | Spreads through networks |
| Trojan | Pretends to be legitimate software | Steals login credentials |
| Ransomware | Encrypts files and demands payment | Disrupts transaction systems |
| Spyware | Secretly collects information | Steals customer information |
| Rootkit | Hides malicious activity | Provides concealed access |

### Recommended Malware Protection

- Endpoint Detection and Response (EDR)
- Anti-malware Software
- Network Segmentation
- Regular Security Updates
- Data Backups
- Continuous Monitoring

## 2.6 Python-Based Security Incident Lookup

The following Python program classifies security incidents based on their incident tags.

### Program

```python
# NexaPay Security Incident Lookup

incident_data = {
    "SNIFFING": [
        "Passive",
        "Eavesdropping",
        "Confidentiality",
        "Data Confidentiality"
    ],

    "ALTERATION": [
        "Active",
        "Data Modification",
        "Integrity",
        "Data Integrity"
    ],

    "PHISHING": [
        "Active",
        "Credential Theft",
        "Authentication",
        "Authentication"
    ],

    "RANSOMWARE": [
        "Active",
        "Ransomware",
        "Availability",
        "Availability"
    ],

    "REPLAY": [
        "Active",
        "Replay Attack",
        "Integrity",
        "Data Integrity"
    ],

    "INSIDER": [
        "Passive",
        "Unauthorised Disclosure",
        "Confidentiality",
        "Access Control"
    ]
}

def lookup(tag):

    tag = tag.upper()

    if tag in incident_data:

        result = incident_data[tag]

        print("Attack Class:", result[0])
        print("Attack Type:", result[1])
        print("Security Goal:", result[2])
        print("Security Service:", result[3])

    else:

        print("Unknown or Ambiguous Incident")
        print("Manual Security Investigation Required.")

# Testing the incidents

tags = [
    "SNIFFING",
    "ALTERATION",
    "PHISHING",
    "RANSOMWARE",
    "REPLAY",
    "INSIDER",
    "UNKNOWN"
]

for tag in tags:

    print("\nIncident:", tag)
    lookup(tag)
```

## 2.7 Testing the Lookup Program

| Test No. | Input Tag | Expected Result | Status |
|---|---|---|---|
| 1 | SNIFFING | Passive - Confidentiality | Pass |
| 2 | ALTERATION | Active - Integrity | Pass |
| 3 | PHISHING | Active - Authentication | Pass |
| 4 | RANSOMWARE | Active - Availability | Pass |
| 5 | REPLAY | Active - Integrity | Pass |
| 6 | INSIDER | Passive - Confidentiality | Pass |
| 7 | UNKNOWN | Manual Investigation | Pass |

### Handling Ambiguous Incidents

If an incident does not match any predefined tag, the program displays:

"Unknown or Ambiguous Incident - Manual Security Investigation Required."

For example, if an employee accesses customer information and modifies it without permission, the incident violates both confidentiality and integrity.

Therefore, manual investigation is required before assigning the final classification.

## 2.8 Conclusion

The NexaPay security architecture uses the CIA triad, security policies, preventive controls, detective controls and corrective controls to protect its digital banking environment.

Task 1 identifies important assets and establishes security requirements.

Task 2 classifies cybersecurity attacks and malware and maps incidents to security goals and X.800 security services.

The Python lookup program provides a simple and reproducible method for classifying known security incidents.

Together, these components create a foundation for a scalable and reliable information security framework.

## Technologies Used

- Python
- GitHub
- Markdown
- Information Security Principles
- X.800 Security Architecture

## Project Status

Task 1 - Completed

Task 2 - Completed

Future Tasks - Risk Assessment, Phishing and DDoS Modelling, Security Control Selection and Experimental Validation.
