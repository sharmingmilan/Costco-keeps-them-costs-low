# Receipts Management — Project Context

## Purpose
Track and split household purchases between two housemates: **Person1** and **Person2**.
Receipts are organized by store in subfolders. Each subfolder has its own `CLAUDE.md` with store-specific processing rules.

> **Setup:** Replace `Person1` and `Person2` with your actual names throughout all `CLAUDE.md` files and `README.md` before your first use.

---

## Housemates
- **Person1** — initiates purchases, submits receipts
- **Person2** — Person1's housemate, pays Person1 back for their share

---

## Universal Splitting Rules
- **Shared household items** → split 50/50 between Person1 and Person2
- **Personal items** → assigned entirely to that person (no split)
- Discounts and savings are applied to the item price before splitting
- Tax is allocated proportionally based on each person's share of the taxable subtotal
- All auto-categorized items require Person1's verification before finalizing

---

## Person's Dietary Rules (apply across all stores)
Person1 does **not** eat:
- [DIETARY_RESTRICTION_1, e.g. red meat: beef, bison, lamb, pork]
- [DIETARY_RESTRICTION_2, e.g. shrimp / shellfish]

Person2 does **not** eat:
- [DIETARY_RESTRICTION_1, e.g. red meat: beef, bison, lamb, pork]
- [DIETARY_RESTRICTION_2, e.g. shrimp / shellfish]

Any item containing these should be **auto-assigned to Person2**, but still flagged for Person1's confirmation.

> **Setup:** Replace the restrictions above with your own. Delete this section entirely if not applicable.

---

## Folder Structure

```
Receipts Management/
├── CLAUDE.md
├── _Archive/               ← retired files kept for reference
└── Costco Receipts/        ← see subfolder CLAUDE.md for processing rules
    ├── CLAUDE.md
    ├── Confirmed_Items.md
    ├── Receipts/           ← source PDFs (read-only, excluded from git)
    ├── Verification/       ← CSV verification files
    └── Output/             ← final split spreadsheets
```

> Add new store subfolders as needed (e.g. `Amazon/`, `Trader Joes/`), each with their own `CLAUDE.md`.

---

## Output
Each subfolder produces an **Excel file** (`.xlsx`) in its `Output/` folder. Each file contains two sheets: **All Items** (line-by-line breakdown) and **Summary** (per-person totals including proportional tax). See the subfolder's `CLAUDE.md` for format details.
