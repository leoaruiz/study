# Module 9 Study Guide: Technical Controls

Dec 3, 2026 · @Leo

## How to use this guide

Module 9 covers the "technical" control families in SP 800-53 r4: Access Control (AC), Audit and Accountability (AU), Identification and Authentication (IA) and System and Communications Protection (SC). Cryptography runs through all of them, so it comes first. For every question, ask: which control is this, and which SP or FIPS backs it up?

| Pomodoro | Topic | Handbook section |
| --- | --- | --- |
| 1 | Cryptography basics and FIPS 140-2 | Crypto overview |
| 2 | Access Control, wireless and Bluetooth | A |
| 3 | Audit, identity and e-authentication | B and C |
| 4 | SC: firewalls, VPNs, TLS, IPSec and DNS | D |

## Pomodoro 1: Cryptography basics and FIPS 140-2

**The scenario.** An auditor finds a system "encrypting" with RC4 and asks if that's acceptable. You need to know which algorithms are FIPS-approved.

**Crypto services** (SP 800-57 Part 1): confidentiality, data integrity, authentication, authorization and **non-repudiation**. Availability is a security objective, but cryptography doesn't provide it.

| Concept | Remember |
| --- | --- |
| Symmetric (secret key) | One shared key. Approved: **AES** and **3DES-EDE** (3-key TDEA). Not approved: DES, IDEA, RC4, Blowfish |
| AES (FIPS 197) | Keys of **128, 192 or 256 bits**; 128-bit block. There is no AES-384 |
| Asymmetric (public key) | Key pair. RSA, DSA, ECDSA, Diffie-Hellman (key exchange) |
| Hash (FIPS 180-4) | One-way fingerprint for integrity (SHA family) |
| MAC | Cryptographic checksum between two parties who **share a secret key** |
| HMAC (FIPS 198-1) | A MAC built from a hash function plus a secret key |
| Digital signature (FIPS 186-4, DSS) | Gives integrity, origin authentication and **non-repudiation** |
| SP 800-57 / SP 800-107 | Key management / applications of approved hash algorithms (think DSS and HMAC) |
| S/MIME (SP 800-49) | Uses **PKCS #7** format and **X.509** certificates |

**FIPS 140-2 security levels** for cryptographic modules:

| Level | Adds |
| --- | --- |
| 1 | Basic: at least one approved algorithm, production-grade parts (a PC encryption board) |
| 2 | **Tamper-evidence** (seals, coatings) and **role-based** authentication |
| 3 | **Tamper-resistance**, **identity-based** authentication, zeroization of CSPs when opened, separate ports for plaintext CSPs |
| 4 | Complete protection envelope, immediate zeroization on any penetration, **environmental** failure protection (voltage, temperature) |

**Self-check before your break**

1. Which crypto service does a digital signature give you that a MAC doesn't?
2. Name the two FIPS-approved symmetric algorithms.
3. What are the three AES key lengths?
4. Which FIPS 140-2 level first requires identity-based authentication?
5. Which standard defines HMAC?

*Answers: Non-repudiation · AES and 3DES-EDE · 128, 192 and 256 bits · Level 3 · FIPS 198-1*

## Pomodoro 2: Access Control, wireless and Bluetooth

**The scenario.** Traffic from the internet claims to come from inside the agency. Which control blocks it? **AC-4 Information Flow Enforcement.**

| Control | Remember |
| --- | --- |
| AC-2 Account Management | Create, enable, review, disable accounts |
| AC-3 Access Enforcement | Enforces approved authorizations |
| AC-4 Information Flow Enforcement | Controls where data flows: blocks spoofed inside traffic, keeps export-controlled data off the internet |
| AC-5 / AC-6 | Separation of duties / least privilege |
| AC-7 | Unsuccessful logon attempts (lockout) |
| AC-8 | System use notification (the logon banner) |
| AC-11 / AC-12 | Session lock / session termination |
| AC-14 | Actions allowed without identification or authentication |
| AC-17 Remote Access | Dial-up, broadband and wireless are remote access methods. A **VPN is not** a method; it's the encryption used over one. SP 800-46 |
| AC-18 Wireless Access | SP 800-97, SP 800-48, SP 800-153 |
| AC-19 Mobile Devices | SP 800-124, SP 800-114 |

