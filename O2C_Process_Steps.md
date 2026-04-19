# O2C Process — Step-by-Step Documentation
## KIIT Enterprises Pvt. Ltd. | SAP SD Module

---

### STEP 1 — Customer Inquiry (VA11)

**Business Context:**
Customer CUST001 (Reliance Industries) contacts KIIT Enterprises expressing interest in purchasing 50 units of Industrial Pump (MAT001).

**SAP Navigation:**
`SAP Menu → Logistics → Sales and Distribution → Sales → Inquiry → Create`

**Transaction Code:** VA11

**Key Fields to Fill:**
- Inquiry Type: IN
- Sales Organization: SO01
- Distribution Channel: DC01
- Division: DV01
- Sold-to Party: CUST001
- Material: MAT001
- Order Quantity: 50 EA
- Requested Delivery Date: [+30 days from today]

**Output:** Inquiry document number generated (e.g., 1000000012)

---

### STEP 2 — Quotation (VA21)

**Business Context:**
Sales team reviews the inquiry and creates a formal quotation with price INR 45,000 per unit, valid for 30 days.

**SAP Navigation:**
`SAP Menu → Logistics → Sales and Distribution → Sales → Quotation → Create`

**Transaction Code:** VA21

**Key Fields to Fill:**
- Quotation Type: QT
- Reference: Inquiry number from Step 1
- Validity Start: Today's date
- Validity End: Today + 30 days
- Net Price: INR 45,000 per EA
- Payment Terms: NT30 (Net 30 days)
- Incoterms: CIF Bhubaneswar

**Output:** Quotation document number generated (e.g., 2000000008)
**Total Quotation Value:** INR 22,50,000

---

### STEP 3 — Sales Order (VA01)

**Business Context:**
Customer approves the quotation. A legally binding Sales Order is created in SAP.

**SAP Navigation:**
`SAP Menu → Logistics → Sales and Distribution → Sales → Order → Create`

**Transaction Code:** VA01

**Key Fields to Fill:**
- Order Type: OR (Standard Order)
- Reference: Quotation number from Step 2
- Purchase Order No: RIL-PO-2026-001 (customer's PO number)
- Requested Delivery Date: Confirmed date

**Automatic System Checks:**
1. Credit Check — verifies CUST001 has sufficient credit limit
2. Availability Check — confirms 50 units of MAT001 available at PL01
3. Pricing — pulls condition records (PR00) for price determination

**Output:** Sales Order number generated (e.g., 3000000025)
**Order Value:** INR 22,50,000

---

### STEP 4 — Outbound Delivery (VL01N + VL02N)

**Business Context:**
Warehouse team prepares the shipment — picking, packing, and posting goods issue.

**SAP Navigation (Create Delivery):**
`SAP Menu → Logistics → SD → Shipping and Transportation → Outbound Delivery → Create → Single Document`

**Transaction Code:** VL01N

**Key Fields:**
- Shipping Point: SP01
- Selection Date: Planned Goods Issue Date
- Sales Order: [number from Step 3]

**Sub-steps within Delivery:**
1. **Picking (LT0A):** Warehouse picks 50 units from SL01
2. **Packing:** Items packed in export cartons
3. **Post Goods Issue — VL02N:** Confirms physical dispatch

**Accounting Entry on PGI:**
- Debit: Cost of Goods Sold (COGS) — INR 18,00,000
- Credit: Inventory / Stock Account — INR 18,00,000

**Output:** Delivery document number (e.g., 8000000041)

---

### STEP 5 — Billing Document / Invoice (VF01 + VF02)

**Business Context:**
Finance team creates the commercial invoice to send to customer with payment demand.

**SAP Navigation:**
`SAP Menu → Logistics → Sales and Distribution → Billing → Billing Document → Create`

**Transaction Code:** VF01

**Key Fields:**
- Billing Type: F2 (Commercial Invoice)
- Reference: Delivery document from Step 4

**Transaction Code for Release:** VF02
- Go to: Billing Document → Change → Release to Accounting

**Accounting Entry on Billing:**
- Debit: Accounts Receivable (CUST001) — INR 22,50,000
- Credit: Revenue Account (Sales) — INR 22,50,000

**Output:** Billing document number (e.g., 9000000019)
**Payment Due Date:** Invoice date + 30 days (from payment terms NT30)

---

### STEP 6 — Incoming Payment (F-28)

**Business Context:**
Customer pays INR 22,50,000 via bank transfer on due date. Finance team records and clears the payment.

**SAP Navigation:**
`SAP Menu → Accounting → Financial Accounting → Accounts Receivable → Document Entry → Incoming Payments`

**Transaction Code:** F-28

**Key Fields:**
- Document Date: Payment date
- Posting Date: Today
- Bank Account: HDFC Main Current Account
- Amount: INR 22,50,000
- Customer: CUST001
- Invoice Reference: Billing document from Step 5

**Accounting Entry:**
- Debit: Bank / Cash Account — INR 22,50,000
- Credit: Accounts Receivable (CUST001) — INR 22,50,000

**Output:** Clearing document generated. Customer account balance = ZERO (fully cleared).

---

### Reporting & Verification

| Report | T-Code | Purpose |
|--------|--------|---------|
| Customer Line Items | FBL5N | View all open/cleared items for CUST001 |
| Billing Document List | VF05 | View all invoices for period |
| Sales Order Report | VA05 | View all sales orders by customer |
| Document Flow | VA03 → Environment → Display Document Flow | Full chain from inquiry to payment |

---

*End of O2C Process Documentation*
*KIIT Enterprises Pvt. Ltd. | Harsh Lal | 23053211*
