# Module 7 Study Guide: Continuous Monitoring

Dec 3, 2026 · @Leo

## How to use this guide

Module 7 is RMF Step 6 in depth: how an agency keeps watching its systems after the ATO, and the tools and standards that automate it. Read one section per pomodoro, then close it and answer the self-check out loud.

| Pomodoro | Topic | Handbook section |
| --- | --- | --- |
| 1 | RMF Monitor step and FISMA reporting | A |
| 2 | SP 800-137 and the ISCM process | B |
| 3 | Automation: SCAP, NVD and friends | C |
| 4 | CAESARS, CDM, EINSTEIN and challenges | C and D |

## Pomodoro 1: The Monitor step and FISMA reporting

**The scenario.** Your system got its ATO last year. The CIO asks, "How do we know it's still safe?" The answer is continuous monitoring, and it feeds the reports DHS collects.

**ISCM in one line.** Information Security Continuous Monitoring means "maintaining ongoing awareness of information security, vulnerabilities, and threats to support organizational risk management decisions." It was introduced with the RMF; it was **not** part of the old C&A process, which was "accredit and forget for three years."

**The Monitor step tasks (SP 800-37 r2).**

| Task | What happens |
| --- | --- |
| M-1 | Security impact analysis of proposed or actual changes to the system and its environment |
| M-2 | Ongoing assessment of a subset of controls, per the monitoring strategy |
| M-3 | Ongoing risk response based on monitoring, risk assessments and open POA&M items |
| M-4 | Update the SSP, SAR and POA&M |
| M-5 | Report security and privacy posture to the AO (event-driven, time-driven or both) |
| M-6 | AO reviews posture on an ongoing basis (ongoing authorization) |
| M-7 | System disposal: media sanitization, inventory updates, records retention |

Watch for unauthorized changes too, not just approved ones. Assessor independence during monitoring isn't mandated, but it lets results be reused at reauthorization.

**CyberScope.** The tool that automates agency FISMA reporting straight to DHS (named in OMB M-10-15). Monthly data feeds started January 1, 2011. CyberStat is something else: OMB's review sessions.

**DHS CIO metrics.** DHS publishes them each year (OMB M-10-28 handed DHS this role). They're organized around the Cybersecurity Framework's five functions: Identify, Protect, Detect, Respond, Recover. The four ISCM metric areas are **hardware asset management, software asset management, authorization management and mobile device management**.

**IG metrics and maturity models.** CIGIE created the first maturity model (ISCM) in 2015, added Incident Response in 2016, moved everything to maturity models in FY2017, and added Data Protection and Privacy in FY2018. There are eight domains across the five functions; ISCM sits under **Detect**.

| Level | Name | Meaning |
| --- | --- | --- |
| 1 | Ad Hoc | Not formalized, reactive |
| 2 | Defined | Documented but not consistently implemented |
| 3 | Consistently Implemented | Implemented, but no effectiveness measures |
| 4 | Managed and Measurable | Measured and used to improve. **This is "effective."** |
| 5 | Optimized | Fully institutionalized and self-improving |

Domain ratings use a simple majority (the most frequent level); the IG can adjust the overall rating.

**Self-check before your break**

1. Which tool automates FISMA reporting to DHS?
2. Who publishes the annual CIO FISMA metrics?
3. Name the four ISCM metric areas in the CIO metrics.
4. Which maturity level counts as effective?
5. Was continuous monitoring part of the old C&A process?

*Answers: CyberScope · DHS · HW asset mgmt, SW asset mgmt, authorization mgmt, mobile device mgmt · Level 4, Managed and Measurable · No, it came with the RMF*

## Pomodoro 2: SP 800-137 and the ISCM process

**The scenario.** Leadership wants an ISCM program, not a pile of scan reports. You need SP 800-137's tiers and six steps.

**SP 800-137** is the guide for building an ISCM program. A strategy covers technology, processes, procedures, operating environments and people. What you do with the data matters as much as collecting it.

**ISCM at each tier.**

