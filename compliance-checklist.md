# NIST SP 800-63-4: Digital Identity Compliance Checklist

A practical, actionable checklist for implementing digital identity controls aligned with NIST SP 800-63-4 (and companion volumes 800-63A, 800-63B, 800-63C) and the NIST SP 800-53 Rev. 5 IA control family.

Last Reviewed: March 2026

---

## How to Use This Checklist

Work through each section based on the assurance levels required for your systems. Mark items as complete using the checkboxes. Items marked with **(Critical)** are essential for baseline compliance. Items marked with **(Enhanced)** represent mature identity program capabilities. Items marked with **(AAL3)** are required only for systems requiring Authentication Assurance Level 3.

---

## 1. Identity Governance and Policy (IA-1)

- [ ] **(Critical)** Develop and publish a digital identity policy covering identity proofing, authentication, and federation
- [ ] **(Critical)** Define required IAL, AAL, and FAL levels for each system based on risk assessment
- [ ] **(Critical)** Designate an identity program owner with authority over identity architecture decisions
- [ ] Document identity-related roles and responsibilities across IT, security, and business teams
- [ ] Establish an identity lifecycle management process (provisioning, modification, deprovisioning)
- [ ] Define acceptable authenticator types for each assurance level
- [ ] Create an identity exception process with documented risk acceptance
- [ ] **(Enhanced)** Establish an identity governance committee with quarterly reviews
- [ ] **(Enhanced)** Integrate identity metrics into security posture dashboards

---

## 2. Identity Proofing (SP 800-63A, IA-12)

### 2.1 IAL1 (Self-Asserted Identity)

- [ ] **(Critical)** Verify that IAL1 systems collect only the minimum attributes necessary
- [ ] **(Critical)** Provide clear notice to users about data collection and usage
- [ ] Do not require real identity verification for IAL1 services

### 2.2 IAL2 (Remote or In-Person Identity Proofing)

- [ ] **(Critical)** Collect identity evidence meeting IAL2 requirements (one SUPERIOR or one STRONG + one additional)
- [ ] **(Critical)** Validate the authenticity and accuracy of identity evidence
- [ ] **(Critical)** Verify the applicant's identity through evidence comparison
- [ ] **(Critical)** Confirm address of record through a reliable mechanism
- [ ] Implement automated document verification for remote proofing (ID scanning with liveness detection)
- [ ] Deploy biometric comparison (selfie-to-ID) with presentation attack detection
- [ ] Establish supervised remote identity proofing procedures as an alternative to in-person
- [ ] Do not rely solely on knowledge-based verification (KBV) for identity proofing
- [ ] **(Enhanced)** Implement deepfake detection for biometric verification workflows
- [ ] **(Enhanced)** Retain identity proofing records per organizational retention policy

### 2.3 IAL3 (In-Person or Supervised Remote with Physical Evidence)

- [ ] Require in-person or supervised remote proofing with a trained operator
- [ ] Verify physical identity evidence (government-issued photo ID) in person
- [ ] Capture biometrics under supervised conditions
- [ ] Maintain chain of custody for identity evidence

---

## 3. Password Management (SP 800-63B, IA-5(1))

- [ ] **(Critical)** Set minimum password length to 8 characters (15+ recommended for privileged accounts)
- [ ] **(Critical)** Support passwords of at least 64 characters maximum length
- [ ] **(Critical)** Accept all printable ASCII characters, spaces, and Unicode in passwords
- [ ] **(Critical)** Check passwords against a blocklist of known compromised passwords (e.g., Have I Been Pwned API)
- [ ] **(Critical)** Remove mandatory periodic password rotation (change only on evidence of compromise)
- [ ] **(Critical)** Remove composition rules (do not require uppercase, lowercase, numbers, or symbols)
- [ ] **(Critical)** Remove password hints and knowledge-based authentication questions
- [ ] **(Critical)** Allow paste functionality in password fields to support password managers
- [ ] **(Critical)** Implement rate limiting on authentication attempts (account lockout or progressive delay)
- [ ] Hash passwords using approved algorithms (bcrypt, scrypt, Argon2id, PBKDF2 with high iteration count)
- [ ] Do not truncate passwords during processing or storage
- [ ] Display a password strength meter during creation (optional but recommended)
- [ ] Provide clear feedback when a password is rejected (explain why without revealing security mechanisms)
- [ ] **(Enhanced)** Integrate compromised password checking into real-time authentication (not just creation)
- [ ] **(Enhanced)** Monitor for credential exposure in dark web breach databases

