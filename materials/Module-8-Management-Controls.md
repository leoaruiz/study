# Module 8 Study Guide: Management Controls

Dec 3, 2026 · @Leo

## How to use this guide

Module 8 tours the "management" control families in SP 800-53 r4: Program Management (PM), Planning (PL), Risk Assessment (RA), Security Assessment and Authorization (CA), System and Services Acquisition (SA), plus the privacy controls in Appendix J. For every question, ask yourself two things: which control is this, and which law or guide sits behind it?

| Pomodoro | Topic | Handbook section |
| --- | --- | --- |
| 1 | The catalog and Program Management | Overview, A |
| 2 | Planning, Risk Assessment and patching | B to D |
| 3 | CA and SA controls | E and F |
| 4 | Privacy controls and control ID drill | G |

## Pomodoro 1: The catalog and Program Management

**The scenario.** A new CISO asks which controls apply to the whole agency rather than one system. That's the PM family.

**The catalog at a glance.** SP 800-53 r4 has **18 families, 240 controls and 586 enhancements**, plus 8 privacy families in Appendix J. Revision 4 dropped the management/operational/technical class labels, but the course still uses them to organize study. The first control in every family except PM (XX-1) is the policy and procedures control.

**Priority codes** guide implementation order: P1 before P2 before P3. **P0** means the control isn't in any baseline. **PM controls aren't assigned to any baseline**; they're deployed organization-wide and usually inherited as common controls.

| Control | Name | Remember |
| --- | --- | --- |
| PM-1 | Information Security Program Plan | Documents program management controls and organization-defined common controls; approved by a senior official |
| PM-2 | Senior Information Security Officer | The SAISO/CISO |
| PM-3 | Information Security Resources | Capital planning: Exhibit 300 and Exhibit 53 |
| PM-4 | POA&M Process | OMB M-02-01 |
| PM-5 | Information System Inventory | A FISMA requirement |
| PM-6 | Measures of Performance | SP 800-55 |
| PM-7 | Enterprise Architecture | Aligned with the Federal Enterprise Architecture |
| PM-8 | Critical Infrastructure Plan | PPD-21 (replaced HSPD-7) |
| PM-9 | Risk Management Strategy | States risk tolerance, methods, mitigation and monitoring |
| PM-10 | Security Authorization Process | Requires the RMF and an AO for every system |
| PM-11 | Mission/Business Process Definition | Restates why categorization matters |
| PM-12 | Insider Threat Program | EO 13587 |
| PM-13 | Information Security Workforce |  |
| PM-14 | Testing, Training and Monitoring |  |
| PM-15 | Contacts with Security Groups and Associations |  |
| PM-16 | Threat Awareness Program |  |

**Capital planning (CPIC).** Every major investment needs an **Exhibit 300** (business case); major IT investments are also reported on the **Exhibit 53** (portfolio). POA&M corrective action and cost data feed the Exhibit 300s, then roll up into the Exhibit 53. SP 800-65 had a seven-step process for putting security into capital planning, but NIST withdrew it in 2018.

**Measuring performance.** SP 800-55 measures show how effective controls and the program are. SP 800-100 and SP 800-12 are the handbooks for writing plans, policies and procedures. The FEA's Business Reference Model is the basis for SP 800-60's information types.

**Self-check before your break**

1. Which family isn't assigned to any baseline?
2. What does priority code P0 mean?
3. Which two exhibits carry IT investment information?
4. Which control restates the importance of security categorization?
5. Which directive replaced HSPD-7 for critical infrastructure?

*Answers: Program Management (PM) · Not selected in any baseline · Exhibit 300 and Exhibit 53 · PM-11 · PPD-21*

## Pomodoro 2: Planning, Risk Assessment and patching

**The scenario.** An auditor asks for "all the plans." Plans live in PL and in several other families.

| Plan | Control | Guide |
| --- | --- | --- |
| System Security Plan | PL-2 | SP 800-18 |
| Rules of Behavior (signed before access) | PL-4 | SP 800-18 |
| Security CONOPS | PL-7 (P0) |  |
| Information Security Architecture | PL-8 |  |
| Contingency Plan | CP-2 | SP 800-34 |
| Configuration Management Plan | CM-9 | SP 800-128 |
| Incident Response Plan | IR-8 | SP 800-61 |
| Information Security Program Plan | PM-1 |  |
| Critical Infrastructure Plan | PM-8 | PPD-21 |
| Security Assessment Plan | CA-2a | SP 800-53A |

**Risk Assessment family.**

| Control | Name | Guide |
| --- | --- | --- |
| RA-2 | Security Categorization | FIPS 199, SP 800-60 |
| RA-3 | Risk Assessment | SP 800-30, SP 800-39 |
| RA-5 | Vulnerability Scanning | SP 800-40 |
| RA-6 | Technical Surveillance Countermeasures Survey | P0 |

