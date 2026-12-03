# PA291 Lesson 7 Study Guide: Processing a Voucher

Dec 3, 2026 · @Leo

## How to use this guide

Lesson 7 is the biggest lesson and the heart of the job. Every voucher is checked against the same **four-part framework**. Then each voucher type adds its own quirks. The lesson ends with red flags, how to push back on a voucher, and the Prompt Payment Act. Five pomodoros.

| Pomodoro | Topic |
| --- | --- |
| 1 | The framework, 4 FAM 424 and RFMS |
| 2 | The three-way match and purchase order vouchers |
| 3 | Leases, utilities, petty cash and cash vouchers |
| 4 | Travel, allowances, representation and ORE |
| 5 | Red flags, the Prompt Payment Act and journal vouchers |

## Pomodoro 1: The framework, 4 FAM 424 and RFMS

**The scenario.** A voucher packet lands on your desk. Before you sign, you check four things every time.

**The four-part voucher framework:**

1. **Obligating document**, signed by the contracting or grants officer and the funds control officer.
2. **A valid claim**, such as the vendor invoice.
3. **Proof of performance or delivery**, usually the receiving report.
4. **Approval to pay** by an authorized person.

The **voucher packet** contains the Undisbursed Voucher Detail Report (UVDR), the obligating document, the invoice, the receiving report, the approval to pay, and anything else needed.

**4 FAM 424.1: prepayment examination checks that:**

- the invoice is backed by a **valid obligation**;
- the voucher and backup are **proper and correct**;
- **all adjustments** (discounts and deductions) were made;
- the payment **hasn't already been made**.

Small variances within CGFS tolerances, from exchange rates or rounding, get processed as submitted, without sending the voucher back.

**Systems**

| System | Job |
| --- | --- |
| **eInvoicing** (in ILMS) | Routes and approves vouchers electronically. It's faster but **doesn't reduce the review required** |
| **RFMS/M** (Momentum) | Where voucher examiners enter vouchers and vendor codes |
| **RFMS/D** (Disbursing) | Processes payments, fed by the 1166 file |
| **RFMS/C** (Cashiering) | Cashier window: collections, accommodation exchange, cash payments |
| **GBI** | Reporting, outside RFMS |

Posts **can't disburse EFTs themselves**. The USDO at **Charleston (190)** or **Bangkok (390)** pays, and **EFT is preferred** over Treasury checks.

**UVDR fields worth knowing**

- **Document types:** DI (vendor invoice), PC (petty cash), TV (travel), CC (cashier collection). The document number shows **PSZ** if routed to PSU and **ILM** if routed through eInvoicing.
- **Approval status** should read "Not Approved" when it reaches you.
- **Accounting period** is the fiscal month, not the calendar month.
- **Payment types:** C (check), E (EFT), F (paper funds transfer by telex).
- **Mail codes:** M (mail direct, U.S. vendors) and P (pouch to post).
- **Obligation types:** MO (miscellaneous), OR (recurring payroll), BO (bulk), LO (liability), TO (travel).
- **Final flag** marks the last payment on an obligation line and **de-obligates the remainder**.
- **SDAL flag** automatically liquidates travel advances, first in, first out.

**Final processing**

1. The examiner pre-audits and initials or approves in eInvoicing, enters the voucher in RFMS, and sends the packet.
2. The CO certifies in RFMS and ILMS and runs the **Undisbursed Payments Query**.
3. The CO checks that the vendor, funding strip, amount, currency, rate and line type match the packet. **If anything is wrong, cancel it electronically** with a reason, and return the paper.
4. The CO approves, and GFS pays.

You can't escape liability by saying you relied on subordinates. You're expected to know the rules and the internal controls.

**Self-check before your break**

1. Name the four parts of the voucher framework.
2. Which FAM section covers prepayment examination?
3. Which two GFS centers disburse, and what are their codes?
4. What does the final flag do?
5. What should the approval status read when the UVDR reaches you?

*Answers: Obligating document, claim, proof of delivery, approval to pay · 4 FAM 424 · Charleston 190 and Bangkok 390 · De-obligates the rest of the obligation line · Not Approved*

## Pomodoro 2: The three-way match and purchase order vouchers

**The scenario.** The PO says 20 boxes of pens at $2 each, the receiving report says 20 boxes, and the invoice says 20 at $2. Everything matches, so no separate approval signature is needed.

