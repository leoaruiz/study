# Module 10 Study Guide: Operational Controls

Dec 3, 2026 · @Leo

## How to use this guide

Module 10 covers the "operational" control families in SP 800-53 r4: Awareness and Training (AT), Configuration Management (CM), Contingency Planning (CP), Incident Response (IR), Maintenance (MA), Media Protection (MP), Physical and Environmental Protection (PE), Personnel Security (PS) and System and Information Integrity (SI). These are the controls people carry out, so the exam leans on definitions: RTO versus MTD, hot versus warm site, clear versus purge.

| Pomodoro | Topic | Handbook section |
| --- | --- | --- |
| 1 | Training and configuration management | AT and CM |
| 2 | Contingency planning | CP |
| 3 | Incident response, maintenance and media | IR, MA and MP |
| 4 | Physical, personnel and system integrity | PE, PS and SI |

## Pomodoro 1: Training and configuration management

**The scenario.** A contractor runs the agency's firewall. Do they need role-based security training? Yes: AT-3 applies to personnel and contractors with security roles.

| Control | Remember |
| --- | --- |
| AT-2 Security Awareness Training | **Everyone** who uses the system |
| AT-3 Role-Based Security Training | People and contractors with **security roles** |
| AT-4 Security Training Records | Keep the records |
| Training, testing and exercise (TT&E) | AT-2, AT-3, CP-3, CP-4, IR-2, IR-3, SA-16. Guidance: **SP 800-84** |

**Configuration management** (SP 800-128):

| Control | Remember |
| --- | --- |
| CM-2 Baseline Configuration | The documented, approved spec the system is built to: hardware, software, firmware, how they connect and where they sit |
| CM-3 Configuration Change Control | Approve and track changes |
| CM-4 Security Impact Analysis | Check a change's security effect before you make it |
| CM-5 | Access restrictions for change |
| CM-6 Configuration Settings | Secure settings, such as USGCB checklists |
| CM-7 Least Functionality | Turn off what isn't needed |
| CM-8 Component Inventory | Track every component |
| CM-9 | Configuration management plan |
| CM-10 / CM-11 | Software usage restrictions / user-installed software |

A **configuration item** is an identifiable part of a system (hardware, software, firmware, documentation) that's a discrete target of configuration control.

**SCAP names to keep straight:** **CPE** names platforms (OS, hardware, apps). **CCE** names configuration issues. **CVE** names software flaws. **CWE** names weakness types.

**Self-check before your break**

1. Who needs AT-2 training, and who needs AT-3?
2. Which SP covers test, training and exercise events?
3. What is the approved spec a system is built to called?
4. Which SCAP spec names platforms like operating systems and apps?
5. Which SCAP spec names configuration issues?

*Answers: Everyone; people with security roles · SP 800-84 · The baseline configuration (CM-2) · CPE · CCE*

## Pomodoro 2: Contingency planning

**The scenario.** The data center floods. How long can the mission be down? That's the **MTD**. How fast must this system be back? That's the **RTO**.

**SP 800-34 r1** is the contingency planning guide. The **Business Impact Analysis (BIA)** links the system to critical mission and business processes and characterizes the impact of a disruption.

| Term | Meaning |
| --- | --- |
| MTD (Maximum Tolerable Downtime) | Total outage time the owner or AO will accept for the mission process, all impacts included |
| RTO (Recovery Time Objective) | Max time a **system resource** can be down before hurting other resources, the mission and the MTD |
| RPO (Recovery Point Objective) | The point in time to which data must be recoverable (how much data you can lose) |

**Plan phases:** Activation and Notification, then Recovery, then **Reconstitution** (recovery finishes and normal operations resume). With the supporting information and appendices, that's the five main parts.

**Alternate sites:**

| Site | Readiness |
| --- | --- |
| Cold | Space and power, little else; slowest |
| Warm | Partly equipped |
| Hot | Fully equipped to take over quickly; may need a short delay to load the latest data |
| Mirrored | A hot site kept current in real time; essentially no delay |