**Wireless.** Of WEP, TKIP and CCMP, only **CCMP** uses a FIPS-approved core algorithm (AES), so NIST requires CCMP for federal 802.11 WLANs (SP 800-97). WPA2 is 802.11i and replaces TKIP with CCMP. WPA-Personal uses a pre-shared key; WPA-Enterprise uses 802.1X with a RADIUS server.

**Bluetooth security modes** (SP 800-121):

| Mode | Meaning |
| --- | --- |
| 1 | Non-secure. "Promiscuous": never starts authentication or encryption |
| 2 | Service-level enforced, security starts after link setup |
| 3 | Link-level enforced, security before the link is set up |
| 4 | Service-level enforced (Bluetooth 2.1+), uses Secure Simple Pairing |

**Intrusion detection and prevention:** SP 800-94.

**Self-check before your break**

1. Which control covers the logon banner?
2. Which wireless encryption mechanism does NIST require for federal WLANs?
3. Which Bluetooth mode is "promiscuous"?
4. Is a VPN a remote access method?
5. Which SP covers IDPS?

*Answers: AC-8 System Use Notification · CCMP · Security Mode 1 · No, it's encryption used over a remote connection · SP 800-94*

## Pomodoro 3: Audit, identity and e-authentication

**The scenario.** A user swears they never approved a payment. Which control is meant to stop that denial? **AU-10 Non-repudiation**, delivered with digital signatures.

| Control | Remember |
| --- | --- |
| AU-2 Audit Events | Which events to log; SP 800-92 log management |
| AU-3 | Content of audit records (what, when, where, source, outcome, who) |
| AU-4 / AU-5 | Storage capacity / response to audit processing failures |
| AU-6 | Audit review, analysis and reporting |
| AU-8 | Time stamps |
| AU-9 | Protection of audit information |
| AU-10 | Non-repudiation |
| AU-11 Audit Record Retention | **NARA** General Records Schedules set federal retention policy |
| AU-12 | Audit generation |

**Identity.** **HSPD-12** is the policy for a common identification standard for federal employees and contractors. **FIPS 201** is the PIV standard (PIV-I meets the control objectives, PIV-II the interoperability requirements). Supporting SPs: 800-73 interfaces, 800-76 biometrics, 800-78 crypto algorithms and key sizes.

**Authenticators** (IA-5) include passwords, tokens, biometrics, PKI certificates and key cards. Identification is not an authenticator; it's what authenticators prove.

**E-authentication levels** (OMB M-04-04 and SP 800-63):

| Level | Requirement |
| --- | --- |
| 1 | No identity proofing; some confidence it's the same claimant |
| 2 | Single-factor; identity proofing begins |
| 3 | Multi-factor (soft, hard or one-time password tokens) |
| 4 | Multi-factor with a **hard** cryptographic token (FIPS 140-2 Level 2 overall, Level 3 physical) |

**Self-check before your break**

1. Which agency's schedules govern audit record retention?
2. Which directive set the common federal ID standard?
3. Which e-authentication level first requires multi-factor?
4. Which e-authentication level requires a hard token?
5. Which crypto service establishes non-repudiation?

*Answers: NARA · HSPD-12 · Level 3 · Level 4 · Digital signature*

## Pomodoro 4: SC: firewalls, VPNs, TLS, IPSec and DNS

**The scenario.** A teleworker needs the agency email server from a hotel. That's a **host-to-gateway** VPN.

**Firewall types** (SP 800-41):

| Type | Remember |
| --- | --- |
| Packet filtering | Most basic; stateless, looks at addresses and ports |
| Stateful inspection | Tracks connection **state** and blocks packets that deviate from it |
| Application firewall | Stateful plus checking how the application protocol behaves |
| Application-proxy gateway | A proxy agent sits between client and server; deepest inspection |
| Web application firewall | Protects web servers (HTTP) |