**Three-way match (13 STATE 57938).** For PO and BPA-call payments, if the **obligating document, receiving report and invoice** agree on quantity and price, approval to pay is **implicit**.

- If they don't match, **any change in price, quantity or terms needs a formal PO modification**. A COR signature isn't enough.
- **There's no 10% tolerance** for overruns. The 10% spending tolerance in RFMS is **only for exchange rate gains and losses**.
- Invoice over the PO amount: modify the PO to add funds. Invoice under: do a bilateral modification to reduce it.
- **Exceptions:** partial deliveries such as construction progress payments, and goods held at a **consolidated shipping point** (such as Despatch) that can't be opened. In these cases the COR or approving official signs.
- **The three-way match doesn't apply to** leases, utilities, severable services (guards, janitorial) or **employee claims**. These always need an **explicit approval signature**.

**The CO's checklist**

| Check | Look for |
| --- | --- |
| Obligating document | Signed by a warranted contracting officer and the funds control officer; English description; reference number and date; costs obligated in the year ordered |
| Claim | Stamped "**Received in FMO**"; marked **original**; no "paid" marks or perforations; itemized with an English translation; math correct; amount circled by the examiner |
| Proof of delivery | Receiving officer signed; **ordering and receiving officers are different** (or a compensating control is noted) |
| Approval to pay | Three-way match, or a PO modification |
| UVDR | Vendor name and address; currency and rate; discounts and penalties; fiscal data matches the obligation; vendor code; examiner's initials |

**A proper receiving document (4 FAM 423.4-3)** shows:

- the obligating document number;
- the vendor;
- the items with descriptions, quantities and prices;
- the delivery and acceptance dates;
- an authorized signature.

The receiving report is often a **DS-127**.

**Ariba POs.** The **OF-347/348 is only a PO**, not a voucher. So the packet uses either a **DS-2076 used only as a voucher** or the **UVDR as the voucher**. If the UVDR is the voucher, the approval signature has to be on the receiving report or the invoice.

**Pay only on original invoices.** A lost original can be replaced by a copy marked "**Duplicate Original**" with administrative approval. Stamp **PAID** on everything. Duplicates come from late payments with follow-up invoices, invoices sent to more than one office, and adjusted invoices sent again after payment.

**SmartPay 3 purchase cards.** Treasury **waived the receiving report** requirement.

**Advance payments (4 FAM 442; 31 U.S.C. 529)** are allowed only when a contract or PO authorizes them. Allowed examples:

- subscriptions;
- rent paid in advance for less than 10 years;
- tuition and training;
- evacuation pay advances;
- vehicle insurance;
- LE Staff health and life insurance.

**Nine common PO and voucher mistakes:**

1. No funds control initials.
2. No receiving signature.
3. Wrong amount.
4. Discount not taken.
5. Wrong exchange rate.
6. Wrong fiscal data.
7. No English translation.
8. Missing approvals.
9. No original invoice.

**Self-check before your break**

1. What three documents make up the three-way match?
2. Is there a 10% tolerance for invoice overruns?
3. Name two payment types where the three-way match doesn't apply.
4. Is the Ariba OF-347 a voucher?
5. What can replace a lost original invoice?

*Answers: Obligating document, receiving report, invoice · No, the 10% is only for exchange rate gains and losses · Leases, utilities, severable services or employee claims · No, it's only a PO · A copy marked "Duplicate Original" with administrative approval*

## Pomodoro 3: Leases, utilities, petty cash and cash vouchers

**Leases.** The contracting officer decides how closely to manage each lease, for example by withholding rent if the landlord ignores repairs. GSO confirms occupancy and which agency occupies the property. There are two methods.

| Method | How it works |
| --- | --- |
| **Traditional manual** | The FMO prepares a DS-2076 from a **GSO memo**. The housing officer's signature on the memo is the claim, proof of delivery and approval to pay |
| **PrOPP** (Property Related Obligations and Payments Platform) | The **Real Property Application (RPA)** feeds a lease profile in RFMS. It creates the obligation **30 days** before rent is due, held until the accountant approves, and an **RP voucher 22 days** before, held until the examiner approves |

Under PrOPP:

- The **Lease Reconciliation Report (LRR)** from SHIFTS replaces the GSO memo.
- The housing officer signs it, giving **proof of delivery and approval to pay**.
- The FMO signs it for funds.
- The **original lease plus the approved LRR is the obligating document**.
- Check that the banking details match the landlord on file.