---

## 4. Multi-Factor Authentication (SP 800-63B, IA-2)

### 4.1 AAL2 (Multi-Factor Authentication)

- [ ] **(Critical)** Require MFA for all privileged accounts (IA-2(1))
- [ ] **(Critical)** Require MFA for network access to systems containing sensitive data (CUI, PHI, PCI)
- [ ] **(Critical)** Implement at least two different authentication factors (something you know + have, or have + are)
- [ ] **(Critical)** Establish authenticator binding procedures (securely register authenticators to user accounts)
- [ ] Support multiple authenticator types to accommodate different user needs
- [ ] Implement session management with appropriate timeout values
- [ ] Require reauthentication for sensitive operations (privilege escalation, data export, configuration changes)
- [ ] Deploy push notification MFA with number matching (not simple approve/deny)
- [ ] **(Enhanced)** Implement risk-adaptive authentication that adjusts MFA requirements based on context

### 4.2 AAL3 (Hardware-Based Phishing-Resistant Authentication)

- [ ] **(AAL3)** Deploy FIDO2 security keys for all privileged accounts
- [ ] **(AAL3)** Require hardware-bound authenticators that provide verifier impersonation resistance
- [ ] **(AAL3)** Ensure authenticators resist man-in-the-middle attacks cryptographically
- [ ] **(AAL3)** Implement backup hardware authenticators for account recovery
- [ ] **(AAL3)** Maintain an inventory of issued hardware authenticators with assignment tracking

---

## 5. Phishing-Resistant MFA Deployment

- [ ] **(Critical)** Inventory all systems and determine which require phishing-resistant MFA
- [ ] **(Critical)** Deploy FIDO2/WebAuthn support on identity providers (Azure AD, Okta, Google Workspace)
- [ ] **(Critical)** Procure and distribute hardware security keys to privileged users
- [ ] Enable passkey support (device-bound or synced) for all employee accounts
- [ ] Configure FIDO2 attestation policies to restrict authenticator types if required
- [ ] Train users on security key registration and usage
- [ ] Establish procedures for lost or stolen authenticator reporting and revocation
- [ ] Define backup authentication procedures that do not bypass phishing resistance
- [ ] **(Enhanced)** Set a migration timeline to phase out SMS OTP and TOTP (12 to 18 months)
- [ ] **(Enhanced)** Monitor authenticator usage metrics to track phishing-resistant adoption rates

---

## 6. Federation and Single Sign-On (SP 800-63C)

### 6.1 FAL1 (Bearer Assertions)

- [ ] **(Critical)** Ensure all SAML assertions are cryptographically signed
- [ ] **(Critical)** Ensure all OIDC tokens are signed (JWS)
- [ ] **(Critical)** Implement audience restriction on all assertions (scope to intended relying party)
- [ ] **(Critical)** Set short assertion lifetimes (5 minutes for SAML, short-lived tokens for OIDC)
- [ ] Implement replay protection (nonce, one-time-use, timestamp validation)
- [ ] Validate assertion signatures on every authentication event (do not cache trust)
- [ ] Encrypt assertions containing sensitive attributes

### 6.2 FAL2 (Holder-of-Key Assertions)

- [ ] Bind assertions to a cryptographic key held by the subscriber
- [ ] Implement DPoP (Demonstrating Proof of Possession) for OAuth 2.0 flows
- [ ] Configure SAML holder-of-key subject confirmation where supported
- [ ] Validate proof of possession on every assertion consumption

### 6.3 Federation Security

- [ ] **(Critical)** Maintain an inventory of all federation trust relationships (IdP-to-SP mappings)
- [ ] **(Critical)** Review and revalidate federation trust relationships at least annually
- [ ] Implement just-in-time (JIT) provisioning with appropriate attribute mapping
- [ ] Configure automatic deprovisioning when federation relationships are terminated
- [ ] Monitor federation logs for anomalous authentication patterns
- [ ] **(Enhanced)** Implement cross-domain identity correlation detection and prevention

---

## 7. Account Lifecycle Management