**VPNs.** Federal agencies may use **IPSec** (SP 800-77) and **SSL/TLS** VPNs (SP 800-113), but not SSLv3. TLS 1.0 is the same as SSL 3.1. Approved TLS ciphers: **AES** and **3DES-EDE** (SP 800-52).

**IPSec pieces:**

| Part | Job |
| --- | --- |
| AH | Integrity for headers and data, plus authentication. No encryption |
| ESP | Encryption and integrity (encryption can be nulled) |
| IKE | Negotiates settings, authenticates endpoints, manages keys and channels |
| IPComp | Optional payload compression before encryption |
| Transport mode | No new IP header, so used **host-to-host** |
| Tunnel mode | New IP header; used with gateways |

**VPN models:** gateway-to-gateway (two networks), host-to-gateway (remote user to network), host-to-host (two computers).

**DNS.** **DNSSEC** protects query/response with digital signatures (SP 800-81-2; SC-20 to SC-22). TSIG authenticates DNS database updates.

**Other SC references:** SP 800-58 VoIP (SC-19), SP 800-28 mobile code (SC-18), SP 800-111 storage encryption, SC-28 protection of information at rest.

**Self-check before your break**

1. Which firewall type tracks connection state?
2. Which IPSec protocol negotiates keys and security parameters?
3. Which IPSec mode is used host-to-host?
4. Which two VPN technologies are approved for federal use?
5. Which SP covers VoIP security?

*Answers: Stateful inspection · IKE · Transport mode · IPSec and TLS · SP 800-58*

## Control IDs: questions with answers

Drill these as flashcards: see the ID, say the name.

| # | Question | Answer |
| --- | --- | --- |
| AC | AC-2 | Account Management |
| AC | AC-3 | Access Enforcement |
| AC | AC-4 | Information Flow Enforcement |
| AC | AC-5 | Separation of Duties |
| AC | AC-6 | Least Privilege |
| AC | AC-7 | Unsuccessful Logon Attempts |
| AC | AC-8 | System Use Notification |
| AC | AC-10 | Concurrent Session Control |
| AC | AC-11 | Session Lock |
| AC | AC-12 | Session Termination |
| AC | AC-14 | Permitted Actions without Identification or Authentication |
| AC | AC-17 | Remote Access |
| AC | AC-18 | Wireless Access |
| AC | AC-19 | Access Control for Mobile Devices |
| AC | AC-20 | Use of External Information Systems |
| AC | AC-21 | Information Sharing |
| AC | AC-22 | Publicly Accessible Content |
| AU | AU-2 | Audit Events |
| AU | AU-3 | Content of Audit Records |
| AU | AU-4 | Audit Storage Capacity |
| AU | AU-5 | Response to Audit Processing Failures |
| AU | AU-6 | Audit Review, Analysis, and Reporting |
| AU | AU-7 | Audit Reduction and Report Generation |
| AU | AU-8 | Time Stamps |
| AU | AU-9 | Protection of Audit Information |
| AU | AU-10 | Non-repudiation |
| AU | AU-11 | Audit Record Retention |
| AU | AU-12 | Audit Generation |
| IA | IA-2 | Identification and Authentication (Organizational Users) |
| IA | IA-3 | Device Identification and Authentication |
| IA | IA-4 | Identifier Management |
| IA | IA-5 | Authenticator Management |
| IA | IA-6 | Authenticator Feedback |
| IA | IA-7 | Cryptographic Module Authentication |
| IA | IA-8 | Identification and Authentication (Non-Organizational Users) |
| SC | SC-2 | Application Partitioning |
| SC | SC-3 | Security Function Isolation |
| SC | SC-4 | Information in Shared Resources |
| SC | SC-5 | Denial of Service Protection |
| SC | SC-7 | Boundary Protection |
| SC | SC-8 | Transmission Confidentiality and Integrity |
| SC | SC-10 | Network Disconnect |
| SC | SC-12 | Cryptographic Key Establishment and Management |
| SC | SC-13 | Cryptographic Protection |
| SC | SC-15 | Collaborative Computing Devices |
| SC | SC-17 | Public Key Infrastructure Certificates |
| SC | SC-18 | Mobile Code |
| SC | SC-19 | Voice Over Internet Protocol |
| SC | SC-20 | Secure Name/Address Resolution Service (Authoritative Source) |
| SC | SC-21 | Secure Name/Address Resolution Service (Recursive or Caching Resolver) |
| SC | SC-22 | Architecture and Provisioning for Name/Address Resolution Service |
| SC | SC-23 | Session Authenticity |
| SC | SC-24 | Fail in Known State |
| SC | SC-28 | Protection of Information at Rest |
| SC | SC-39 | Process Isolation |