**Utilities and communications**

- Ongoing utilities are obligated on an **OF-245 MOD** and adjusted by the "**burn rate**." **New phone installations need a PO.**
- Personal calls can't be paid with official funds (4 FAM 447.8-9). Unofficial calls become **accounts receivable** from the employee.
- Phone vouchers with long-distance calls need a signed statement that the calls were **necessary in the interest of the U.S. government**.
- Check the **billing period** to avoid paying twice.
- Verify meter readings or usage tracking.
- Split shared bills across agencies.

**Petty cash versus certified cash vouchers**

- A **certified cash voucher** is reviewed like any other voucher type, but the **Class B cashier** pays it locally. It's **certified before** payment. Forms include the DS-2076, DS-189 and OF-261.
- **Petty cash** is **paid first and examined after**. The sub-cashier summarizes it on a **DS-7635** (Cashier Reimbursement Voucher, formerly OF-1129), and the CO **certifies it after** payment, before the sub-cashier is replenished.

**The ideal petty cash flow:**

1. The Class B cashier advances money to a sub-cashier.
2. GSO pre-approves the purchase and the accountant gives fiscal data.
3. The sub-cashier advances money to the procurement agent.
4. The agent buys the item and returns the receipt and change.
5. The sub-cashier reconciles and takes the receipts to the Class B cashier.
6. The Class B cashier enters sub-vouchers in RFMS/C and replenishes.
7. The DS-7635 goes to the CO.

**DS-7635 checklist**

- A separate form **for each agency and each currency**.
- Sub-vouchers numbered in sequence.
- Original, approved receipts with no prohibited items.
- An **adding machine tape** that starts with a cleared "*" and matches the sub-vouchers.

**OF-1164** (SF-1164) covers employee claims for things like PLI, taxi and mileage, and calls from home. The claimant's signature in **Box 10** is the proof of performance. The supervisor's signature in **Box 8** is the approval.

**Self-check before your break**

1. Under PrOPP, what is the obligating document for a lease?
2. How many days before rent is due does PrOPP create the RP voucher?
3. Does a new phone line need a PO?
4. Is petty cash certified before or after payment?
5. On a DS-7635, when do you need separate forms?

*Answers: The original lease plus the approved Lease Reconciliation Report · 22 days · Yes · After · For each serviced agency and each currency*

## Pomodoro 4: Travel, allowances, representation and ORE

**The scenario.** A traveler's estimated out-of-pocket costs are $2,509.01. Their travel advance is $2,000, which is 80%.

**Travel authorizations** fall under object class **2100**. They aren't contracts, so **no contracting officer signs**; the authorizing officer and the FMO (funds) do. PCS orders come as a **TMFOUR** cable.

**Travel advances**

- Up to **80%** of estimated out-of-pocket costs. Tickets and directly billed lodging don't count.
- **Minimum $100.**
- A **100% advance** is allowed only for **LE Staff** facing financial hardship.
- Covers at most **45 days** of travel.
- Check that all earlier advances were cleared.
- The traveler agrees to file a voucher or repay **within 30 days** after the trip.

**When the traveler must file a voucher**

| Travel | Deadline |
| --- | --- |
| TDY | **5 workdays** after the trip ends |
| PCS | **7 workdays** after arriving at the new post |
| Extended travel | **7 workdays** after each 30 days |

**Receipts**

- Required for **every expense over $75**.
- **Lodging receipts are always required**, at any amount.
- Long-term lodging needs a copy of the lease.
- Unused tickets get turned in.

**What per diem covers**

- **Lodging:** room, daytime use, phone access fees, and in-room appliance fees.
- **Meals:** breakfast, lunch and dinner, with tips and taxes.
- **Incidentals:** tips, transport to meals, and **bottled water**.

Complimentary meals from airlines or hotels don't reduce per diem.

**Per diem rates come from:**

- GSA for CONUS;
- DoD for Alaska, Hawaii and U.S. territories;
- **State** for foreign locations.

**Other travel rules**

- A traveler can leave **2 days** before or after the "on or about" date without an amended TA.
- Conference attendees can arrive the day before and leave the day after.
- The CO explains in writing any amount disallowed, and the traveler can file a **reclaim voucher** with evidence.
- Guidance: the FTR, 14 FAM 500, 4 FAM 400 and 4 FAH-3 H-460.

