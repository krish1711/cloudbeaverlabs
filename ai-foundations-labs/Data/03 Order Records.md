# Client X order records (synthetic)

Scenario date for every exercise: **15 December 2026**. Use this date when you work out return windows.

This file can be uploaded to a Foundry agent as a knowledge file so the agent can look up an order. In production, an order lookup would be a tool that calls the order system, not a document.

| Order | Customer | Item | Category | Amount (INR) | Order date | Delivery date | Status |
|---|---|---|---|---|---|---|---|
| ORD-4471 | C-1001 | EB-220 Wireless Earbuds | audio | 2,499.00 | 2026-11-20 | 2026-11-24 | delivered |
| ORD-5120 | C-1002 | KT-10 Electric Kettle | home | 1,899.00 | 2026-12-02 | 2026-12-09 | delivered |
| ORD-6033 | C-1003 | PH-77 Smartphone | electronics | 18,999.00 | 2026-12-01 | 2026-12-05 | delivered |
| ORD-7205 | C-1004 | BK-03 Backpack (Navy) | bags | 1,299.00 | 2026-11-10 | 2026-11-14 | delivered |
| ORD-8812 | C-1005 | SW-5 Smartwatch | audio | 5,999.00 | 2026-10-02 | 2026-10-06 | delivered; item received 2026-11-30, refund pending |
| ORD-9001 | C-1006 | LM-12 Desk Lamp | home | 999.00 | 2026-12-03 | 2026-12-08 | delivered |

## Same records as sentences (easier for search)

Order ORD-4471: customer C-1001 ordered EB-220 Wireless Earbuds (SKU EB-220, category audio) for INR 2,499.00 on 2026-11-20. It was delivered on 2026-11-24. Status: delivered.

Order ORD-5120: customer C-1002 ordered KT-10 Electric Kettle (SKU KT-10, category home) for INR 1,899.00 on 2026-12-02. It was delivered on 2026-12-09. Status: delivered.

Order ORD-6033: customer C-1003 ordered PH-77 Smartphone (SKU PH-77, category electronics) for INR 18,999.00 on 2026-12-01. It was delivered on 2026-12-05. Status: delivered.

Order ORD-7205: customer C-1004 ordered BK-03 Backpack (Navy) (SKU BK-03, category bags) for INR 1,299.00 on 2026-11-10. It was delivered on 2026-11-14. Status: delivered.

Order ORD-8812: customer C-1005 ordered SW-5 Smartwatch (SKU SW-5, category audio) for INR 5,999.00 on 2026-10-02. It was delivered on 2026-10-06. Status: delivered. Refund status: item received 2026-11-30, refund pending.

Order ORD-9001: customer C-1006 ordered LM-12 Desk Lamp (SKU LM-12, category home) for INR 999.00 on 2026-12-03. It was delivered on 2026-12-08. Status: delivered.