## Handbook questions with answers

| # | Question | Answer |
| --- | --- | --- |
| 9A-1 | Which SP do you use to evaluate an IDPS implementation? | SP 800-94 r1 |
| 9A-2 | What AES-based wireless encryption mechanism does 802.11i use? | CCMP |
| 9A-3 | In which mode are Bluetooth devices "promiscuous"? | Security Mode 1 |
| 9C-1 | Non-repudiation is established with which crypto service? | Digital signature |
| 9C-2 | Which policy sets a common ID standard for federal employees and contractors? | HSPD-12 |
| 9C-3 | Which control protects against someone falsely denying an action? | AU-10 Non-repudiation |
| 9C-4 | Which e-authentication level requires multi-factor with a hard token? | Level 4 |
| 9D-1 | Which firewall tracks connection state and blocks packets that deviate? | Stateful inspection |
| 9D-2 | Which VPN technologies are approved for federal agencies? | IPSec and SSL/TLS (not SSLv3) |
| 9D-3 | Which IPSec protocol negotiates settings, authenticates endpoints and manages keys? | Internet Key Exchange (IKE) |

## Practice exam questions

Q: Which of these is NOT a remote access method?
- [ ] Dial-up
- [ ] Broadband
- [x] VPN
- [ ] Wireless
Why: AC-17 lists dial-up, broadband and wireless. A VPN is encryption used over a remote connection.

Q: Which pair of VPN technologies is approved for federal agencies?
- [ ] TKIP and IPSec
- [x] IPSec and TLS
- [ ] TLS and SSLv3
- [ ] SSLv3 and TKIP
Why: SP 800-77 and SP 800-113. SSLv3 isn't FIPS-approved and TKIP isn't a VPN technology.

Q: Which agency sets federal policy on record retention?
- [ ] OMB
- [ ] DHS
- [x] National Archives (NARA)
- [ ] OPM
Why: AU-11 points to the NARA General Records Schedules.

Q: SP 800-57 and SP 800-107 give guidance on which kinds of algorithms?
- [x] DSS and HMAC
- [ ] AES and 3DES
- [ ] X.509 and PKCS #1
- [ ] CCMP and TKIP
Why: Key management and applications of approved hash algorithms.

Q: Which is NOT a user authenticator?
- [ ] Tokens
- [ ] Biometrics
- [x] Identification
- [ ] PKI certificates
Why: IA-5. Identification is what authenticators prove.

Q: Which pair of TLS encryption mechanisms is approved for federal use?
- [ ] IDEA and AES
- [ ] RC4-128 and 3DES-EDE
- [x] 3DES-EDE and AES
- [ ] IDEA and RC4-128
Why: SP 800-52 approves AES and 3DES-EDE cipher suites.

Q: Which IETF specification secures DNS queries with digital signatures?
- [ ] TSIG
- [ ] GSS-TSIG
- [ ] SIG
- [x] DNSSEC
Why: SP 800-81-2. TSIG authenticates DNS database updates.

Q: Which is NOT a cryptographic security service?
- [ ] Confidentiality
- [x] Availability
- [ ] Integrity
- [ ] Authentication
Why: SP 800-57. Availability is a security objective, but crypto doesn't provide it.

Q: IPSec protects the integrity of data in transit using:
- [ ] MAC
- [x] AH
- [ ] DNSSEC
- [ ] RSA
Why: SP 800-77: AH protects headers and data. The MAC is the algorithm AH uses inside.

