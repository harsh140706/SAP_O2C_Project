# Company Configuration — KIIT Enterprises Pvt. Ltd.
## SAP Enterprise Structure Setup

---

## 1. Company Code Configuration (FI)

| Parameter | Value | Description |
|-----------|-------|-------------|
| Company Code | KIIT | 4-character unique identifier |
| Company Name | KIIT Enterprises Pvt. Ltd. | Full legal entity name |
| Country | IN | India |
| Currency | INR | Indian Rupee |
| Language | EN | English |
| Fiscal Year Variant | V3 | April to March (Indian FY) |
| Posting Period Variant | KIIT | Controls open/close periods |
| Chart of Accounts | CAIN | India standard chart of accounts |

---

## 2. Sales Organization Structure (SD)

| Org Element | Key | Description |
|-------------|-----|-------------|
| Sales Organization | SO01 | KIIT Sales Org — India |
| Distribution Channel | DC01 | Direct Sales |
| Division | DV01 | Industrial Equipment |
| Sales Area | SO01/DC01/DV01 | Combined sales area |
| Sales Office | SOFF1 | Bhubaneswar HQ |
| Sales Group | SG01 | North India Sales Team |

---

## 3. Logistics / Plant Structure (MM)

| Org Element | Key | Description |
|-------------|-----|-------------|
| Plant | PL01 | Bhubaneswar Manufacturing Plant |
| Storage Location | SL01 | Finished Goods Warehouse |
| Shipping Point | SP01 | Bhubaneswar Dispatch Point |
| Loading Point | LP01 | Gate 1 — Truck Loading Bay |
| Warehouse Number | WH01 | Main Warehouse |

---

## 4. Master Data

### Customer Master (XD01)
| Field | Value |
|-------|-------|
| Customer Code | CUST001 |
| Customer Name | Reliance Industries Ltd. |
| Account Group | KUND (Standard Customer) |
| City | Mumbai |
| Country | IN |
| Reconciliation Account | 140000 (AR Trade) |
| Payment Terms | NT30 (Net 30 days) |
| Incoterms | CIF |
| Credit Limit | INR 50,00,000 |
| Sales District | WEST |

### Material Master (MM01)
| Field | Value |
|-------|-------|
| Material Code | MAT001 |
| Description | Industrial Pump — Type A |
| Material Type | FERT (Finished Product) |
| Industry Sector | M (Mechanical Engineering) |
| Base Unit of Measure | EA (Each) |
| Sales Unit | EA |
| Division | DV01 |
| MRP Type | PD (MRP with planned orders) |
| Valuation Class | 7920 (Finished Goods) |
| Standard Price | INR 36,000 per EA |
| Sales Price (Condition PR00) | INR 45,000 per EA |

---

## 5. Pricing Configuration

| Condition Type | Description | Value |
|----------------|-------------|-------|
| PR00 | Base Price | INR 45,000 / EA |
| K007 | Customer Discount | 0% (no discount for CUST001) |
| MWST | Output Tax (GST) | 18% |
| Net Value | Before tax | INR 22,50,000 |
| Tax Amount | GST 18% | INR 4,05,000 |
| **Gross Total** | **Invoice Total** | **INR 26,55,000** |

---

## 6. Key Integration Points

```
SD Sales Order (VA01)
      ↓
MM Availability Check → PL01 Stock
      ↓  
FI Credit Check → CUST001 Credit Limit
      ↓
SD Delivery (VL01N) → MM Goods Issue → FI COGS Entry
      ↓
SD Billing (VF01) → FI AR Entry → Revenue Recognition
      ↓
FI Payment (F-28) → Bank Entry → AR Clearing
```

---

*Configuration document for KIIT Enterprises Pvt. Ltd.*
*Harsh Lal | 23053211 | KIIT | 2023–2027*