| Tier | ISCM criteria come from | Useful tools |
| --- | --- | --- |
| 1 Organization | Risk management strategy and its oversight | Metrics and dashboards |
| 2 Mission/business process | How processes are prioritized; PM family controls are the Tier 2 example | Metrics and dashboards |
| 3 Information system | System-level controls; reporting on alerts, incidents and threat activity | Logs, scans, POA&Ms |

**The six-step ISCM process.**

1. **Define** an ISCM strategy based on risk tolerance (this is always step 1)
2. **Establish** the program: metrics, monitoring and assessment frequencies, technical architecture
3. **Implement** it and collect data, automating where possible
4. **Analyze** the data and **report** findings
5. **Respond** with mitigation, or accept, transfer/share, or avoid/reject
6. **Review and update** the program

Inputs to every step: risk tolerance, enterprise architecture, security architecture, security configurations, planned EA changes and threat information.

Management and operational controls must still be assessed, even when they can't be automated.

**Self-check before your break**

1. What publication guides building an ISCM program?
2. What's the first step in the ISCM process?
3. Which control family is the Tier 2 example?
4. Which two tools help most at Tiers 1 and 2?
5. Name the last step of the ISCM process.

*Answers: SP 800-137 · Define the ISCM strategy · Program Management (PM) · Metrics and dashboards · Review and update*

## Pomodoro 3: Automation, SCAP and the NVD

**The scenario.** An auditor asks how the agency proves 10,000 desktops are configured correctly. Answer: SCAP-validated tools, NCP checklists and the NVD.

**Eleven security automation domains** (SP 800-137 Appendix D): vulnerability, patch, event, incident, malware, asset, configuration, network, license and information management, plus software assurance. An **automation domain** is a security area that groups tools, technologies and data to show security status.

| Domain | Guidance |
| --- | --- |
| Vulnerability management | SP 800-40 |
| Patch management | SP 800-40 r3 |
| Event management (logs) | SP 800-92 |
| Incident management (IDPS) | SP 800-94 |
| Malware detection | SP 800-83 |
| Configuration management | SP 800-126 (SCAP), SIEM, dashboards |

**Software assurance (SwAAP)** uses CWE (dictionary of weaknesses that lead to exploitable vulnerabilities), CWSS (scores weaknesses), CAPEC (catalog of attack patterns) and MAEC (language for describing malware).

**SCAP** standardizes how tools communicate software flaws and security configurations. Spec: SP 800-126 (r3 is SCAP 1.3); adoption guide: SP 800-117.

| SCAP piece | What it is |
| --- | --- |
| XCCDF | Language for writing checklists/benchmarks and reporting results |
| OVAL | Community effort to assess and report on machine state |
| OCIL | Questions for people, for checks that can't be automated ("Do you have a safe?") |
| CPE | Names for platforms: OS, hardware, applications |
| CCE | Names for security configuration issues |
| CVE | Names for known software flaws |
| CVSS | Severity scoring for flaws |
| CCSS | Severity scoring for configuration issues |
| ARF, Asset ID, SWID | Reporting and asset identification formats |
| TMSAD | Trust model using digital signatures |

**NVD** (nvd.nist.gov) is the U.S. government repository of SCAP-based vulnerability data. It's the authoritative source for CVE, CVSS, CCE and the CPE dictionary, and it hosts the **National Checklist Program** (SP 800-70). ICAT was its old name.

**Scanners.** Authenticated scans log in and give fewer false positives; unauthenticated scans work over the network. The **SCAP Product Validation Program** tests whether products use SCAP correctly. Baselines like USGCB/FDCC (desktops) and DISA STIGs (servers) can be checked automatically.

**SIEM** tools aggregate and correlate logs with scan data; **dashboards** present status by role.

**Self-check before your break**

1. Which SCAP piece handles checks that need a human answer?
2. Which spec is the dictionary of software weaknesses?
3. What's the U.S. repository of SCAP vulnerability data?
4. Which program tests products for correct SCAP use?
5. Which SP covers intrusion detection and prevention systems?

*Answers: OCIL · CWE · NVD · SCAP Product Validation Program · SP 800-94*

## Pomodoro 4: CAESARS, CDM, EINSTEIN and challenges

**The scenario.** The CISO asks what reference model and federal programs support ISCM across the government.

