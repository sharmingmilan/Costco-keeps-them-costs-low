# Costco Receipts — Processing Rules

See parent `CLAUDE.md` for universal splitting rules, housemate info, and folder structure.

---

## Receipts

Receipts are always PDFs exported from the Costco app — consistent, machine-readable format. See `README.md` for export instructions.

---

## Folder Structure

```
Costco Receipts/
├── CLAUDE.md
├── Confirmed_Items.md      ← item assignment history, read at start of each session
├── Receipts/               ← source PDFs (read-only, git-ignored)
├── Verification/           ← I write blank CSVs here; Person1 fills and overwrites
└── Output/                 ← final split spreadsheets (.xlsx)
```

---

## Categorization Logic

### Auto-assign as Shared Household
Items that are clearly household consumables shared between both people:
- Cleaning supplies (dish soap, dishwasher tabs/gel, toilet cleaner, sponges, magic erasers, disinfecting wipes, dusters)
- Paper goods (toilet paper, paper towels, napkins)
- Laundry (detergent, dryer sheets, laundry bags)
- Air fresheners (Febreze, etc.)
- Shared kitchen tools/appliances (pitcher, organizer bins, spice grinders)
- Pantry staples used in cooking for both (olive oil, ghee, lentils, salt, pepper, organic frozen veg, bone broth)

> **Setup:** Adjust this list to match your household's shared items.

**Note:** Present alongside other items needing review — do not treat as confirmed.

### Needs Verification
Everything else requires Person1 to confirm ownership:
- Personal care (shampoo, conditioner, body wash)
- Protein supplements (protein shakes, protein bars, yogurt)
- Beverages (energy drinks, electrolyte packets)
- Clothing / apparel
- Individual food items (fish, poultry, snacks, frozen meals)
- Large purchases (furniture, mattresses, etc.)
- Bath towels (could be personal or shared)

> **Setup:** Adjust this list to match your household's preferences.

---

## Workflow: Processing a New Receipt

0. **Identify new receipts** — compare PDFs in `Receipts/` against existing files in `Output/`. Only process PDFs that don't have a corresponding `Split_<date>.xlsx`. If multiple new receipts exist, process them all in the same session.
1. **Read the receipt PDF** from `Receipts/` — extract all line items with item codes, names, prices, and the `Y`/`N` taxability flag at the end of each line
2. **Read `Confirmed_Items.md`** — pre-fill suggested owners based on history
3. **Resolve abbreviated names** — Costco uses short codes (e.g. "CELSIUSENRGY", "CHBNI20G16CT"). Web search each ambiguous item using the item number + abbreviation to find the full product name. Use `app.warehouserunner.com/costco/<item_number>` as a reliable lookup source.
4. **Apply discounts** — instant savings and coupon discounts appear as negative line items tied to the item above them (e.g. `359570 /1352242 2.00-` means $2 off item 1352242). Apply these to the item's price before recording.
5. **Record CRV deposits** — CRV lines appear beneath the item they belong to and are marked `T` (taxable) or `N` (not taxable). Add the CRV amount to the item's price. Flag in Notes if the CRV taxability differs from the item's.
6. **Record the total tax** from the bottom of the receipt (e.g. `TAX 13.00`). This is used for proportional allocation — do not calculate tax independently.
7. **Categorize each item** using the logic above
8. **Write verification CSV** to `Verification/` — see format below
9. **Person1 fills in the Owner column** directly in the CSV (any text editor or spreadsheet app), saves it, and tells me it's done — do not generate output until explicitly told
10. **Read the filled CSV** and generate `Split_<YYYY-MM-DD>.xlsx` to `Output/`
11. **Update `Confirmed_Items.md`** with any newly confirmed items

---

## Taxability Rules

Each receipt line ends with `Y` (taxable) or `N` (not taxable). **Always use this flag as the source of truth** — do not infer taxability from the `E` prefix or category.

General notes:
- The `E` prefix means EBT-eligible food — it mostly correlates with non-taxable, but **not always**
- Carbonated beverages are often `E` prefix but `Y` — many states tax carbonated drinks
- CRV deposits have their own `T`/`N` flag and must be treated independently of the item

**Do not attempt to calculate the tax rate** — use the receipt's tax total directly and allocate it proportionally.

---

## Tax Allocation Method

Tax is allocated proportionally based on each person's share of the taxable subtotal:

```
Person1's taxable = sum(Person1's taxable items) + sum(Shared taxable items) / 2
Person2's taxable = sum(Person2's taxable items) + sum(Shared taxable items) / 2
Person1's tax     = (Person1's taxable / total taxable) × receipt tax total
Person2's tax     = (Person2's taxable / total taxable) × receipt tax total
```

This is calculated and written directly into the Summary sheet when generating the output file.

---

## Verification CSV Format

File: `Verify_<YYYY-MM-DD>.csv`

Columns:
- `#` — row number
- `Receipt Date`
- `Item Code`
- `Full Product Name`
- `Category`
- `Taxable` — pre-filled from receipt `Y`/`N` flag; Person1 may override if clearly wrong
- `Price` — after discounts (includes CRV if applicable)
- `Suggested Owner` — pre-filled based on categorization + `Confirmed_Items.md`
- `Owner` — **left blank for Person1 to fill in** (Person1 / Person2 / Shared)
- `Notes` — dietary flags, discount details, CRV details, etc.

---

## Output: Spreadsheet Format

File: `Output/Split_<YYYY-MM-DD>.xlsx`

### Sheet 1: All Items
Columns:
- Receipt Date
- Item Code
- Full Product Name
- Category
- Price (after discounts)
- Taxable (Y/N)
- Owner (Person1 / Person2 / Shared)
- Person1's Share ($) — pre-tax item cost
- Person2's Share ($) — pre-tax item cost
- Notes

### Sheet 2: Summary
- Pre-tax subtotal per person
- Receipt tax total (hardcoded from receipt)
- Each person's taxable subtotal (SUMPRODUCT formula)
- Each person's allocated tax (proportional)
- Grand total per person (subtotal + tax)
- **Person2 owes Person1** (Person2's grand total)

---

## Known Item History
Confirmed item assignments are tracked in `Confirmed_Items.md`. Read it at the start of each session.

- **Always = Yes** items: auto-assign and flag for confirmation
- **Always = No** items: pre-fill as a suggestion, but always present for verification — the owner may have changed

After Person1 confirms assignments, update `Confirmed_Items.md` with any newly confirmed items (mark personal/dietary as `Always = Yes`, everything else as `Always = No`).

---

## Item Code Lookup Tips
- `app.warehouserunner.com/costco/<item_number>` — best source for item numbers
- `costco.com` direct search by item number also works
- Prefix "KS" = Kirkland Signature
- "E" prefix on receipt line = food/grocery item (EBT-eligible) — **does not guarantee non-taxable**
- `**item**` with asterisks on receipt = discontinued/closeout item