A clearly defined authorization boundary comes first for both RA-2 and RA-3. **RA-3 must be partly done before other controls** so you can finish the first two RMF steps.

**Risk guidance history.** The original SP 800-30 was a risk *management* guide. SP 800-39 replaced it for risk management (Frame, Assess, Respond, Monitor). SP 800-30 r1 now covers only risk *assessment*, in four steps: **prepare, conduct, communicate, maintain**. The three RMF risk documents are SP 800-39, 800-30 r1 and 800-37; SP 800-14 is older and isn't one of them.

**Vulnerability sources** for RA-5: CVE, CWE, NVD and red team exercises. **CCE is not** a vulnerability source; it names configuration issues.

**Patch and Vulnerability Group (PVG).** SP 800-40 recommends a PVG that builds the system inventory, monitors for vulnerabilities and threats, prioritizes remediation, keeps a remediation database, tests and deploys fixes, automates patching, and verifies by scanning.

**Self-check before your break**

1. Which control covers Rules of Behavior?
2. Which RA control must be partly done before other controls?
3. What are the four steps of an SP 800-30 r1 risk assessment?
4. Is CCE a source of vulnerability information?
5. Which SP guides patch and vulnerability management?

*Answers: PL-4 · RA-3 · Prepare, conduct, communicate, maintain · No · SP 800-40*

## Pomodoro 3: CA and SA controls

**The scenario.** A program office plans to connect to another agency's system and buy a cloud service. You need CA-3 and SA-9.

**CA family** (the letters come from "Certification and Accreditation"; it implements RMF Steps 4 to 6).

| Control | Name | Remember |
| --- | --- | --- |
| CA-2 | Security Assessments | Assessment plan, assess, SAR to the AO (SP 800-53A) |
| CA-3 | System Interconnections | Interconnection Security Agreements (SP 800-47). **No ISA needed when both systems have the same AO** |
| CA-5 | Plan of Action and Milestones |  |
| CA-6 | Security Authorization | AOs must be federal employees |
| CA-7 | Continuous Monitoring | Updates the SSP, SAR and POA&M (SP 800-137) |
| CA-8 | Penetration Testing | The only basic CA control not in every baseline |
| CA-9 | Internal System Connections | Can authorize a whole class of devices (all printers) |

CA-3 covers dedicated connections, not email or web browsing. Continuous monitoring updates the SSP, SAR and POA&M, but **not the Security Assessment Plan**.

**SA family.**

| Control | Name | Remember |
| --- | --- | --- |
| SA-2 | Allocation of Resources | Security as a discrete budget line item |
| SA-3 | System Development Life Cycle | SP 800-64 |
| SA-4 | Acquisition Process | Security requirements in contracts (SP 800-35) |
| SA-5 | Information System Documentation | Admin and user docs |
| SA-8 | Security Engineering Principles | SP 800-160 |
| SA-9 | External Information System Services | FedRAMP; chain of trust with providers |
| SA-10 | Developer Configuration Management | SP 800-128 |
| SA-11 | Developer Security Testing and Evaluation |  |
| SA-12 | Supply Chain Protection | Defense-in-breadth; SP 800-161 |
| SA-15 | Development Process, Standards and Tools |  |
| SA-16 | Developer-Provided Training |  |
| SA-17 | Developer Security Architecture and Design |  |

**Trustworthiness** (SA-13) rests on two factors: **security functionality** and **security assurance**. **Criticality analysis** (SA-14) drives supply chain protection.

**Testing COTS products.** Two programs: **Common Criteria** (NIAP CCEVS) and the NIST **Cryptographic Module Validation Program** (FIPS 140-2). SP 800-14 holds the generally accepted security principles; SP 800-27 the engineering principles.

**Self-check before your break**

1. When is an Interconnection Security Agreement not required?
2. Which three documents does continuous monitoring keep updating?
3. Which SP guides interconnecting systems?
4. Name the two factors of trustworthiness.
5. Name the two programs that test COTS security products.

*Answers: When both systems have the same AO · SSP, SAR and POA&M · SP 800-47 · Security functionality and security assurance · Common Criteria and the Cryptographic Module Validation Program*

## Pomodoro 4: Privacy controls

**The scenario.** A system collects Social Security numbers. Which extra controls apply?

Appendix J of SP 800-53 r4 adds **eight privacy families**. They aren't in any baseline; they apply to every system with PII.

