# Cybersecurity Cross-Reference

This document provides a high-level cross-reference between:

- OSFI E-21 (Operational Risk Management and Resilience)
- ISO/IEC 27001:2022 Annex A
- SOC 2 Trust Services Criteria (Common Criteria)
- NIST Cybersecurity Framework (CSF 2.0)

Note: This is an interpretive mapping to support gap assessment and control alignment. It is not a substitute for the full text of each standard.

## Cross-Reference Matrix

| Control Theme | OSFI E-21 | ISO 27001 Annex A | SOC 2 CC | NIST CSF 2.0 |
|---|---|---|---|---|
| Governance, oversight, and accountability | Governance, risk ownership, and accountability for operational resilience | A.5 Organizational controls (policies, roles, segregation of duties, management responsibilities) | CC1 Control Environment, CC2 Communication and Information | GV.OV, GV.RR, GV.PO |
| Risk assessment and treatment | Enterprise operational risk identification, assessment, and treatment | A.5 (risk governance context), A.8 Asset controls, A.5.9 Inventory, A.5.30 ICT readiness for business continuity | CC3 Risk Assessment, CC4 Monitoring Activities | GV.RM, ID.RA, ID.IM |
| Policies and standards framework | Documented risk and resilience policies, procedures, and control expectations | A.5.1 Policies for information security, A.5.37 Documented operating procedures | CC2.1-CC2.3 (information quality, internal communication), CC5 control activities | GV.PO, PR.PS |
| Asset management and ownership | Identification of critical operations, assets, dependencies, and services | A.5.9 Inventory of information and other associated assets, A.5.12 Classification, A.5.13 Labelling, A.5.11 Return of assets | CC6 Logical and physical access-related asset accountability, CC5 change/control activities | ID.AM |
| Access control and identity | Access constraints and accountability to reduce operational and cyber risk exposure | A.5.15 Access control, A.5.16 Identity management, A.5.17 Authentication information, A.8.2 Privileged access rights | CC6.1-CC6.8 logical access controls | PR.AA |
| Cryptography and key management | Protection of sensitive data and communications supporting resilient operations | A.8.24 Use of cryptography, A.8.25 Key management | CC6 (logical access and data protection), CC8 (change/configuration) | PR.DS |
| Security operations and monitoring | Ongoing monitoring of risk indicators, incidents, and control effectiveness | A.8.15 Logging, A.8.16 Monitoring activities, A.5.7 Threat intelligence | CC4 monitoring activities, CC7 system operations and security event handling | DE.CM, DE.AE |
| Vulnerability and patch management | Control weaknesses identified and remediated in a timely way | A.8.8 Management of technical vulnerabilities, A.8.9 Configuration management, A.8.32 Change management | CC7.1-CC7.5 operations and vulnerability management, CC8 change management | PR.PS, DE.CM, RS.MA |
| Third-party and supply chain risk | Management of external dependencies and service provider risks | A.5.19 Information security in supplier relationships, A.5.20 Supplier agreements, A.5.21 ICT supply chain security, A.5.22 Monitoring supplier services | CC9 Risk Mitigation (including vendor/business partner risk) | GV.SC, ID.SC |
| Incident response | Preparedness, escalation, and response to operational disruptions and cyber events | A.5.24 Information security incident management planning and preparation, A.5.25 Assessment and decision, A.5.26 Response, A.5.27 Learning | CC7.4, CC7.5 incident handling and remediation | RS.RP, RS.CO, RS.AN, RS.MI, RS.IM |
| Business continuity and resilience | Resilience planning, testing, and recovery for critical operations | A.5.29 Information security during disruption, A.5.30 ICT readiness for business continuity, A.5.31 Legal/regulatory requirements support | CC7 availability and resilience-related controls, CC9 risk mitigation | RC.RP, RC.CO, RC.IM |
| Testing, assurance, and continuous improvement | Scenario testing, lessons learned, control validation, and improvement cycles | A.5.27 Learning from incidents, A.5.36 Compliance with policies/rules, A.5.35 Independent review of information security | CC4 monitoring, CC5 control activities, CC7 remediation | GV.ME, ID.IM, RS.IM, RC.IM |
| Data protection and privacy support | Safeguards for sensitive information and records used in critical services | A.5.34 Privacy and protection of PII, A.8.10 Information deletion, A.8.11 Data masking, A.8.12 Data leakage prevention | CC6 logical controls, CC8 change/data handling, plus privacy criteria when scoped | PR.DS, PR.IR |
| Awareness and competency | Role-based capability and awareness for resilience and security execution | A.6.3 Information security awareness, education, and training | CC2 communication and responsibilities, CC1 commitment to competence | PR.AT |

## How To Use This Mapping

1. Select a control theme (for example, access control).
2. Use the row to identify candidate control references in each framework.
3. Validate detailed applicability in the primary source text and your scope.
4. Record implementation evidence per framework for audits and assessments.

## Suggested Next Step

Build a second sheet or table that adds your internal control IDs, owners, and evidence links to turn this into an audit-ready traceability matrix.
