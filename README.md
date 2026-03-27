# NIST SP 800-63-4: Digital Identity Guidelines Checklist

A comprehensive, actionable checklist for implementing NIST Special Publication 800-63-4 (and its companion volumes 800-63A, 800-63B, and 800-63C), the "Digital Identity Guidelines." This repository provides practical guidance for organizations implementing identity proofing, authentication, and federation controls aligned with NIST standards and NIST SP 800-53 Rev. 5.

Published and maintained by [Petronella Technology Group, Inc.](https://www.petronellatech.com/compliance/nist-800-63-digital-identity/) (PTG), a leading cybersecurity, compliance, and AI services firm based in Raleigh, NC.

Last Reviewed: March 2026

---

## Table of Contents

1. [What Is NIST SP 800-63?](#what-is-nist-sp-800-63)
2. [Why Digital Identity Matters](#why-digital-identity-matters)
3. [The Three Assurance Levels: IAL, AAL, FAL](#the-three-assurance-levels-ial-aal-fal)
4. [Identity Proofing (SP 800-63A)](#identity-proofing-sp-800-63a)
5. [Authentication and Lifecycle Management (SP 800-63B)](#authentication-and-lifecycle-management-sp-800-63b)
6. [Federation and Assertions (SP 800-63C)](#federation-and-assertions-sp-800-63c)
7. [Password Guidance and Phishing-Resistant MFA](#password-guidance-and-phishing-resistant-mfa)
8. [FIDO2/WebAuthn and Passkeys](#fido2webauthn-and-passkeys)
9. [Relationship to NIST SP 800-53 Rev. 5](#relationship-to-nist-sp-800-53-rev-5)
10. [How AI Changes Digital Identity](#how-ai-changes-digital-identity)
11. [Implementation Checklist Summary](#implementation-checklist-summary)
12. [Frequently Asked Questions](#frequently-asked-questions)
13. [About Petronella Technology Group](#about-petronella-technology-group)
14. [Additional Resources](#additional-resources)

---

## What Is NIST SP 800-63?

NIST SP 800-63, the "Digital Identity Guidelines," is the U.S. federal standard for digital identity management. The fourth revision (800-63-4), published in 2024, represents a significant update that reflects the current threat landscape, advances in authentication technology, and lessons learned from a decade of identity-related breaches.

The publication is divided into four volumes:

- **SP 800-63-4:** The base document establishing the identity assurance framework (IAL, AAL, FAL levels)
- **SP 800-63A:** Enrollment and Identity Proofing, covering how organizations verify that individuals are who they claim to be
- **SP 800-63B:** Authentication and Lifecycle Management, covering authenticator types, password requirements, and multi-factor authentication
- **SP 800-63C:** Federation and Assertions, covering how identity information is shared across organizations and systems

NIST SP 800-63 is mandatory for federal agencies under OMB guidance. It is increasingly adopted by private sector organizations as the recognized standard for identity management. Defense contractors subject to CMMC, healthcare organizations under HIPAA, financial institutions under GLBA, and any organization accepting federal credentials must align their identity practices with these guidelines.

The publication fundamentally changed password guidance when the third revision was released in 2017, eliminating forced periodic password changes, complexity composition rules (requiring uppercase, lowercase, numbers, and symbols), and knowledge-based authentication questions. The fourth revision extends these improvements with stronger emphasis on phishing-resistant authentication and privacy-preserving identity proofing.

The full text is available at [https://pages.nist.gov/800-63-4/](https://pages.nist.gov/800-63-4/).

---

## Why Digital Identity Matters

Identity is the foundation of all access control. Every security control, from file permissions to network segmentation to data encryption, ultimately depends on the system's ability to correctly establish who is making a request. When identity is compromised, all downstream controls fail.

The scale of identity-related breaches demonstrates this clearly:

- **Credential compromise accounts for 49% of all breaches** according to the 2024 Verizon DBIR. Stolen credentials remain the single most common attack vector.
- **Phishing is the leading initial access technique** in both the MITRE ATT&CK framework and real-world incident data. Traditional passwords and SMS-based MFA are inadequate defenses against modern phishing campaigns.
- **The average cost of a breach involving stolen credentials is $4.81 million** according to the IBM 2024 Cost of a Data Breach Report, higher than the overall breach average of $4.45 million.
- **Okta, Microsoft, MGM Resorts, Caesars, Change Healthcare:** Major 2023-2024 breaches all involved identity compromise as the initial attack vector or a critical link in the attack chain.

NIST SP 800-63-4 addresses these realities by establishing clear requirements for how organizations prove identity, authenticate users, and share identity assertions, with strong emphasis on phishing-resistant mechanisms that defeat the most common attack patterns.

For compliance purposes, digital identity requirements appear across every major framework:

- **CMMC/NIST SP 800-171:** The IA (Identification and Authentication) control family requires multi-factor authentication for privileged and network access to CUI systems.
- **HIPAA Security Rule:** 45 CFR 164.312(d) requires person or entity authentication. SP 800-63 provides the methodology.
- **FedRAMP:** Requires AAL2 or AAL3 for system access, with phishing-resistant MFA for privileged accounts.
- **PCI DSS 4.0:** Requirement 8 mandates MFA for all access to the cardholder data environment.
- **Zero Trust Architecture (SP 800-207):** Identity is the foundational pillar of zero trust; strong authentication is a prerequisite.

---

## The Three Assurance Levels: IAL, AAL, FAL

NIST SP 800-63 defines three independent assurance levels that can be combined based on the risk profile of the transaction:

### Identity Assurance Level (IAL)

IAL measures the confidence that an individual is who they claim to be during the enrollment and identity proofing process.

| Level | Description | Use Case |
|-------|-------------|----------|
| IAL1 | No identity proofing required; self-asserted attributes | Low-risk applications, pseudonymous access, public-facing services |
| IAL2 | Remote or in-person identity proofing with evidence validation | Government services, healthcare portals, financial applications |
| IAL3 | In-person or supervised remote identity proofing with physical evidence verification | High-security applications, national security systems, law enforcement |

### Authentication Assurance Level (AAL)

AAL measures the confidence that the individual accessing the system is the same individual who enrolled.

| Level | Description | Requirements |
|-------|-------------|--------------|
| AAL1 | Single-factor authentication | Single authenticator (password, PIN, or biometric) |
| AAL2 | Multi-factor authentication | Two different authentication factors required; phishing resistance recommended |
| AAL3 | Multi-factor authentication with hardware-based authenticator | Hardware-bound authenticator required; phishing-resistant; verifier impersonation resistance |

### Federation Assurance Level (FAL)

FAL measures the confidence in identity assertions shared between federated systems.

| Level | Description | Requirements |
|-------|-------------|--------------|
| FAL1 | Bearer assertions | Signed assertions (e.g., SAML, OIDC) with basic protections |
| FAL2 | Holder-of-key assertions | Assertion bound to a cryptographic key held by the subscriber |
| FAL3 | Holder-of-key assertions with strong binding | Assertion bound to a hardware-protected key with additional assurances |

---

## Identity Proofing (SP 800-63A)

Identity proofing is the process of verifying that an applicant is who they claim to be before issuing credentials. SP 800-63A defines requirements for each IAL.

### IAL2 Identity Proofing Requirements

IAL2 is the most commonly required level for business and government applications. Key requirements include:

- **Evidence collection:** Collect one piece of SUPERIOR evidence, or one STRONG piece plus one additional piece of evidence
- **Evidence validation:** Verify the authenticity, accuracy, and currency of identity evidence
- **Identity verification:** Confirm the identity of the applicant through the evidence provided
- **Address confirmation:** Confirm the applicant's address of record
- **Knowledge-based verification (KBV):** SP 800-63-4 significantly restricts the use of KBV; it cannot be used as the sole verification method

### Remote Identity Proofing

SP 800-63A permits remote identity proofing at IAL2 using:
- Document scanning with automated authenticity verification
- Biometric comparison (selfie matched to photo ID)
- Address confirmation via postal mail or trusted data sources
- Supervised remote sessions via video with a trained operator

### Privacy Considerations

SP 800-63-4 places strong emphasis on privacy:
- Collect only the minimum attributes necessary for the transaction
- Provide clear notice of what data is collected and how it will be used
- Offer meaningful consent mechanisms
- Minimize data retention
- Support unlinkability where possible (preventing correlation across services)

---

## Authentication and Lifecycle Management (SP 800-63B)

SP 800-63B is the volume with the most direct operational impact, covering how organizations authenticate users after identity proofing.

### Authenticator Types

NIST SP 800-63B defines the following authenticator types:

| Type | Factor | Phishing Resistant | Examples |
|------|--------|-------------------|----------|
| Memorized secrets (passwords) | Something you know | No | Passwords, PINs, passphrases |
| Look-up secrets | Something you have | No | Recovery codes, printed code grids |
| Out-of-band devices | Something you have | No | Push notifications to registered device, phone callback |
| Single-factor OTP device | Something you have | No | Hardware OTP token (RSA SecurID) |
| Multi-factor OTP device | Something you have + know/are | No | Hardware token with PIN or biometric |
| Single-factor crypto software | Something you have | Partial | Software crypto key (certificate on device) |
| Single-factor crypto device | Something you have | Yes | Hardware security key (FIDO U2F) |
| Multi-factor crypto software | Something you have + know/are | Partial | Software key with PIN/biometric |
| Multi-factor crypto device | Something you have + know/are | Yes | FIDO2 security key with PIN, passkeys with biometric |

### AAL2 Requirements

AAL2 requires two different authentication factors. Acceptable combinations include:
- Password + hardware OTP token
- Password + push notification to registered device
- Password + FIDO2 security key (recommended)
- FIDO2 passkey with biometric (single device satisfying two factors)

### AAL3 Requirements

AAL3 requires a hardware-based authenticator with phishing resistance and verifier impersonation resistance:
- FIDO2 security key with PIN or biometric
- PIV/CAC smart card with PIN
- Must resist man-in-the-middle attacks and verifier impersonation

---

## Password Guidance and Phishing-Resistant MFA

NIST SP 800-63B fundamentally changed password guidance. Organizations still enforcing legacy password policies are out of compliance with current NIST standards.

### What NIST Now Requires for Passwords

- **Minimum 8 characters** (15+ characters recommended for privileged accounts)
- **Maximum length of at least 64 characters** must be supported
- **Accept all printable ASCII characters, spaces, and Unicode**
- **Check passwords against a blocklist** of known compromised passwords (e.g., Have I Been Pwned database, common password dictionaries)
- **No composition rules** (do not require uppercase, lowercase, numbers, or symbols)
- **No mandatory periodic password changes** unless there is evidence of compromise
- **No password hints or knowledge-based authentication**
- **No SMS-based one-time passwords for AAL3** (SMS OTP is permitted at AAL2 but discouraged)
- **Rate-limit authentication attempts** to prevent online guessing attacks
- **Allow paste functionality** in password fields (to support password managers)

### What NIST Now Prohibits

- Forcing periodic password rotation without evidence of compromise
- Requiring specific character types (e.g., "must contain one uppercase letter")
- Using security questions as an authentication factor
- Truncating passwords during storage or verification
- Storing passwords in plaintext or with reversible encryption

### Phishing-Resistant MFA

NIST SP 800-63B and OMB M-22-09 (Federal Zero Trust Strategy) emphasize phishing-resistant MFA. Phishing-resistant authenticators cryptographically bind the authentication to the legitimate relying party, making credential theft via phishing impossible.

Phishing-resistant mechanisms include:
- **FIDO2/WebAuthn security keys:** Hardware keys from Yubico, Google Titan, Feitian, etc.
- **FIDO2 passkeys:** Device-bound or synced passkeys using platform authenticators (Windows Hello, Apple Touch/Face ID, Android biometrics)
- **PIV/CAC smart cards:** Used by federal agencies and defense contractors
- **Client-certificate authentication (mTLS):** Certificate-based mutual authentication

Non-phishing-resistant mechanisms (still permitted at AAL2):
- Push notifications (vulnerable to push bombing/fatigue attacks)
- TOTP (Time-based One-Time Passwords, e.g., Google Authenticator)
- SMS OTP (vulnerable to SIM swap and SS7 attacks)

---

## FIDO2/WebAuthn and Passkeys

FIDO2 (Fast Identity Online 2) is the practical implementation of phishing-resistant authentication that NIST SP 800-63B recommends. It consists of two components:

- **WebAuthn:** The W3C web standard for browser-based authentication
- **CTAP2 (Client to Authenticator Protocol):** The protocol for communicating with external authenticators (security keys)

### How FIDO2 Prevents Phishing

FIDO2 authentication is bound to the origin (domain) of the relying party. When a user authenticates to example.com with a FIDO2 credential, that credential cannot be used on example-phishing.com. The browser and authenticator enforce this cryptographically, meaning even if a user clicks a phishing link and attempts to authenticate, the credential will not work on the fraudulent domain.

### Passkeys

Passkeys are the consumer-friendly evolution of FIDO2:
- **Device-bound passkeys:** The private key is stored in a hardware security module (TPM/Secure Enclave) and cannot be extracted. This meets AAL3 requirements.
- **Synced passkeys:** The private key is synced across devices via a platform provider (Apple iCloud Keychain, Google Password Manager, Microsoft). This meets AAL2 requirements.

### Implementation Recommendations

1. Deploy FIDO2 security keys for privileged accounts and high-risk roles immediately
2. Enable passkey support for all employee accounts
3. Establish a migration plan to phase out SMS OTP and TOTP over 12 to 18 months
4. Maintain backup authentication methods (recovery codes, backup security keys) for account recovery
5. Require phishing-resistant MFA for all access to CUI, PHI, cardholder data, and financial systems

---

## Federation and Assertions (SP 800-63C)

SP 800-63C covers how identity assertions are created, transmitted, and consumed between federated systems. This is relevant for organizations using SAML, OpenID Connect (OIDC), or OAuth 2.0.

### Key Federation Requirements

- **Assertion signing:** All assertions must be cryptographically signed by the identity provider
- **Assertion encryption:** Assertions containing sensitive attributes should be encrypted
- **Audience restriction:** Assertions must be scoped to the intended relying party
- **Replay protection:** Assertions must include mechanisms to prevent replay (nonce, timestamp, one-time-use)
- **Assertion lifetime:** Keep assertion validity windows short (5 minutes for SAML, use short-lived tokens for OIDC)

### FAL2 Holder-of-Key Requirements

FAL2 binds the assertion to a cryptographic key held by the subscriber. This prevents assertion theft: even if an attacker intercepts the assertion, they cannot use it without the subscriber's key. Implementation typically uses:
- TLS client certificates
- DPoP (Demonstrating Proof of Possession) tokens with OAuth 2.0
- SAML holder-of-key subject confirmation

---

## Relationship to NIST SP 800-53 Rev. 5

NIST SP 800-63 directly supports the IA (Identification and Authentication) control family in NIST SP 800-53 Rev. 5. Key controls include:

| Control | Title | SP 800-63 Relevance |
|---------|-------|---------------------|
| IA-1 | Policy and Procedures | Establishes identity and authentication policy aligned with SP 800-63 |
| IA-2 | Identification and Authentication (Org Users) | Requires MFA for organizational users; maps to AAL requirements |
| IA-2(1) | Multi-Factor Auth to Privileged Accounts | Requires MFA for privileged access; phishing-resistant recommended |
| IA-2(2) | Multi-Factor Auth to Non-Privileged Accounts | Requires MFA for non-privileged access to sensitive systems |
| IA-2(6) | Access to Accounts, Replay Resistant | Maps to AAL2+ replay resistance requirements |
| IA-2(8) | Access to Accounts, Phishing Resistant | Maps to AAL3 phishing-resistant authenticator requirements |
| IA-5 | Authenticator Management | Password policy, authenticator lifecycle per SP 800-63B |
| IA-5(1) | Password-Based Authentication | Password requirements per SP 800-63B memorized secret guidelines |
| IA-8 | Identification and Authentication (Non-Org Users) | Identity proofing for external users per SP 800-63A |
| IA-12 | Identity Proofing | Directly maps to SP 800-63A IAL requirements |

Organizations implementing SP 800-53 for FISMA, FedRAMP, CMMC, or HIPAA compliance use SP 800-63 as the detailed implementation standard for the IA control family. The relationship is direct: SP 800-53 tells you what to implement, and SP 800-63 tells you exactly how.

For CMMC Level 2, the relevant NIST SP 800-171 requirements include:
- 3.5.1: Identify system users, processes, and devices
- 3.5.2: Authenticate (or verify) identities of users, processes, or devices
- 3.5.3: Use multifactor authentication for local and network access to privileged accounts and for network access to non-privileged accounts

---

## How AI Changes Digital Identity

Artificial intelligence is both a threat to and an enabler of stronger digital identity practices.

### AI Threats to Digital Identity

- **Deepfake identity proofing attacks:** AI-generated images and videos can defeat document verification and biometric comparison systems that rely on selfie-to-ID matching.
- **AI-powered credential stuffing:** Machine learning optimizes credential stuffing attacks by predicting password patterns and prioritizing high-value targets.
- **Voice cloning for social engineering:** AI voice cloning defeats voice-based authentication and enables convincing vishing (voice phishing) attacks targeting help desk password resets.
- **AI-generated phishing:** Large language models create highly convincing phishing emails that bypass traditional detection, increasing the urgency for phishing-resistant authentication.

### AI-Powered Identity Solutions

PTG leverages its own private AI fleet, including on-premise large language models running on custom GPU infrastructure, to strengthen digital identity implementations:

- **Behavioral analytics:** AI models analyze user behavior patterns (login times, locations, device fingerprints, typing cadence) to detect account takeover attempts in real time.
- **Fraud detection:** Machine learning identifies anomalous identity proofing attempts, including deepfake detection during remote identity proofing workflows.
- **Automated compliance mapping:** AI accelerates the mapping of existing identity controls to NIST SP 800-63 requirements, identifying gaps and prioritizing remediation.
- **Risk-adaptive authentication:** AI-driven risk scoring adjusts authentication requirements based on real-time context (device trust, network location, behavioral signals).

PTG's patented technology stack and on-premise AI infrastructure ensure that identity data and behavioral analytics never leave the organization's control. This is critical for organizations subject to HIPAA, CMMC, and other frameworks with strict data handling requirements.

---

## Implementation Checklist Summary

See [compliance-checklist.md](compliance-checklist.md) for the full, actionable checklist. Key implementation phases:

**Phase 1: Assessment (Weeks 1-4)**
- Inventory current identity infrastructure and authentication mechanisms
- Determine required IAL, AAL, and FAL levels for each system
- Gap analysis against NIST SP 800-63 requirements

**Phase 2: Password Policy Update (Weeks 4-8)**
- Implement NIST-compliant password policy (remove composition rules, periodic rotation)
- Deploy compromised password checking against known breach databases
- Update password length requirements (minimum 8, support 64+)

**Phase 3: MFA Deployment (Weeks 8-16)**
- Deploy phishing-resistant MFA for privileged accounts
- Roll out MFA to all users accessing sensitive systems
- Establish backup authentication and account recovery procedures

**Phase 4: Advanced Identity Controls (Months 4-8)**
- Implement FIDO2/passkey support across critical applications
- Deploy federation controls aligned with FAL requirements
- Establish identity proofing procedures for IAL2 where required

**Phase 5: Continuous Improvement (Ongoing)**
- Monitor authentication telemetry for anomalies
- Phase out weak authenticators (SMS OTP, security questions)
- Adopt risk-adaptive authentication
- Review and update identity controls annually

---

## Frequently Asked Questions

**Q1: Does NIST still require password rotation every 90 days?**
No. NIST SP 800-63B explicitly states that organizations should NOT require periodic password changes unless there is evidence of compromise. Forced rotation leads to weaker passwords (users increment numbers, use predictable patterns). Change passwords only when a breach, compromise, or suspicious activity is detected.

**Q2: Are SMS one-time passwords still acceptable?**
SMS OTP is permitted at AAL2 but is classified as a "restricted" authenticator due to known vulnerabilities (SIM swapping, SS7 protocol weaknesses). NIST recommends migrating to phishing-resistant alternatives. SMS OTP is NOT permitted at AAL3.

**Q3: What is the difference between AAL2 and AAL3?**
AAL2 requires multi-factor authentication with any two different factors. AAL3 requires multi-factor authentication using a hardware-based authenticator that provides phishing resistance and verifier impersonation resistance. In practice, AAL3 means FIDO2 security keys, PIV/CAC smart cards, or similar hardware-bound credentials.

**Q4: Do passkeys meet NIST requirements?**
Device-bound passkeys (stored in hardware TPM/Secure Enclave, not synced) meet AAL3 requirements. Synced passkeys (Apple iCloud Keychain, Google Password Manager) meet AAL2 requirements because the private key can be extracted from the hardware.

**Q5: How does NIST SP 800-63 relate to HIPAA?**
HIPAA requires person or entity authentication (45 CFR 164.312(d)). NIST SP 800-66 Rev. 2 maps this requirement to SP 800-63. Healthcare organizations should implement AAL2 at minimum for access to systems containing electronic protected health information (ePHI).

**Q6: What is phishing-resistant MFA and why does it matter?**
Phishing-resistant MFA uses cryptographic binding between the authenticator and the legitimate relying party. Even if a user is tricked into visiting a phishing site, the authentication will fail because the authenticator verifies the domain. FIDO2/WebAuthn and PIV/CAC smart cards are phishing-resistant. TOTP, push notifications, and SMS OTP are not.

**Q7: How does NIST SP 800-63 relate to zero trust?**
NIST SP 800-207 (Zero Trust Architecture) identifies strong identity verification as the first pillar of zero trust. SP 800-63 provides the implementation standard for that pillar. OMB M-22-09 (Federal Zero Trust Strategy) specifically requires agencies to implement phishing-resistant MFA per SP 800-63 AAL3 requirements.

**Q8: What is the minimum password length NIST requires?**
NIST requires a minimum of 8 characters for memorized secrets. However, NIST recommends supporting passphrases and longer passwords by requiring systems to accept at least 64 characters. For privileged accounts, many organizations set a 15-character minimum based on risk assessment.

**Q9: Should I still require special characters in passwords?**
No. NIST SP 800-63B eliminated composition rules. Do not require specific character types. Instead, check passwords against a blocklist of compromised passwords and enforce a reasonable minimum length. Allow users to create passphrases using natural language.

**Q10: How does PTG help with digital identity implementation?**
PTG provides end-to-end digital identity implementation services: gap assessments against SP 800-63, FIDO2/passkey deployment, password policy modernization, federation configuration, and continuous authentication monitoring using PTG's private AI infrastructure. Contact us at 919-348-4912 or visit [petronellatech.com](https://www.petronellatech.com/compliance/nist-800-63-digital-identity/) for a free compliance assessment.

---

## About Petronella Technology Group

[Petronella Technology Group, Inc.](https://www.petronellatech.com/) (PTG) is a cybersecurity, compliance, and AI services firm headquartered in Raleigh, NC. PTG makes enterprise-grade compliance accessible to small and mid-size businesses, combining AI development with cybersecurity expertise that most compliance firms cannot match.

**Craig Petronella**, PTG's founder, brings over 23 years of cybersecurity experience with credentials including:

- CMMC Registered Practitioner
- Licensed Digital Forensic Examiner #604180
- Cisco CCNA, CWNE
- MIT Artificial Intelligence Certificate
- Amazon #1 Best-Selling Author of 14+ cybersecurity books

**PTG Differentiators:**

- **AI-Powered Compliance:** PTG uses its own private AI fleet (on-premise LLMs, custom GPU infrastructure) to accelerate compliance assessments, automate control mapping, and continuously monitor security posture.
- **Patented Technology Stack:** PTG's proprietary security and compliance tools automate what competitors do manually.
- **Licensed Digital Forensic Examiner:** When compliance fails and a breach occurs, PTG has the forensic expertise to investigate, preserve evidence, and support legal proceedings.
- **Fleet Infrastructure:** PTG's on-premise AI infrastructure (GPU clusters, private cloud) demonstrates data sovereignty and private AI in practice.

**Contact PTG:**
- Phone: 919-348-4912
- Address: 5540 Centerview Dr. Suite 200, Raleigh, NC 27606
- Web: [petronellatech.com](https://www.petronellatech.com/)
- Compliance Services: [petronellatech.com/compliance/packages/](https://www.petronellatech.com/compliance/packages/)

---

## Additional Resources

- [NIST SP 800-63-4 (Digital Identity Guidelines)](https://pages.nist.gov/800-63-4/)
- [NIST SP 800-63A (Identity Proofing)](https://pages.nist.gov/800-63-4/sp800-63a.html)
- [NIST SP 800-63B (Authentication and Lifecycle)](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [NIST SP 800-63C (Federation and Assertions)](https://pages.nist.gov/800-63-4/sp800-63c.html)
- [NIST SP 800-53 Rev. 5 (Master Control Catalog)](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST SP 800-207 (Zero Trust Architecture)](https://csrc.nist.gov/pubs/sp/800/207/final)
- [FIDO Alliance Technical Resources](https://fidoalliance.org/specifications/)
- [OMB M-22-09 Federal Zero Trust Strategy](https://www.whitehouse.gov/wp-content/uploads/2022/01/M-22-09.pdf)
- [PTG NIST Compliance Hub](https://www.petronellatech.com/nist/)
- [PTG CMMC Compliance](https://www.petronellatech.com/compliance/cmmc/)
- [PTG HIPAA Compliance](https://www.petronellatech.com/hipaa/)
- [PTG NIST 800-53 Compliance](https://www.petronellatech.com/compliance/nist-800-53-compliance/)
- [PTG AI Services](https://www.petronellatech.com/ai/)
- [PTG Cybersecurity Services](https://www.petronellatech.com/cybersecurity/)
- [PTG SPRS Calculator](https://www.petronellatech.com/tools/sprs-calculator/)

---

## License

This repository is licensed under the [MIT License](LICENSE).

Copyright 2026 Petronella Technology Group, Inc.