**Allowances on the SF-1190** (TQSA, FTA, HSTA, education allowance and education travel). The **SF-1190 is the obligating document, claim and approval to pay all in one**.

- The employee signs **Box 24** (payee certificate).
- The approver (management or HR officer) signs **Box 25**.
- Fiscal data goes in **Block 23**.
- Eligibility questions go to **A/OPR/ALS**.
- In the DSSR, read **030 Applicability** and **040 Definitions** first.
- Watch ALDAC cables for changes.
- Posts may be **more restrictive, never less**, than the DSSR or 3 FAM for representation and ORE.

**Representation voucher checks:** funds initials, the post representation plan, event details, the **guest list**, a per-person cost within post limits, translated receipts for items over **$75**, and the 3 FAM 3240 and DSSR 300 certification.

**ORE voucher checks:** signed salary receipts from each residence employee, receipts over $75, and the **3.5% salary contribution** taken (or a copy of the OF-158 if paid by check).

**Self-check before your break**

1. What is the maximum travel advance percentage?
2. What is the minimum travel advance?
3. Within how many workdays must a TDY voucher be filed?
4. Above what amount is a receipt required, and which receipts are always required?
5. Which SF-1190 box holds the employee's payee certificate?

*Answers: 80% (100% only for LE Staff with hardship) · $100 · 5 workdays · $75; lodging receipts always · Box 24*

## Pomodoro 5: Red flags, the Prompt Payment Act and journal vouchers

**The scenario.** A new alternate CO is handed an old, smudged invoice that looks familiar. That's three red flags.

**Red flags**

1. You think you've seen it before (a **duplicate**). If you pay a duplicate, **getting the money back is your job alone**.
2. Erasures or strikeovers without initials.
3. An ordering or receiving officer who isn't on the authorized list.
4. Missing original invoices, lodging receipts, or receipts over $75.
5. A smudged or photocopied invoice.
6. The wrong appropriation, allotment or obligation number.
7. No English translation.
8. **Old documents**, which may be something already rejected that someone is trying on a new CO.

**How to question a voucher.** Question the **voucher, not the person**. Use joint problem solving and curiosity, for example: "I thought POs needed a receiving signature. Can you tell me more?" Insist on a pre-audit before vouchers reach you.

**Where to look**

| Question | Reference |
| --- | --- |
| Voucher examination | 4 FAM 420 |
| CO responsibilities | 31 U.S.C. 3528 |
| Approval and prepayment exam | 4 FAM 424 |
| Invoice requirements | 4 FAM 422 |
| Cashier questions | Cashier User Guide (CGFS) |
| Liability | Red Book, Chapter 9 |

**Prompt Payment Act (5 CFR 1315)**

- Requires **interest penalties for late payment** and authorizes taking **early-payment discounts**.
- Pay as close as possible to, but not after, the due date (4 FAM 422.1).
- **The penalty is paid automatically.** The vendor doesn't have to ask.
- It applies to **U.S. and foreign vendors**.
- It **doesn't apply** to payments to government employees or to **contract financing payments** (advances and progress payments). Partial deliveries and lease payments are *not* contract financing, so they are covered.

**When is a payment due?** **30 days** after the designated billing office receives a proper invoice, unless the contract says otherwise. The invoice counts as received on the **later** of:

- the date the office stamped it received, or
- **7 days after delivery** (or the acceptance date if earlier).

If nobody stamped it, use the vendor's invoice date. If the delivery ticket serves as the invoice, use the delivery date.

**How to calculate the penalty**

- Penalty = unpaid amount × Treasury rate ÷ **360** × days late.
- Use the rate in effect the **day after the due date**. Treasury publishes it twice a year, around **January 1 and July 1**.
- Use compound interest if more than 31 days late.
- **Foreign government rates take precedence** for local utilities.
- The payment date is the check date or the EFT settlement date.

**How the penalty is charged**

- Use a separate accounting line with the same fiscal data except the object code, which ends in **89** (2189 travel, 2289 freight, 2389 rent and utilities, 2489 printing, **2599** other services, 2689 supplies, 3189 personal property, 3289 real property).
- Pay it from the program's own funds. There's no extra appropriation for penalties.
- Manual reporting to headquarters is **no longer required**; RFMS captures it.

**Discounts**

- Terms like "**2/10**" mean a 2% discount if paid within 10 days.
- The discount period starts on the **invoice date**, or the received date if the invoice is undated.
- **Acceptance** must have happened, shown by a signed receiving report.
- The discount must be **economically justified** against Treasury's Current Value of Funds rate.