**CAESARS** (Continuous Asset Evaluation, Situational Awareness and Risk Scoring). The Framework Extension is described in **NISTIR 7756**. It aggregates data from many tools, analyzes and scores it, supports queries and gives situational awareness. Four subsystems: **Sensor, Database, Presentation/Reporting, Analysis/Risk Scoring**, linked by an enterprise service bus. Related: NISTIR 7799 (workflows and specs) and NISTIR 7800 (applying the model to asset, configuration and vulnerability management).

CAESARS limitations include missing interface specs, reliance on an ESB, incomplete payload specs, no multi-instance capability and too little detail on asset inventory. "Covers only Windows hosts" is a weakness of **iPost**, not CAESARS.

**CDM (Continuous Diagnostics and Mitigation)** is the DHS program that gives agencies sensors and dashboards, with summaries feeding a federal dashboard.

| Phase | Question |
| --- | --- |
| 1 | What is on the network? |
| 2 | Who is on the network? |
| 3 | What is happening on the network? |
| 4 | How is data protected? |

**EINSTEIN** is DHS perimeter defense for civilian agencies through Trusted Internet Connections. E1 (2003) recorded netflow; E2 (2008) added signature-based intrusion detection; E3A (2012) uses major ISPs for intrusion prevention. It isn't used by DoD or the Intelligence Community, and it must be paired with inside-the-network tools like CDM.

**Dashboards** help automate and monitor controls such as AC-5, CA-6, CA-7, PM-6, PM-9 and RA-3. Expect real configuration effort; there's no out-of-the-box silver bullet.

**Self-check before your break**

1. Which document describes the CAESARS Framework Extension?
2. Name the four CAESARS subsystems.
3. What question does CDM Phase 2 answer?
4. Which EINSTEIN version added intrusion detection?
5. "Addresses Windows hosts only" is a weakness of what?

*Answers: NISTIR 7756 · Sensor, Database, Presentation/Reporting, Analysis/Risk Scoring · Who is on the network? · EINSTEIN 2 · iPost*

## Handbook questions with answers

All answers come from the official FITSI answer key.

| # | Question (short form) | Answer | Note |
| --- | --- | --- | --- |
| Check A | Components of the risk management model | Frame, Assess, Respond, Monitor | FARM |
| Check A | Tool that reports FISMA data to DHS | CyberScope |  |
| Check A | Four ISCM CIO metric areas | HW asset, SW asset, authorization and mobile device management |  |
| Check A | Five IG maturity levels | Ad Hoc, Defined, Consistently Implemented, Managed and Measurable, Optimized |  |
| Check C | Guide for developing an ISCM program | SP 800-137 |  |
| Check C | First step of the ISCM process | Define an ISCM strategy |  |
| Check C | Dictionary of weaknesses that lead to vulnerabilities | CWE |  |
| Check C.2 | Specs that standardize flaw and configuration communication | SCAP |  |
| Check C.2 | U.S. repository of SCAP vulnerability data | NVD |  |
| Check C.2 | Reference model for aggregating and scoring CM data | CAESARS |  |
| Pre 2 | Family considered Tier 2 | Program Management (PM) | Common controls are a type, not a family |
| Pre 4 | Assesses and reports machine state | OVAL |  |
| Pre 9 | SP for IDPS | SP 800-94 | 800-40 patching, 800-83 malware |
| Post 6 | Grouping of tools, technologies and data showing status | Automation domain |  |
| Post 8 | Program testing SCAP use in products | SCAP Product Validation Program |  |

## Practice exam questions

Rewritten from the handbook's pre- and post-assessment questions. Answers follow the official FITSI answer key.

Q: Which tool automates agency FISMA reporting directly to DHS?
- [ ] FISMA
- [ ] DHS Reporting Metrics
- [x] CyberScope
- [ ] CyberStat
Why: Named in OMB M-10-15. CyberStat is OMB's review process.

Q: Which control family is considered Tier 2?
- [ ] Access Control
- [ ] Planning
- [ ] Common Controls
- [x] Program Management
Why: SP 800-137 2.1.2. Common controls are a type of control, not a family.