**By FIPS 199 availability impact** (SP 800-34 Table 3-2): Low is tape backup and a cold site. **Moderate is optical backup or WAN/VLAN replication with a cold or warm site.** High is mirrored systems and disc replication with a hot site.

**Testing:** a **tabletop exercise** is discussion-based, in a classroom. A **functional exercise** has people actually perform their duties in a simulation. An **exercise** is a simulated emergency that validates one or more aspects of the plan.

| Control | Name |
| --- | --- |
| CP-2 | Contingency Plan |
| CP-3 | Contingency Training |
| CP-4 | Contingency Plan Testing |
| CP-6 / CP-7 | Alternate storage site / alternate processing site |
| CP-8 | Telecommunications Services |
| CP-9 | Information System Backup |
| CP-10 | Information System Recovery and Reconstitution |

**Self-check before your break**

1. Which variable is the total outage time the AO will accept?
2. Which variable is the max downtime for one system resource?
3. In which phase does normal operation resume?
4. Which site has everything needed but may need a short delay?
5. What is a discussion-based classroom exercise called?

*Answers: MTD · RTO · Reconstitution · Hot site · Tabletop exercise*

## Pomodoro 3: Incident response, maintenance and media

**The scenario.** Malware is installed on a workstation and the antivirus missed it. Which US-CERT category is that, and how fast do you report? CAT 3, Malicious Code, daily (within 1 hour if widespread).

**FISMA** requires agencies to report incidents to the federal incident response center, **US-CERT**. Guidance: **SP 800-61**.

**Incident response life cycle:** Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post-Incident Activity. There's no "initiation" phase.

| US-CERT category (course version) | Timeframe |
| --- | --- |
| CAT 1 Unauthorized Access | Within 1 hour |
| CAT 2 Denial of Service | Within 2 hours |
| CAT 3 Malicious Code | Daily (1 hour if widespread) |
| CAT 4 Inappropriate Usage | Weekly |
| CAT 5 Scans, Probes, Attempted Access | Monthly |
| CAT 6 Investigation | Not applicable |

**IDPS detection methods** (SP 800-94): **signature-based** matches known threats; **anomaly-based** compares a profile of normal behavior to what it sees; **stateful protocol analysis** compares against vendor profiles of benign protocol activity.

**Maintenance:** MA-2 controlled maintenance, MA-3 tools, **MA-4 nonlocal maintenance** (done by people communicating over a network, internal or external), MA-5 maintenance personnel, MA-6 timely maintenance.

**Media sanitization** (SP 800-88):

| Method | Use |
| --- | --- |
| Clear | Overwrite; protects against simple recovery. Fine for lower-risk reuse |
| Purge | Defeats laboratory recovery. **High-confidentiality drive reused inside the agency: purge** |
| Destroy | The media can't be reused (shred, disintegrate, incinerate) |
| Paper with sensitive PII | **Cross-cut shredding** (1 mm by 5 mm particles or smaller) |

MP controls: MP-2 access, MP-3 marking, MP-4 storage, MP-5 transport, MP-6 sanitization, MP-7 use, MP-8 downgrading.

**Self-check before your break**

1. Which law requires incident reporting to US-CERT?
2. What is the third phase of the incident response life cycle?
3. Which IDPS method builds profiles of normal behavior?
4. A high-confidentiality hard drive is being reused internally. Clear, purge or destroy?
5. What is maintenance done over a network called?

*Answers: FISMA · Containment, eradication and recovery · Anomaly-based detection · Purge · Nonlocal maintenance (MA-4)*

## Pomodoro 4: Physical, personnel and system integrity

**The scenario.** An employee teleworks from home. Is the kitchen table covered by a control? Yes: **PE-17 Alternate Work Site** includes private residences, with **SP 800-46** as guidance.

**Physical and environmental (PE):** access authorizations and control (PE-2, PE-3), monitoring (PE-6), visitor records (PE-8), power, emergency shutoff, power and lighting (PE-9 to PE-12), fire, temperature and water (PE-13 to PE-15), and alternate work site (PE-17). Physical access overlaps with IA through **HSPD-12** and **FIPS 201** (the PIV card).