Q: Which SP covers privacy and legal issues with VoIP?
- [ ] SP 800-28
- [ ] SP 800-88
- [x] SP 800-58
- [ ] SP 800-78
Why: SP 800-58 is Security Considerations for VoIP Systems. 800-28 is mobile code, 800-88 media sanitization, 800-78 PIV crypto.

Q: Blocking outside traffic that claims to come from inside the organization is which control?
- [x] AC-4 Information Flow Enforcement
- [ ] AC-3 Access Enforcement
- [ ] AC-8 System Use Notification
- [ ] AC-14 Permitted Actions without Identification or Authentication
Why: AC-4 supplemental guidance uses this exact example.

Q: Teleworkers on unsecured networks reaching agency email most often use which VPN model?
- [ ] Gateway-to-gateway
- [x] Host-to-gateway
- [ ] Host-to-host
- [ ] Gateway-to-host
Why: SP 800-77. The traveler has no gateway, and the host starts the connection.

Q: Because transport mode can't alter or create an IP header, it is generally used in:
- [ ] Gateway-to-gateway
- [ ] Host-to-gateway
- [x] Host-to-host
- [ ] Gateway-to-host
Why: Any gateway architecture has to rewrite the IP address, which needs tunnel mode.

Q: Which IPSec protocol can compress traffic?
- [ ] AH
- [ ] ESP
- [x] IPComp
- [ ] IKE
Why: IPComp optionally compresses payloads before encryption.

Q: Which two names refer to the same protocol?
- [ ] SSL 3.2 and TLS 1.1
- [x] SSL 3.1 and TLS 1.0
- [ ] TLS 1.0 and TLS 1.1
- [ ] SSL 3.2 and SSL 3.1
Why: SP 800-113: TLS 1.0 is SSL 3.1, and there is no SSL after 3.1.

Q: Which AES-based mechanism does 802.11i use for wireless encryption?
- [ ] TKIP
- [ ] WEP-128
- [x] CCMP
- [ ] CBC-MAC
Why: SP 800-97. CBC-MAC is used inside CCMP for integrity.

Q: Bluetooth devices that are "promiscuous" and never start security are in:
- [ ] Security Mode 4
- [ ] Encryption Level 1
- [x] Security Mode 1
- [ ] EAL4
Why: SP 800-121.

Q: Which control protects against someone falsely denying they performed an action?
- [ ] AU-5 Response to Audit Processing Failures
- [ ] SC-13 Cryptographic Protection
- [ ] ISO A.12.2.3 Message integrity
- [x] AU-10 Non-repudiation
Why: AU-10's control statement.

Q: What do two parties sharing a secret key use to authenticate information between them?
- [ ] Digital certificates
- [x] Message authentication codes
- [ ] Pre-master secret
- [ ] Elliptic curve token
Why: SP 800-57: MACs give data authentication and integrity when only the two parties hold the key.

Q: Which standard defines a MAC built from a hash function and a secret key?
- [ ] FIPS 186-4
- [ ] SP 800-57
- [ ] FIPS 180-4
- [x] FIPS 198-1 (HMAC)
Why: 186-4 is signatures and 180-4 is hashing, neither uses a shared key. 800-57 isn't a standard.

Q: Which data format and certificate standard does S/MIME use?
- [x] PKCS #7 and X.509
- [ ] 3DES and OpenPGP
- [ ] AES and PKCS #11
- [ ] PKCS #1 and DSS
Why: SP 800-49.

Q: Which is NOT a valid AES variant?
- [ ] AES-128
- [ ] AES-192
- [ ] AES-256
- [x] AES-384
Why: FIPS 197: keys of 128, 192 and 256 bits.

Q: Which FIPS 140-2 level first requires identity-based operator authentication?
- [ ] Level 1
- [ ] Level 2
- [x] Level 3
- [ ] Level 4
Why: Level 2 is role-based; Level 3 adds identity-based authentication and zeroization.

Q: Which e-authentication level is the first to require identity proofing?
- [ ] Level 1
- [x] Level 2
- [ ] Level 3
- [ ] Level 4
Why: SP 800-63: Level 1 has no identity proofing.