**Journal vouchers** fix accounting errors and handle serviced-agency reimbursements, on an **SF-1080, SF-1081 or OF-1017G**. For example, ICASS paid for supplies that were really for the ambassador, so a JV moves the cost to Program. The FMO doesn't have to sign the JV but approves it in RFMS.

**Self-check before your break**

1. Does a vendor have to request a Prompt Payment penalty?
2. When is a proper invoice due if the contract is silent?
3. How many days are in the year for the penalty calculation?
4. What do "2/10" terms mean?
5. Which form records a journal voucher?

*Answers: No, it's paid automatically · 30 days after the designated billing office receives it · 360 · 2% off if paid within 10 days · SF-1080, SF-1081 or OF-1017G*

## Practice exam questions

Q: Which is NOT one of the four parts of the voucher framework?
- [ ] Obligating document
- [ ] Valid claim
- [ ] Proof of performance or delivery
- [x] Statistical sample
Why: The fourth part is approval to pay.

Q: Under 4 FAM 424.1, prepayment examination does NOT need to confirm:
- [ ] The invoice is backed by a valid obligation
- [ ] All discounts and deductions were taken
- [ ] The payment hasn't already been made
- [x] The vendor is a small business
Why: The four objectives are valid obligation, proper and correct, adjustments, and no duplicate.

Q: Who actually disburses EFT payments for posts?
- [ ] The post cashier
- [ ] The FMO
- [x] The U.S. Disbursing Officer at GFS Charleston or Bangkok
- [ ] Treasury in Washington only
Why: Posts can't send EFTs themselves.

Q: On the UVDR, the "final flag" means:
- [ ] The voucher is urgent
- [x] This is the last payment on the obligation line, and the rest is de-obligated
- [ ] The CO has certified
- [ ] The vendor is new
Why: Remaining funds go back to the budget authority.

Q: If the CO finds an error in the Undisbursed Payments Query, they should:
- [ ] Fix the amount and approve it
- [x] Cancel it electronically with a reason and return it to the examiner
- [ ] Approve and send a JV later
- [ ] Ask GFS to fix it
Why: The cancel returns the voucher to the examiner for correction.

Q: In a three-way match, which three documents must agree?
- [x] The obligating document, receiving report and invoice
- [ ] The invoice, UVDR and bank statement
- [ ] The PO, budget plan and AOA
- [ ] The receiving report, signature card and invoice
Why: 13 STATE 57938.

Q: An invoice is 5% over the PO amount. What should happen?
- [ ] Pay it, since it's within the 10% tolerance
- [ ] Have the COR sign the invoice
- [x] Process a formal PO modification
- [ ] Pay the PO amount and ignore the rest
Why: The 10% RFMS tolerance applies only to exchange rate gains and losses.

Q: The three-way match does NOT apply to:
- [ ] A PO for office supplies
- [ ] A BPA call
- [x] A janitorial service contract payment
- [ ] A PO with full delivery
Why: Leases, utilities, severable services and employee claims need explicit approval.

Q: Which is a valid reason the COR signs approval without a three-way match?
- [ ] The vendor asked nicely
- [x] Goods are held at a consolidated shipping point and can't be opened
- [ ] The invoice is under $2,500
- [ ] The PO expired
Why: Partial deliveries are the other exception.

Q: For an Ariba purchase, which document is only a purchase order, not a voucher?
- [ ] DS-2076
- [x] OF-347/348
- [ ] UVDR
- [ ] DS-7635
Why: Posts use a DS-2076 as the voucher or treat the UVDR as the voucher.

Q: Payment should be made from:
- [ ] Any legible copy of the invoice
- [x] The original invoice (or a copy marked "Duplicate Original" with administrative approval)
- [ ] A faxed copy
- [ ] The vendor's email
Why: This guards against duplicate payments.

Q: For which payment did Treasury waive the receiving report requirement?
- [ ] Leases
- [x] SmartPay 3 purchase cards
- [ ] Utilities
- [ ] Travel advances
Why: Proof of delivery isn't required for SmartPay 3 card purchases.

Q: Under PrOPP, what serves as proof of delivery and approval to pay for a lease?
- [ ] The landlord's invoice
- [x] The housing officer's signature on the Lease Reconciliation Report
- [ ] The UVDR
- [ ] The AOA
Why: The LRR replaces the GSO memo used in the manual process.