**Personnel security (PS):** PS-2 position risk designation, PS-3 screening, **PS-4 termination**, PS-5 transfer, PS-6 access agreements, PS-7 third-party personnel, PS-8 sanctions.

**Auditor tip on PS-4.** A list of closed accounts is **necessary but not sufficient**. You also need the list of terminated people and the list of active accounts, so you can find terminated people who still have access.

**System and information integrity (SI):** SI-2 flaw remediation (patching), SI-3 malicious code protection, SI-4 system monitoring, SI-5 security alerts and advisories, SI-7 software, firmware and information integrity, SI-8 spam, SI-10 input validation, SI-11 error handling. **Software assurance** lives in the SI family.

**Cloud:** **FedRAMP** is the GSA program for a cost-effective, risk-based approach to cloud services.

**Self-check before your break**

1. Which control covers teleworking from home?
2. Which policy and standard tie physical access to identity?
3. Is a list of closed accounts enough to test PS-4?
4. Which family addresses software assurance?
5. Which GSA program covers cloud services?

*Answers: PE-17 Alternate Work Site · HSPD-12 and FIPS 201 · No, it's necessary but not sufficient · SI · FedRAMP*

## Control IDs: questions with answers

Drill these as flashcards: see the ID, say the name.

| # | Question | Answer |
| --- | --- | --- |
| AT | AT-2 | Security Awareness Training |
| AT | AT-3 | Role-Based Security Training |
| AT | AT-4 | Security Training Records |
| CM | CM-2 | Baseline Configuration |
| CM | CM-3 | Configuration Change Control |
| CM | CM-4 | Security Impact Analysis |
| CM | CM-5 | Access Restrictions for Change |
| CM | CM-6 | Configuration Settings |
| CM | CM-7 | Least Functionality |
| CM | CM-8 | Information System Component Inventory |
| CM | CM-9 | Configuration Management Plan |
| CM | CM-10 | Software Usage Restrictions |
| CM | CM-11 | User-Installed Software |
| CP | CP-2 | Contingency Plan |
| CP | CP-3 | Contingency Training |
| CP | CP-4 | Contingency Plan Testing |
| CP | CP-6 | Alternate Storage Site |
| CP | CP-7 | Alternate Processing Site |
| CP | CP-8 | Telecommunications Services |
| CP | CP-9 | Information System Backup |
| CP | CP-10 | Information System Recovery and Reconstitution |
| IR | IR-2 | Incident Response Training |
| IR | IR-3 | Incident Response Testing |
| MA | MA-2 | Controlled Maintenance |
| MA | MA-3 | Maintenance Tools |
| MA | MA-4 | Nonlocal Maintenance |
| MA | MA-5 | Maintenance Personnel |
| MA | MA-6 | Timely Maintenance |
| MP | MP-2 | Media Access |
| MP | MP-3 | Media Marking |
| MP | MP-4 | Media Storage |
| MP | MP-5 | Media Transport |
| MP | MP-6 | Media Sanitization |
| MP | MP-7 | Media Use |
| MP | MP-8 | Media Downgrading |
| PE | PE-2 | Physical Access Authorizations |
| PE | PE-3 | Physical Access Control |
| PE | PE-4 | Access Control for Transmission Medium |
| PE | PE-5 | Access Control for Output Devices |
| PE | PE-6 | Monitoring Physical Access |
| PE | PE-8 | Visitor Access Records |
| PE | PE-9 | Power Equipment and Cabling |
| PE | PE-10 | Emergency Shutoff |
| PE | PE-11 | Emergency Power |
| PE | PE-12 | Emergency Lighting |
| PE | PE-13 | Fire Protection |
| PE | PE-14 | Temperature and Humidity Controls |
| PE | PE-15 | Water Damage Protection |
| PE | PE-16 | Delivery and Removal |
| PE | PE-17 | Alternate Work Site |
| PE | PE-18 | Location of Information System Components |
| PE | PE-19 | Information Leakage |
| PE | PE-20 | Asset Monitoring and Tracking |
| PS | PS-2 | Position Risk Designation |
| PS | PS-3 | Personnel Screening |
| PS | PS-4 | Personnel Termination |
| PS | PS-5 | Personnel Transfer |
| PS | PS-6 | Access Agreements |
| PS | PS-7 | Third-Party Personnel Security |
| PS | PS-8 | Personnel Sanctions |
| SI | SI-2 | Flaw Remediation |
| SI | SI-3 | Malicious Code Protection |
| SI | SI-4 | Information System Monitoring |
| SI | SI-5 | Security Alerts, Advisories, and Directives |
| SI | SI-6 | Security Function Verification |
| SI | SI-7 | Software, Firmware, and Information Integrity |
| SI | SI-8 | Spam Protection |
| SI | SI-10 | Information Input Validation |
| SI | SI-11 | Error Handling |
| SI | SI-12 | Information Handling and Retention |
| SI | SI-16 | Memory Protection |