- [ ] **(Critical)** Implement automated account provisioning tied to HR systems or authoritative identity sources
- [ ] **(Critical)** Implement automated account deprovisioning within 24 hours of separation
- [ ] **(Critical)** Conduct periodic access reviews (quarterly for privileged, semi-annually for standard)
- [ ] Disable accounts after 90 days of inactivity
- [ ] Implement a self-service password reset mechanism that meets AAL requirements
- [ ] Establish procedures for account recovery that verify identity at the original IAL level
- [ ] Log all account lifecycle events (creation, modification, deprovisioning, recovery)
- [ ] **(Enhanced)** Implement automated access certification campaigns
- [ ] **(Enhanced)** Deploy identity analytics to detect orphaned accounts and excessive privileges

---

## 8. Session Management

- [ ] **(Critical)** Implement session timeout based on risk (15 minutes for sensitive systems, 30 minutes for standard)
- [ ] **(Critical)** Require reauthentication after session timeout
- [ ] Bind sessions to client characteristics (IP address, device fingerprint) where feasible
- [ ] Implement secure session tokens (random, sufficient entropy, transmitted only over TLS)
- [ ] Provide session termination (logout) functionality
- [ ] Invalidate sessions server-side on logout (do not rely on client-side token deletion only)
- [ ] **(Enhanced)** Implement continuous session validation with risk-based step-up authentication

---

## 9. Authenticator Management

- [ ] **(Critical)** Maintain an inventory of all authenticator types deployed in the organization
- [ ] **(Critical)** Establish secure authenticator distribution and activation procedures
- [ ] **(Critical)** Define procedures for reporting and revoking lost, stolen, or compromised authenticators
- [ ] Implement authenticator binding (cryptographic association between authenticator and subscriber)
- [ ] Limit the number of registered authenticators per account based on risk
- [ ] Monitor for authenticator anomalies (same authenticator registered to multiple accounts)
- [ ] **(Enhanced)** Implement automated authenticator lifecycle management (expiration, renewal, revocation)

---

## 10. Logging and Monitoring

- [ ] **(Critical)** Log all authentication events (success and failure) with timestamps and source
- [ ] **(Critical)** Log all identity proofing events
- [ ] **(Critical)** Log all authenticator lifecycle events (registration, revocation, recovery)
- [ ] Alert on authentication anomalies (impossible travel, brute force, credential stuffing patterns)
- [ ] Alert on privilege escalation and administrative authentication events
- [ ] Retain authentication logs per organizational retention policy (minimum 12 months)
- [ ] **(Enhanced)** Deploy user and entity behavior analytics (UEBA) for identity threat detection
- [ ] **(Enhanced)** Integrate identity logs into SIEM/SOAR for automated response

---

## 11. Privacy Controls

- [ ] **(Critical)** Collect only the minimum identity attributes necessary for the transaction
- [ ] **(Critical)** Provide clear notice about identity data collection and usage
- [ ] **(Critical)** Obtain meaningful consent for identity data processing
- [ ] Minimize identity data retention (delete when no longer needed)
- [ ] Support unlinkability where possible (prevent correlation across services)
- [ ] Implement data subject access and deletion capabilities for identity data
- [ ] **(Enhanced)** Conduct privacy impact assessments for identity systems

---

## 12. Documentation and Evidence

- [ ] **(Critical)** Document the organization's digital identity architecture and assurance level selections
- [ ] **(Critical)** Maintain records of identity proofing for each IAL level
- [ ] **(Critical)** Document MFA deployment coverage and authenticator type distribution
- [ ] Maintain federation trust relationship documentation
- [ ] Document password policy settings and compliance with SP 800-63B
- [ ] Retain evidence of periodic access reviews
- [ ] **(Enhanced)** Generate automated identity compliance reports for auditors and assessors

---

## Need Help?

Petronella Technology Group, Inc. provides end-to-end digital identity implementation services, from gap assessment through FIDO2 deployment, powered by PTG's private AI infrastructure for behavioral analytics and threat detection.

- **Call:** 919-348-4912
- **Visit:** [petronellatech.com/compliance/nist-800-63-digital-identity/](https://www.petronellatech.com/compliance/nist-800-63-digital-identity/)
- **Service Packages:** [petronellatech.com/compliance/packages/](https://www.petronellatech.com/compliance/packages/)

Copyright 2026 Petronella Technology Group, Inc. Licensed under [MIT](LICENSE).