Q: When must a phone voucher include a statement that calls were necessary in the government's interest?
- [ ] Always
- [x] When it includes long-distance charges
- [ ] Only for residences
- [ ] Never
Why: Unofficial calls also become accounts receivable.

Q: Petty cash reimbursements on the DS-7635 are certified:
- [ ] Before payment
- [x] After payment, before replenishing the sub-cashier
- [ ] Only at year end
- [ ] By the cashier alone
Why: Certified cash vouchers, by contrast, are certified before payment.

Q: What is the maximum regular travel advance?
- [ ] 50%
- [ ] 75%
- [x] 80% of estimated out-of-pocket expenses
- [ ] 100%
Why: 100% only for LE Staff facing hardship; at most 45 days.

Q: A TDY traveler must file their voucher within:
- [ ] 3 workdays
- [x] 5 workdays
- [ ] 7 workdays
- [ ] 30 days
Why: PCS and extended travel get 7 workdays.

Q: Receipts are required for travel expenses over:
- [ ] $25
- [ ] $50
- [x] $75 (lodging always)
- [ ] $100
Why: Lodging receipts are needed regardless of amount.

Q: Per diem incidental expenses include:
- [ ] Airfare
- [ ] Rental car
- [x] Tips to porters and bottled water
- [ ] Excess baggage
Why: Transportation and baggage are separate expenses.

Q: Per diem rates for foreign locations are set by:
- [ ] GSA
- [ ] DoD
- [x] The Department of State
- [ ] The post
Why: GSA covers CONUS; DoD covers Alaska, Hawaii and territories.

Q: On the SF-1190, which box is the employee's payee certificate?
- [ ] Block 23
- [x] Box 24
- [ ] Box 25
- [ ] Box 26
Why: Box 25 is the approving officer; Block 23 holds fiscal data.

Q: For representation and ORE, a post's rules may be:
- [ ] More generous than the DSSR
- [x] More restrictive than the DSSR, never less
- [ ] Anything the ambassador decides
- [ ] Identical to the DSSR only
Why: 3 FAM 3000 and DSSR set the outer limits.

Q: As a new alternate CO, you're handed vouchers with old documents. Why is that a red flag?
- [ ] Old invoices can't be paid
- [x] It may be an attempt to get you to certify something already rejected
- [ ] Old invoices need GAO approval
- [ ] It means the vendor went bankrupt
Why: One of the eight red flags in the lesson.

Q: Which is the best way to question a voucher?
- [ ] "This is wrong. Fix it."
- [x] "I thought POs needed a receiving signature. Can you tell me more?"
- [ ] Return it without comment
- [ ] Report the examiner to the DCM
Why: Question the voucher, not the person.

Q: Without a different contract term, a proper invoice is due:
- [ ] 10 days after receipt
- [ ] 15 days after receipt
- [x] 30 days after the designated billing office receives it
- [ ] 60 days after delivery
Why: 5 CFR 1315.

Q: The Prompt Payment Act does NOT apply to:
- [ ] Foreign vendors
- [ ] Lease payments
- [ ] Partial deliveries
- [x] Contract financing payments such as advance and progress payments
Why: It also doesn't apply to payments to government employees.

Q: Prompt Payment interest is calculated using:
- [ ] A 365-day year and the rate on the invoice date
- [x] A 360-day year and the rate in effect the day after the due date
- [ ] A flat 1% per month
- [ ] The vendor's own late fee
Why: Treasury publishes the rate around January 1 and July 1.

Q: A late payment penalty on a contract for "other services" is charged to object code:
- [ ] 2389
- [x] 2599
- [ ] 2689
- [ ] 3189
Why: Same fiscal data as the original payment except the sub-object code.

Q: Invoice terms "2/10" mean:
- [ ] 2 payments over 10 months
- [x] A 2% discount if paid within 10 days
- [ ] Pay within 2 days or a 10% penalty
- [ ] 10% off if paid in 2 days
Why: The discount must be economically justified, and acceptance must have occurred.

Q: ICASS paid for supplies that were actually for the ambassador. What fixes it?
- [ ] A new purchase order
- [ ] A ratification
- [x] A journal voucher moving the cost to Program
- [ ] A Prompt Payment penalty
Why: JVs use the SF-1080, SF-1081 or OF-1017G.