## Handbook questions with answers

| # | Question | Answer |
| --- | --- | --- |
| 10-1 | Which US law requires agencies to report incidents to a federal incident response center? | FISMA |
| 10-2 | Which control family addresses software assurance? | SI (System and Information Integrity) |
| 10B-1 | Which SCAP spec gives standard names for operating systems, hardware and applications? | CPE |
| 10B-2 | An identifiable part of a system that's a discrete target of configuration control is a: | Configuration item |
| 10B-3 | Which SP covers test, training and exercise (TT&E) events? | SP 800-84 |
| 10D-1 | Max time a system resource can be unavailable before unacceptable impact on the MTD? | RTO |
| 10D-2 | What correlates the system with critical mission processes to characterize disruption impact? | Business Impact Analysis (BIA) |
| 10D-3 | What is the US-CERT reporting timeframe for security incidents? | Within 1 hour of identification by the agency's top-level CSIRT, SOC or IT department |
| 10F-1 | Which FIPS 140-2 level requires identity-based authentication? | Level 3 |
| 10F-2 | Which FIPS specifies AES (Rijndael)? | FIPS 197 |
| 10F-3 | SP 800-88 disposal method for paper medical records with sensitive PII? | Cross-cut shredding |
| 10F-4 | Supporting guideline for PE-17 Alternate Work Site? | SP 800-46 |
| 10G-1 | Which policy and standard set the common federal ID? | HSPD-12 and FIPS 201 |
| 10H-1 | Which GSA program covers a risk-based approach to cloud services? | FedRAMP |

## Practice exam questions

Q: A simulated emergency that validates one or more aspects of an ISCP is a:
- [ ] ISCP test
- [x] ISCP exercise
- [ ] ISCP training
- [ ] ISCP drill
Why: SP 800-34 r1 paragraph 3.5.3.

Q: What is the US-CERT category and timeframe for a CAT 3 incident?
- [ ] Denial of Service, 2 hours
- [x] Malicious Code, daily
- [ ] Unauthorized Scan, monthly
- [ ] Inappropriate Usage, daily
Why: CAT 3 is malicious code, reported daily, or within 1 hour if widespread.

Q: Which SCAP specification gives standard names for operating systems, hardware and applications?
- [x] CPE
- [ ] CVE
- [ ] CCE
- [ ] CWE
Why: SP 800-128. CVE names flaws, CCE configuration issues, CWE weakness types.

Q: The maximum time a system resource can be unavailable before unacceptable impact on other resources, the mission and the MTD is the:
- [ ] RPO
- [ ] MTTF
- [ ] MTD
- [x] RTO
Why: SP 800-34 r1 paragraph 3.2.1.

Q: In which contingency plan phase are recovery activities completed and normal operations resumed?
- [ ] Activation
- [ ] Notification
- [ ] Recovery
- [x] Reconstitution
Why: SP 800-34 r1 paragraph 4.4.

Q: All of these are part of the incident handling process EXCEPT:
- [x] Initiation
- [ ] Containment
- [ ] Eradication
- [ ] Recovery
Why: SP 800-61 phases: preparation, detection and analysis, containment/eradication/recovery, post-incident.

