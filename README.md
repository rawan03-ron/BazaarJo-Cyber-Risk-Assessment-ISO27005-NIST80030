# 📊 Cyber Risk Assessment & Prioritization Report (`ISO 27005 & NIST SP 800-30`)

**Lead Risk Analyst:** Rawan Semrin  
**Organization:** BazaarJo E-Commerce Platform (Post-Breach Risk Management Review)  
**Program:** NCSC — Masar Cybersecurity Training (Enterprise Risk Management & GRC)  
**Standards & Regulations:** `ISO/IEC 27005` | `NIST SP 800-30` | `Jordan PDPL` | `PCI DSS v4.0`  
**Classification:** `TLP:WHITE` — Executive Risk Management & GRC Portfolio  

---

## 1. Organizational Risk Context

Following the security breach at **BazaarJo**, the Risk Management Team established the formal risk baseline aligned with **ISO/IEC 27005** and **NIST SP 800-30**:

* **Core Business Objectives at Risk:** Maintaining uninterrupted e-commerce checkout availability, safeguarding customer Personally Identifiable Information (`PII`) and payment card data, and protecting proprietary platform source code.
* **Regulatory & Legal Drivers:**
  * **Jordan Personal Data Protection Law (`PDPL`):** Mandates strict data protection safeguards and breach notification within **`72 hours`**.
  * **Payment Card Industry Data Security Standard (`PCI DSS v4.0`):** Enforces cryptographic and access controls over Cardholder Data Environments (`CDE`).
  * **Jordan E-Commerce Law:** Governs digital transaction integrity and consumer trust obligations.
* **Enterprise Risk Appetite:** **Low** tolerance for customer data exposure and platform service downtime; **Risk-Averse** posture toward reputational damage due to intense e-commerce market sensitivity.

---

## 2. Asset-Based Risk Register & Analysis (`ISO 27005`)

| Risk ID | Target Asset | Threat Source | Exploited Vulnerability | Risk Statement | Likelihood | Business Impact | Overall Risk Rating |
| :---: | :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **`R-01`** | **Customer Database** | External Attacker | Missing MFA; weak data-at-rest encryption | Unauthorized exfiltration of customer `PII` and payment records, triggering severe `PDPL` and `PCI DSS` violations. | **High** | **Critical** (Regulatory, Financial, Reputational) | **Critical (`9/9`)** |
| **`R-02`** | **Proprietary Source Code** | Malicious Actor / Insider | Compromised developer SSH/Git credentials | Theft of core e-commerce business logic, enabling backdoor injection or intellectual property disclosure. | **High** | **Critical** (Operational, Strategic, IP Loss) | **Critical (`9/9`)** |
| **`R-03`** | **Checkout & Payment API** | External Attacker | Absence of WAF & API rate-limiting | Volumetric DDoS or automated credential stuffing causing checkout outage and direct transaction revenue loss. | **Medium** | **High** (Financial, Operational) | **High (`6/9`)** |
| **`R-04`** | **Brand & Customer Portal** | Disgruntled Party / Media | Lack of crisis communication & disclosure plan | Uncontrolled public breach disclosure eroding customer trust, driving merchant churn, and harming brand equity. | **High** | **Critical** (Reputational, Financial) | **Critical (`9/9`)** |
| **`R-05`** | **Compliance & Audit Logs** | Regulatory Authority | Incomplete audit trails & documentation gaps | Regulatory audit investigation resulting in statutory fines under `PDPL` or payment license suspension. | **Medium** | **High** (Regulatory, Legal) | **High (`6/9`)** |
| **`R-06`** | **Production Servers** | Ransomware Operator | Unpatched OS/application vulnerabilities | Encryption of critical production workloads, halting platform operations and order fulfillment. | **Medium** | **Critical** (Operational, Financial) | **High (`6/9`)** |