| Family | Name | Examples |
| --- | --- | --- |
| AP | Authority and Purpose | AP-1 Authority to Collect, AP-2 Purpose Specification |
| AR | Accountability, Audit and Risk Management | Privacy program, PIAs (AR-2), contractor requirements, training, reporting, accounting of disclosures |
| DI | Data Quality and Integrity | Data Integrity Board |
| DM | Data Minimization and Retention | Collect and keep only what's needed |
| IP | Individual Participation and Redress | Consent, access, redress, complaints |
| SE | Security | Inventory of PII, privacy incident response |
| TR | Transparency | Privacy notices, SORNs |
| UL | Use Limitation | Internal use, information sharing with third parties |

The Privacy Act of 1974, OMB A-130 and the E-Government Act (PIAs) are the main authorities.

**Self-check before your break**

1. How many privacy families are in Appendix J?
2. Are privacy controls in the security baselines?
3. Which family covers Privacy Impact Assessments?
4. Which family covers privacy notices?
5. Which family covers collecting only what you need?

*Answers: Eight · No, they apply to all systems with PII · AR (Accountability, Audit and Risk Management) · TR (Transparency) · DM (Data Minimization and Retention)*

## Control IDs: questions with answers

Drill these as flashcards: see the ID, say the name.

| # | Question | Answer |
| --- | --- | --- |
| PM | PM-1 | Information Security Program Plan |
| PM | PM-2 | Senior Information Security Officer |
| PM | PM-3 | Information Security Resources |
| PM | PM-4 | Plan of Action and Milestones Process |
| PM | PM-5 | Information System Inventory |
| PM | PM-6 | Information Security Measures of Performance |
| PM | PM-7 | Enterprise Architecture |
| PM | PM-8 | Critical Infrastructure Plan |
| PM | PM-9 | Risk Management Strategy |
| PM | PM-10 | Security Authorization Process |
| PM | PM-11 | Mission/Business Process Definition |
| PM | PM-12 | Insider Threat Program |
| PM | PM-13 | Information Security Workforce |
| PM | PM-14 | Testing, Training, and Monitoring |
| PM | PM-15 | Contacts with Security Groups and Associations |
| PM | PM-16 | Threat Awareness Program |
| PL | PL-2 | System Security Plan |
| PL | PL-4 | Rules of Behavior |
| PL | PL-7 | Security Concept of Operations |
| PL | PL-8 | Information Security Architecture |
| PL | PL-9 | Central Management |
| RA | RA-2 | Security Categorization |
| RA | RA-3 | Risk Assessment |
| RA | RA-5 | Vulnerability Scanning |
| RA | RA-6 | Technical Surveillance Countermeasures Survey |
| CA | CA-2 | Security Assessments |
| CA | CA-3 | System Interconnections |
| CA | CA-5 | Plan of Action and Milestones |
| CA | CA-6 | Security Authorization |
| CA | CA-7 | Continuous Monitoring |
| CA | CA-8 | Penetration Testing |
| CA | CA-9 | Internal System Connections |
| SA | SA-2 | Allocation of Resources |
| SA | SA-3 | System Development Life Cycle |
| SA | SA-4 | Acquisition Process |
| SA | SA-5 | Information System Documentation |
| SA | SA-8 | Security Engineering Principles |
| SA | SA-9 | External Information System Services |
| SA | SA-10 | Developer Configuration Management |
| SA | SA-11 | Developer Security Testing and Evaluation |
| SA | SA-12 | Supply Chain Protection |
| SA | SA-15 | Development Process, Standards, and Tools |
| SA | SA-16 | Developer-Provided Training |
| SA | SA-17 | Developer Security Architecture and Design |

## Handbook questions with answers

All answers come from the official FITSI answer key.

| # | Question (short form) | Answer | Note |
| --- | --- | --- | --- |
| Check A | ISA needed if both systems share an AO? | No (statement is True) |  |
| Check A | SP with a seven-step process for security in capital planning | SP 800-65 | Withdrawn Aug 2018 |
| Check A | Policy to identify, prioritize and protect critical infrastructure | PPD-21 | Replaced HSPD-7 |
| Check A | Document whose corrective action and cost data feed Exhibit 300s | POA&M |  |
| Check F | SP for performance measurement | SP 800-55 |  |
| Check F | FEA model behind information-type mapping | Business Reference Model |  |
| Check F | Control partly done before others to finish RMF steps 1 and 2 | RA-3 Risk Assessment |  |
| Check F | Sources of vulnerability information | CWE, CVE, NVD, red team exercises |  |

## Practice exam questions

Rewritten from the handbook's pre- and post-assessment questions. Answers follow the official FITSI answer key.

Q: Continuous monitoring leads to ongoing updates of all of these EXCEPT:
- [ ] Security plan
- [x] Security assessment plan
- [ ] Security assessment report
- [ ] Plan of action and milestones
Why: ISCM updates the three package documents; the assessment plan isn't routinely updated by it.