Q: Teleworking from an employee's home falls under which control?
- [x] PE-17 Alternate Work Site
- [ ] AC-17 Remote Access
- [ ] PE-3 Physical Access Control
- [ ] PS-6 Access Agreements
Why: PE-17 supplemental guidance includes private residences.

Q: Which alternate site has everything needed for full processing but may have a short delay?
- [ ] Cold site
- [ ] Warm site
- [x] Hot site
- [ ] Mirrored site
Why: A mirrored site is the no-delay special case of a hot site.

Q: The documented, approved specification a system is built to, including components, connections and locations, is the:
- [ ] System security plan
- [ ] Risk matrix
- [x] Baseline configuration
- [ ] Minimum security requirements
Why: CM-2.

Q: Personnel meet in a classroom to discuss their roles and responses in an emergency. That is a:
- [ ] Delphi method
- [x] Tabletop exercise
- [ ] Situational awareness exercise
- [ ] Functional exercise
Why: SP 800-34 r1. A functional exercise has people actually perform their duties.

Q: Role-based security training (AT-3) is required for:
- [ ] All agency computer users
- [x] Personnel and contractors with security roles
- [ ] External users who submit information to an agency site
- [ ] All users and all external users
Why: Everyone gets awareness training (AT-2); role-based training is for security roles.

Q: An IDPS that compares profiles of normal behavior to observed events uses:
- [ ] Signature-based detection
- [ ] Network behavior analysis
- [x] Anomaly-based detection
- [ ] Stateful protocol analysis
Why: SP 800-94 paragraph 2.3.2.

Q: SP 800-88's recommended disposal for paper medical records with sensitive PII is:
- [ ] A classified recycling bin
- [ ] Purge
- [ ] A controlled refuse area
- [x] Cross-cut shredding
Why: SP 800-88 Table A-1. Purge doesn't apply to paper.

Q: Testing PS-4, the client gives you a list of accounts closed during the audit period. That list is:
- [ ] Necessary and sufficient
- [x] Necessary but not sufficient
- [ ] Sufficient but not necessary
- [ ] Not applicable
Why: You also need the terminated personnel list and active accounts to find people who kept access.

Q: A hard drive with high-confidentiality data will be reused inside the agency. Which sanitization?
- [ ] Clear
- [x] Purge
- [ ] Degauss
- [ ] Destroy
Why: SP 800-88 decision flow. Clear isn't enough for high confidentiality; degauss and destroy ruin the drive.

Q: Which FIPS 140-2 level adds environmental protection?
- [ ] Level 1
- [ ] Level 2
- [ ] Level 3
- [x] Level 4
Why: Level 4 protects against voltage and temperature outside normal range.

Q: Maintenance done by people communicating over an internal or external network is:
- [ ] Remote access
- [ ] Remote controlled maintenance
- [x] Nonlocal maintenance
- [ ] Timely maintenance
Why: MA-4.

Q: The right backup and site combination for a FIPS 199 availability MODERATE system is:
- [ ] Optical and hot site
- [ ] Tape and warm site
- [x] WAN/VLAN replication and cold site
- [ ] WAN and disc replication
Why: SP 800-34 Table 3-2: optical or WAN/VLAN replication with a cold or warm site.

Q: The total outage time the system owner or AO will accept, including all impacts, is the:
- [ ] MTBF
- [x] MTD
- [ ] RTO
- [ ] RPO
Why: Maximum Tolerable Downtime, SP 800-34 r1.

Q: Which SCAP specification is the dictionary of system configuration issues?
- [ ] CPE
- [ ] CVE
- [x] CCE
- [ ] CWE
Why: SP 800-117 Table 2-1.

Q: Which law requires agencies to report security incidents to US-CERT?
- [ ] Privacy Act
- [ ] E-Government Act Title II
- [x] FISMA
- [ ] Clinger-Cohen Act
Why: FISMA 2002, strengthened by FISMA 2014.