### Business Reasoning Behind Key Risk Ratings
* **`R-01` (Customer PII Exfiltration — Critical):** Direct exposure of customer records carries mandatory `72-hour` `PDPL` reporting obligations, substantial statutory fines, and `PCI DSS` merchant penalties.
* **`R-02` (Source Code Compromise — Critical):** Intellectual property theft is irreversible; stolen code exposes architectural weaknesses and allows attackers to plant persistent backdoors across future releases.
* **`R-04` (Brand & Reputational Damage — Critical):** In a competitive e-commerce market, loss of consumer trust immediately translates into abandoned carts, merchant departures, and long-term revenue contraction.
* ---

## 3. Risk Evaluation & Cascading Impact Prioritization

1. **Priority #1 — Customer PII Exfiltration (`R-01` | Score: `9/9 — Critical`):**
   * **Justification:** Carries the highest immediate legal, financial, and regulatory consequences under Jordan `PDPL` and `PCI DSS v4.0`.
   * **Cascading Effect:** Automatically triggers **`R-04`** (uncontrolled reputational fallout) and **`R-05`** (regulatory enforcement investigations and fines).
2. **Priority #2 — Source Code Compromise (`R-02` | Score: `9/9 — Critical`):**
   * **Justification:** Loss of proprietary business logic cannot be undone and compromises the foundational integrity of the BazaarJo platform.
   * **Cascading Effect:** Enables stealthy supply-chain backdoors and API token replay attacks that feed directly back into **`R-01`** (further data theft).
3. **Priority #3 — Brand & Reputation Damage (`R-04` | Score: `9/9 — Critical`):**
   * **Justification:** Drives permanent loss of customer confidence and third-party merchant defection if crisis communications are mishandled.

---

## 4. Management-Level Risk Treatment Decisions (`Top 2 Risks`)

| Risk ID | Risk Description | Treatment Strategy | High-Level Management Treatment Actions | Assigned Risk Owner |
| :---: | :--- | :--- | :--- | :--- |
| **`R-01`** | **Customer PII & Payment Data Exfiltration** | **Mitigate & Transfer** | **Mitigate:** Enforce hardware-backed `FIDO2 MFA` across all production/database access and deploy `AES-256` encryption with tokenization.<br>**Transfer:** Procure comprehensive Cyber Liability Insurance to offset third-party legal and regulatory liabilities. | **Chief Information Security Officer (`CISO`)** |
| **`R-02`** | **Proprietary Source Code Compromise** | **Mitigate** | Revoke all legacy developer SSH keys and API tokens; enforce mandatory peer code reviews (`4-eyes principle`) and automated secret scanning in `CI/CD` pipelines. | **Head of Engineering** |

---

## 5. Key Risk Indicators (`KRIs`) & Governance Reporting Cadence

### Key Risk Indicators (`KRIs`) for Early Executive Warning
* **`KRI-1` — Privileged Account Security:** Trigger high-priority alert when **`> 5` failed login attempts** occur on administrative or developer accounts within 15 minutes.
* **`KRI-2` — Outbound Data Exfiltration Monitor:** Trigger anomaly alert if outbound network egress volume exceeds **`25%` above the 30-day rolling baseline**.
* **`KRI-3` — Critical Patch Compliance:** Flag SLA breach if `Critical` or `High` `CVE` security patches remain unapplied beyond **`24 hours`**.
* **`KRI-4` — Mean Time to Detect (`MTTD`):** Track average time from initial compromise to SOC alert triage to continuously shrink adversary dwell time.
* **`KRI-5` — `PDPL` 72-Hour Regulatory Timer:** Automated compliance countdown tracker initiated immediately upon breach confirmation to guarantee timely disclosure.

### Risk Governance Reporting Flow & Cadence
* **Daily (`Active Incident Recovery`):** Operational risk & KRI status briefing delivered to the **Interim CEO**, **CISO**, and **Incident Response Lead**.
* **Weekly (`Operational Governance`):** Automated `KRI` trend dashboard reviewed by the **Risk Management Committee**, **Head of Engineering**, and **Legal Counsel**.
* **Monthly (`Strategic Oversight`):** Formal Enterprise Risk Register review presented by the **CISO** to the **Board of Directors Audit & Risk Committee**.