Q: Which document guides development of an ISCM program?
- [x] SP 800-137
- [ ] NISTIR 7756
- [ ] SP 800-37
- [ ] FIPS 201
Why: NISTIR 7756 is CAESARS; FIPS 201 is PIV.

Q: Which community effort standardizes how to assess and report on a computer's machine state?
- [ ] OCIL
- [ ] SCAP
- [ ] CCE
- [x] OVAL
Why: OCIL asks people questions; CCE names configuration issues.

Q: What is the U.S. government repository of SCAP-based vulnerability data?
- [ ] ICAT
- [x] NVD
- [ ] OVAL
- [ ] SCAP
Why: ICAT was the NVD's former name.

Q: Who publishes the annual CIO metrics for continuous monitoring?
- [ ] NIST
- [x] DHS
- [ ] OMB
- [ ] Commerce
Why: DHS took this over after OMB M-10-28.

Q: True or false: ISCM carried over from the old C&A process.
- [ ] True
- [x] False
Why: ISCM came with the RMF; C&A tied reaccreditation to fixed three-year cycles.

Q: Which two tools are most useful at Tiers 1 and 2 for managing ISCM?
- [ ] Incident logs and POA&Ms
- [x] Metrics and dashboards
- [ ] Incident logs and dashboards
- [ ] Metrics and POA&Ms
Why: SP 800-137 2.1.2. Logs and POA&Ms are more useful at lower tiers.

Q: Which SP covers intrusion detection and prevention systems?
- [ ] 800-137
- [ ] 800-40
- [x] 800-94
- [ ] 800-83
Why: 800-40 is patching; 800-83 is malware.

Q: What are the components of the NIST risk management model?
- [ ] Assess, mitigate, evaluate, terminate
- [x] Frame, assess, respond, monitor
- [ ] Initiate, select, assess, authorize
- [ ] Categorize, select, implement, assess
Why: SP 800-39 Paragraph 2.1 (FARM).

Q: Which language presents questions to a user and interprets the answers?
- [x] OCIL
- [ ] OVAL
- [ ] SCAP
- [ ] SwAAP
Why: Open Checklist Interactive Language, for manual checks.

Q: Which four ISCM metric areas does DHS expect in the CIO metrics?
- [x] Hardware assets, software assets, authorization management, mobile devices
- [ ] Confidentiality, availability, integrity, incidents
- [ ] Authentication, accounting, authorization, assessment
- [ ] Software assurance, boundary protection, PIV, privacy
Why: From the CIO FISMA metrics' continuous monitoring appendix.

Q: What is the first step in the ISCM process?
- [ ] Categorization
- [x] Define strategy
- [ ] Assess impact
- [ ] Initiation
Why: SP 800-137 Executive Summary.

Q: Which specification is a dictionary of weaknesses that can lead to exploitable vulnerabilities?
- [ ] SCAP
- [ ] CVE
- [x] CWE
- [ ] OCIL
Why: CWE weaknesses lead to CVEs.

Q: A security area grouping tools, technologies and data to show security status is a:
- [ ] Security domain
- [ ] Directory realm
- [x] Automation domain
- [ ] Reference monitor
Why: SP 800-137 D.1. Reference monitor is AC-25.

Q: Which set of specifications standardizes communication of software flaws and security configurations?
- [ ] XCCDF
- [ ] OVAL
- [x] SCAP
- [ ] IATO
Why: SP 800-137 D.3.

Q: Which program tests whether products correctly use SCAP?
- [x] SCAP Product Validation Program
- [ ] Program Verification Product
- [ ] Common Criteria
- [ ] NVLAP
Why: Common Criteria certifies security products generally; NVLAP accredits labs.

Q: Which document describes the CAESARS Framework Extension?
- [x] NISTIR 7756
- [ ] NISTIR 7799
- [ ] NISTIR 7800
- [ ] NISTIR 7298
Why: 7799 is workflows/specs, 7800 applies the model, 7298 is the glossary.

Q: Which is NOT a limitation of CAESARS?
- [ ] Lack of interface specifications
- [x] Covers Windows hosts but not other IT assets
- [ ] Incomplete communication payload specifications
- [ ] Too little detail on the required asset inventory
Why: The Windows-only weakness belongs to iPost.
