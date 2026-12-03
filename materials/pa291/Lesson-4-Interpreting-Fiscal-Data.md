# PA291 Lesson 4 Study Guide: Interpreting Fiscal Data

Dec 3, 2026 · @Leo

## How to use this guide

Lesson 4 teaches you to read a "strip code" (also called fiscal data, accounting classification or fund cite). Every piece answers who, what, when, where, why and how much. Practice by reading the sample strip out loud, piece by piece. All examples use the course's made-up post: **Embassy Rosslyn, post code 789, WHA region, currency Z, $1 = 2Z**.

| Pomodoro | Topic |
| --- | --- |
| 1 | Amounts and the 14-character appropriation |
| 2 | Treasury symbols, point limitations and bureaus |
| 3 | Allotment and obligation numbers |
| 4 | Function, object and project codes; expenditure authorities |

## Pomodoro 1: Amounts and the appropriation

**The sample strip (FY 2023):**

`$20.00 - Z40.00 - 19___301130002 - WHA - 4789 - 478923310001 - 2112 - 3133`

| Piece | Value | Answers |
| --- | --- | --- |
| Amount (USD) | $20.00 | How much |
| Amount (local currency) | Z40.00 | How much, in local money |
| Appropriation | 19___301130002 | Who and when (State, FY 2023, DP) |
| Regional/functional bureau | WHA | Where the money comes from |
| Allotment | 4789 | Which post-held allotment |
| Obligation number | 478923310001 | Which reservation of funds |
| Function code | 2112 | Why (who it's for) |
| Object code | 3133 | What was bought |

**Amounts.** USD has the $ sign, commas, a decimal and two cents digits. For local currency payments, show both. The **obligation** uses the exchange rate on the day it was obligated. The **payment voucher** uses the rate on the day of payment, so BP can track exchange gains and losses.

**The appropriation (14 characters):**

| Part | Length | Sample | Meaning |
| --- | --- | --- | --- |
| Agency to | 2 | 19 | Receiving agency (19 = State) |
| Agency from | 2 | __ | Only when funds transfer in, such as 1972 (from USAID, 72). Blank shows as two underscores |
| Fiscal year(s) | 2 | _3 | FY 2023 |
| Treasury fund symbol | 4 | 0113 | DP |
| Point limitation | 4 | 0002 | Program |

**Fiscal year codes:**

| Code | Meaning |
| --- | --- |
| `_3` | One year (FY 2023); the leading underscore fills the two-digit field |
| `34` | Two years (FY 2023 to 2024) |
| `35` | Three years (first and last year digits, 2023 to 2025) |
| `_X` | No-year |
| `F` | Deposit fund clearing account |
| blank | Receipt account collections |

Appropriations must stay separate. For example, you can't charge Defense Attaché costs to DP or ICASS, or representation to DP.

**Self-check before your break**

1. What does "19" mean in an appropriation?
2. Which exchange rate goes on the payment voucher?
3. How is a two-year FY 2023 to 2024 appropriation coded?
4. What does "1972" at the start of an appropriation mean?
5. What does the function code answer: what, why or when?

*Answers: Department of State · The rate on the day of payment · 34 · Funds transferred from USAID (72) to State (19) · Why*

## Pomodoro 2: Treasury symbols, limitations and bureaus

**Treasury symbols** come from Treasury (lists in 4 FAH-1 H-224 and the Treasury Fast Book). There are two big groups.

1. **General fund receipt accounts**, funded by collections. These include recoveries and refunds (0830 consular fees, 3220 miscellaneous recoveries), clearing accounts (F3875 budget clearing suspense, X6809 suspense abroad) and special accounts (5000 and 8000 series).
2. **Appropriations and other funds**:
   - **General** accounts, like 0113 DP and 0545 Representation.
   - **Revolving**, such as the **Working Capital Fund**. **ICASS (X4519 0001)** is the big one; non-ICASS WCF activity is X4519 0000.
   - **Deposit**, such as X6036 severance reserves for U.S. employees.
   - **Trust**, such as **X8340, the LE Staff Separation Liability Trust Fund**.

**Fund symbols and point limitations to memorize:**

| Code | Means |
| --- | --- |
| 0113 0002 | Program (DP) |
| 0113 0007 | Public Diplomacy |
| 0113 000H | Diplomatic Security |
| 0545 0000 | Representation |
| 4519 0001 | ICASS |
| 0535 0003 | OBO operations and maintenance (leasehold) |
| 0535 000C | OBO capital cost sharing |
| 0535 0002 | OBO maintenance and construction |

**Bureau field** (State only, up to 3 characters):

- **Regional:** AF, EAP, EUR, NEA, SCA, WHA.
- **Functional, common at post:** CA, DS, FSI, GTM (HR), INL, MED, OBO, ECA.

**Self-check before your break**

1. What kind of account is ICASS?
2. What fund pays LE Staff separation liability?
3. What point limitation marks Public Diplomacy?
4. What point limitation marks Diplomatic Security?
5. Name the six regional bureaus.

*Answers: A revolving Working Capital Fund (X4519) · The LE Staff Separation Liability Trust Fund (X8340) · 0007 · 000H · AF, EAP, EUR, NEA, SCA, WHA*

## Pomodoro 3: Allotment and obligation numbers

**Allotment.** Four digits: the first is the allotment type, the last three are the **post code**. Post codes start with a regional digit:

| Region | WHA | EUR | EAP | NEA | AF | SCA |
| --- | --- | --- | --- | --- | --- | --- |
| First digit | 1 | 2 | 3 | 4 | 5 | 6 |

(So San Salvador in WHA is post 120.)

**Rosslyn (789) allotments:**

| Allotment | Used for |
| --- | --- |
| **1789** | Diplomatic Security, ICASS LGP (DS) |
| **2789** | OBO leasehold, ICASS leases (OBO) |
| **4789** | Program, Representation, Public Diplomacy |
| **5789** | ICASS Traditional |
| **6789** | OBO capital projects |

An **operating allowance** adds two digits to track a constituent post, such as 478902 for a consulate.

**Obligation number formats:**

| Type | Format | Rosslyn sample |
| --- | --- | --- |
| Ariba order (PIID) | 13 characters: activity code (6), FY (2), instrument type (1), sequence (4) | 19RL1023**P**0001 |
| Lease | PPP YY MM ##### (12) | 789230212345 |
| Grant (FAIN) | 13 characters | SZZ90023GR0001 |
| Petty cash | PPP ## Y PCAS (10) | 789033PCAS |
| All others (MO, TO) | **Allotment (4), FY (2), first 2 digits of object code (2), sequence (4)** | 578923310020 |

**Ariba instrument letters (9th character):** P purchase order, K purchase card, C contract, A BPA setup, S BPA call, D IDIQ, F delivery or task order. PIIDs are required by the **DATA Act of 2014**.

**Self-check before your break**

1. What do the last three digits of an allotment mean?
2. Which allotment is ICASS Traditional at Rosslyn?
3. What does the 9th character of a PIID tell you?
4. What does "P" mean in a PIID?
5. In obligation 578923310020, what are "23" and "31"?

*Answers: The post code · 5789 · The type of instrument · Purchase order · The fiscal year (2023) and the first two digits of the object code*

## Pomodoro 4: Function, object, project and expenditure authorities

**Function code: why, or who it's for.** Function codes are listed in **4 FAH-1 H-520**. ICASS uses four-digit **cost centers** instead, listed in 6 FAH-5 H-340. Ones worth recognizing:

| Code | Meaning |
| --- | --- |
| 2000 | Diplomatic relations (ambassador, DCM) |
| 2100 | Political affairs |
| 2200 | Economic affairs |
| 5633 | Medical and dental evacuations |
| 5732 | Marine Security Guard support |
| 5821 | Residential guard services |
| 7410 to 7440 | Leases (capital and operating, residential and non-residential) |
| 7901 | Routine building maintenance and repair |
| 8480 | Official Residence Expenses |
| 6223 (ICASS) | Vouchering services |

**Object code (sub-object or BOC): what was bought.** These are listed in **4 FAH-1 H-610**. Examples: 1113 LE Staff base pay, 2361 electricity, 2521 vehicle repair, 2611 fuel, 3123 household furnishings. Classify by the **initial purpose**, not the end product. Budgets are built by object code, so accuracy matters.

**Project code.** This is **required for all OBO** appropriations and tracks conference codes from **CTAS**. Posts may use it for their own tracking, up to **8 characters**, such as `SECSTATE` for a Secretary's visit.

**Expenditure authorities.** RFMS checks each element, and for serviced agencies it also checks that the **combination** is valid.

- The minimum combination is agency/bureau, fiscal year, appropriation and allotment.
- State adds the bureau, and the function code for OBO, DS and ICASS/DS. OBO strips need both function and project codes.
- **Example of a bad combination:** 19-00, X45190001 (ICASS), WHA and 4789 are each valid, but together they fail. ICASS only pairs with 1XXX, 2XXX or 5XXX.

**Why accuracy matters.** Bad fiscal data can get a voucher rejected. It can also be recorded wrong, which then needs a corrective **journal voucher**. Non-serviced data can pass State's light edits but bounce in the other agency's system later.

**Self-check before your break**

1. Where are State function codes listed?
2. What does ICASS use instead of function codes?
3. Which appropriations always need a project code?
4. Why does ICASS with allotment 4789 fail?
5. What fixes a payment recorded against the wrong fiscal data?

*Answers: 4 FAH-1 H-520 · Cost centers · OBO · ICASS pairs only with 1XXX, 2XXX or 5XXX allotments · A corrective journal voucher*

## Practice exam questions

Q: Which part of the fiscal data answers "why are we spending this?"
- [ ] Object code
- [x] Function code
- [ ] Allotment
- [ ] Point limitation
Why: The object code answers "what"; the function code answers "who is it for" or "why."

Q: In the appropriation 19___301130002, what does "0113" identify?
- [ ] The post code
- [ ] The fiscal year
- [x] The Treasury symbol for Diplomatic Programs
- [ ] The point limitation
Why: 0002 is the point limitation for Program.

Q: The fiscal year code for a no-year appropriation is:
- [ ] 0
- [x] X
- [ ] F
- [ ] N
Why: F is for deposit fund clearing accounts.

Q: Appropriation 1972_910050000 indicates:
- [ ] State funds transferred to USAID
- [x] USAID funds transferred to State
- [ ] A USAID-only appropriation
- [ ] A cancelled appropriation
Why: The first two digits are the receiving agency, the next two the transferring agency.

Q: When paying in local currency, the payment voucher shows the exchange rate from:
- [ ] The day of obligation
- [x] The day of payment
- [ ] The start of the fiscal year
- [ ] The vendor's invoice date
Why: The obligation uses the obligation-day rate; the voucher uses the payment-day rate.

Q: Which point limitation identifies Public Diplomacy funds?
- [ ] 0002
- [x] 0007
- [ ] 000H
- [ ] 0000
Why: 0002 is Program, 000H is DS, 0000 is Representation.

Q: ICASS funds sit in which type of account?
- [ ] General
- [x] Revolving (Working Capital Fund)
- [ ] Trust
- [ ] Deposit
Why: X4519 0001 is the ICASS WCF.

Q: In Department allotments, the last three digits are:
- [ ] The fiscal year and month
- [x] The post code
- [ ] The object class
- [ ] The bureau code
Why: For example, 4789 is Program at post 789.

Q: A post code beginning with "5" is in which region?
- [ ] WHA
- [ ] EUR
- [ ] NEA
- [x] AF
Why: WHA 1, EUR 2, EAP 3, NEA 4, AF 5, SCA 6.

Q: At Rosslyn, which allotment is ICASS Traditional?
- [ ] 1789
- [ ] 2789
- [ ] 4789
- [x] 5789
Why: 1789 is DS and LGP, 2789 is OBO and ICASS leases, 4789 is Program.

Q: In an Ariba PIID, the 9th character identifies:
- [ ] The fiscal year
- [ ] The post
- [x] The type of instrument
- [ ] The vendor
Why: For example, P for purchase order or K for purchase card.

Q: In the obligation number 578923310020, the digits "31" are:
- [ ] The fiscal year
- [ ] The post code
- [x] The first two digits of the object code
- [ ] The sequence number
Why: Format is allotment, FY, first two object code digits, then sequence.

Q: Which law requires PIID numbers?
- [ ] Prompt Payment Act
- [x] DATA Act of 2014
- [ ] FASA 1993
- [ ] Anti-Deficiency Act
Why: PIIDs support federal spending transparency.

Q: State function codes are listed in:
- [ ] 4 FAH-1 H-610
- [x] 4 FAH-1 H-520
- [ ] 6 FAH-5 H-340
- [ ] 14 FAM 215
Why: H-610 is object codes; 6 FAH-5 H-340 is ICASS cost centers.

Q: Object codes classify obligations by:
- [ ] The end product delivered
- [x] The initial purpose for which they were incurred
- [ ] The vendor's industry
- [ ] The section requesting
Why: 4 FAH-1 H-610.

Q: Project codes are required for:
- [ ] All DP obligations
- [x] All OBO appropriations
- [ ] Representation only
- [ ] ICASS only
Why: They also track CTAS conference codes.

Q: Each element of a strip is valid on its own, but RFMS rejects it. The most likely reason is:
- [ ] A missing project code on DP
- [x] The combination isn't a valid expenditure authority
- [ ] The amount has no cents
- [ ] The obligation number is too long
Why: For example, ICASS with allotment 4789 is invalid; ICASS pairs only with 1XXX, 2XXX or 5XXX.

Q: A payment was recorded against the wrong fiscal data. What corrects it?
- [ ] A new obligation
- [ ] A ratification
- [x] A corrective journal voucher
- [ ] A de-obligation only
Why: Inaccurate fiscal data leads to rejections or corrective JVs.