Q: Vulnerability information can be found in all of these EXCEPT:
- [ ] CVE
- [ ] Red team exercises
- [ ] CWE
- [x] CCE
Why: CCE enumerates configuration issues and holds no vulnerability information.

Q: Which two programs assess the security features of COTS products?
- [x] Common Criteria and Cryptographic Module Validation
- [ ] Software Assurance Program and Common Criteria
- [ ] TCSEC and Cryptographic Module Validation
- [ ] Software Assurance Program and TCSEC
Why: SP 800-35: NIAP CCEVS and NIST CMVP. TCSEC is an old DoD standard.

Q: Which control restates the importance of security categorization?
- [ ] PM-10 Security Authorization Process
- [x] PM-11 Mission/Business Process Definition
- [ ] CA-6 Security Authorization
- [ ] PL-2 System Security Plan
Why: PM-11 says categorization determines potential impact for protection needs.

Q: Which publication has measures for mobile devices using FIPS 140-2 validated crypto?
- [ ] FIPS 140-2
- [x] SP 800-55
- [ ] SP 800-53A
- [ ] SP 800-115
Why: SP 800-55 r1, Measure 18.

Q: Which directive set national policy to identify, prioritize and protect critical infrastructure from terrorist attacks?
- [ ] PCD-1
- [ ] HSPD-12
- [ ] PPD-8
- [x] HSPD-7
Why: The handbook answer is HSPD-7, now superseded by PPD-21.

Q: All of these cite IT and security performance measurement as a requirement EXCEPT:
- [ ] Clinger-Cohen Act
- [ ] Government Paperwork Elimination Act
- [ ] FISMA
- [x] Computer Security Act
Why: SP 800-137 lists Clinger-Cohen, GPRA, GPEA and FISMA.

Q: Which two SPs are handbooks for writing security plans, policies and procedures?
- [x] SP 800-100 and SP 800-12
- [ ] SP 800-122 and SP 800-53A
- [ ] SP 800-100 and SP 800-53A
- [ ] SP 800-12 and SP 800-122
Why: 800-100 is the guide for managers; 800-12 is the NIST Handbook.

Q: Which acronym represents resourcing for information security?
- [ ] PPBS
- [ ] PMA
- [x] CPIC
- [ ] ITRE
Why: Capital Planning and Investment Control. PPBS is DoD's budgeting system.

Q: Which is NOT one of the three SPs giving RMF risk management and assessment guidance?
- [ ] SP 800-39
- [ ] SP 800-30 r1
- [x] SP 800-14
- [ ] SP 800-37
Why: SP 800-14 predates the RMF.

Q: Which SP guides interconnecting IT systems?
- [ ] 800-35
- [ ] 800-53
- [x] 800-47
- [ ] 800-44
Why: 800-35 is IT security services; 800-44 is public web servers.

Q: The information security program plan documents which two components?
- [x] Program management controls and organization-defined common controls
- [ ] SSP compilation and authorization letters
- [ ] Common control implementation plan and SSPs
- [ ] Authorization letters and program management controls
Why: PM-1 supplemental guidance.

Q: CP-2 lists contingency actions such as all of these EXCEPT:
- [x] Equivalent information flows
- [ ] Graceful degradation
- [ ] Information system shutdown
- [ ] Fallback to a manual mode
Why: The control says "alternate" information flows, not "equivalent."

Q: Major IT investments must be reported on the Exhibit 300 and on the agency's:
- [ ] Risk management strategy
- [ ] A-130
- [x] Exhibit 53
- [ ] Information security program plan
Why: From the SP 800-65 glossary.

Q: An organization's risk tolerance, methods, mitigation strategies and monitoring approach are stated in its:
- [x] Risk management strategy
- [ ] Information security program plan
- [ ] Mission/business processes
- [ ] Capital planning process
Why: PM-9.

Q: SP 800-55 measures indicate:
- [ ] The cost effectiveness of common controls
- [x] The effectiveness of security controls applied to systems
- [ ] The effort to implement cost-effective controls
- [ ] A prediction of FISMA results
Why: SP 800-55 r1 Executive Summary.

Q: All of these contribute to poor control implementation EXCEPT:
- [x] Contingency management practices tied to high availability
- [ ] Poor system and security architectures
- [ ] Insufficient resources
- [ ] Lack of training
Why: The real factor is systems not configured with required security settings and patches; high availability isn't the point.

Q: Which two factors affect trustworthiness of a system?
- [ ] Certificate confidence and confidential integrity
- [x] Security functionality and security assurance
- [ ] Security assurance and capital planning
- [ ] Certificate confidence and security functionality
Why: SP 800-53 r4 Paragraph 2.6.
