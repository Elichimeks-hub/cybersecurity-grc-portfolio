# Third-Party Vendor Security Assessment

**Assessed Vendor:** CloudKeep Vault (Cloud Storage & SaaS Provider)  
**Date of Assessment:** July 7, 2026  
**Assessor:** Governance, Risk, and Compliance (GRC) Team  
**Status:** Conditional Approval (Requires Remediation)

---

## 1. Executive Summary
This assessment evaluates the security posture of CloudKeep Vault prior to onboarding. The objective is to ensure their technical controls and administrative policies align with corporate compliance requirements (SOC 2 and HIPAA) for safeguarding sensitive organizational data.

---

## 2. Security Questionnaire Baseline

| Review Area | Security Control Question | Vendor Response | GRC Audit Findings / Evidence Required |
| :--- | :--- | :---: | :--- |
| **Data Protection** | Is data encrypted at rest using industry-standard AES-256? | **YES** | Vendor provided technical documentation verifying AES-256 implementation across all storage tiers. |
| **Access Control** | Is Multi-Factor Authentication (MFA) enforced for all administrative and user logins? | **YES** | Confirmed integration compatibility with corporate Single Sign-On (SSO) and mandatory MFA. |
| **Audit & Reports** | Can the vendor provide an independent SOC 2 Type II compliance audit report from the last 12 months? | **NO** | **CRITICAL GAP:** Vendor only possesses a SOC 2 Type I report. A Type II audit is required to prove operational effectiveness over time. |
| **Incident Response** | Does the vendor guarantee data breach notification within 72 hours under service agreements? | **YES** | Verified within the draft Service Level Agreement (SLA) terms. |

---

## 3. GRC Compliance Determination & Action Items
While CloudKeep Vault employs strong technical encryption standards, the absence of a verified **SOC 2 Type II report** introduces an unacceptable compliance gap for long-term data hosting.

### Required Risk Mitigation Steps:
1. **Temporary Risk Acceptance:** Business unit may utilize CloudKeep Vault for a maximum of 6 months under a signed risk acceptance waiver.
2. **Mandatory Remediation:** Vendor must provide an executed letter of intent from their third-party auditor proving a SOC 2 Type II audit window is scheduled within the current fiscal year.
3. **Quarterly Review:** GRC team will re-evaluate vendor access logs and perimeter defense summaries every 90 days until full compliance is achieved.
