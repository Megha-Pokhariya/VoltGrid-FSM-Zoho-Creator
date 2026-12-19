# VoltGrid FSM: Field Service Management on Zoho Creator

A low-code Field Service Management app built on **Zoho Creator** for a fictional energy-equipment company, VoltGrid. It services Industrial UPS units, Solar Inverters and EV Chargers. The app runs the whole service lifecycle: a customer reports a fault, a technician is assigned, the parts used are recorded, stock is deducted, and an invoice is created with the right contract pricing.

## Command Centre dashboard

![Command Centre dashboard](dashboard.png)

## Features

- **Master data:** Customers (with zone and tier), Installed Assets, Technicians (with zone, skills and status) and Spare Parts Inventory.
- **Service Tickets:** a Parts Used subform, proof-of-work photo and customer digital signature.
- **SLA engine:** Platinum + Critical gets 4 hours, Gold + Critical gets 8 hours, everything else gets 24 hours.
- **Smart assignment:**
  - Picking a customer limits the asset list to that customer's assets.
  - Picking an asset limits the technician list to technicians in the customer's zone, with the right skill, who are Available.
- **Validations:**
  - A part must be compatible with the asset type.
  - The quantity used cannot exceed stock.
  - Closing a ticket needs labour hours, a photo and a signature.
  - Closed tickets are locked.
- **Automatic invoicing on close:**
  - Stock is deducted, and a reorder email is sent when a part falls below its reorder level.
  - The contract type is detected and priced:
    - **Warranty** (reported date on or before the warranty expiry): free.
    - **AMC** (active contract): labour and callout are free, and parts are billed at 80%.
    - **Out-of-Contract:** ₹1,500 callout + ₹800 per hour + parts.
  - Parts cost and margin are tracked.
- **Repeat-failure detection:** a fault on the same asset within 30 days of a closed ticket is flagged.
- **Technician status:** set to On-Job when assigned, and back to Available when the ticket closes.
- **Command Centre dashboard:** shows Open, Critical Open, Closed, SLA Breached, Repeat Failures, Low Stock Parts and Parts Revenue, plus live ticket and invoice tables.

## Data model

```
Customers ──< Installed Assets ──< Service Tickets >── Technicians
                                       │  └─< Parts Used >── Spare Parts Inventory
                                       └──> Invoices
```

## Workflows (`.dg` files)

| # | Workflow | Trigger |
|---|---|---|
| 1 | Ticket_On_Load | Created → Load of the form |
| 2 | Set_SLA_Deadline | Created → Validations on form submission |
| 3 | Filter_Assets_By_Customer | User input of Customers |
| 4 | Filter_Technicians | User input of Installed Assets |
| 5 | Ticket_Edit_Checks | Edited → Validations on form submission |
| 6 | Invoice_On_Close | Edited → Successful form submission |
| 7 | Repeat_Failure_Check | Created → Validations on form submission |

## Test results

| Test | Expected | Result |
|---|---|---|
| Apex Hospital (Platinum), Critical | SLA = reported time + 4h | ✅ |
| SP-EV-03 used on a Solar Inverter | Blocked by the compatibility check | ✅ |
| AMC ticket, 2 × SP-EV-04 | Contract AMC, parts ₹4,200 | ✅ |
| Out-of-Contract ticket, 2 × SP-INV-03, 4h | ₹2,200 + ₹3,200 + ₹1,500 = ₹6,900 | ✅ |
| Dashboard KPIs | Match the underlying records | ✅ |

### Invoices generated automatically when a ticket closes

![Auto-generated invoices](invoices.png)

### Validation blocking an incompatible part

![Part compatibility validation](validation-error.png)

## How to run it

1. Sign in to [Zoho Creator](https://creator.zoho.com).
2. Go to **Create Application → Import** and upload `VoltGrid.ds`.
3. Import the 4 CSV files, in numbered order, into each form's report.

## Repository structure

```
VoltGrid.ds       Full Zoho Creator application export
*.dg              The 7 workflow scripts in Deluge
*.csv             Seed data (fictional companies and people)
```

All the data in this repository is fictional.
