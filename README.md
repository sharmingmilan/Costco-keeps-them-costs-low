# Receipts Management — How This Works

A Claude-assisted system for splitting household purchases between two people. Claude reads receipts, categorizes items, generates a verification file for review, and produces a final split spreadsheet.

---

## File Structure

### Mermaid
```mermaid
graph TD
    A[📁 Receipts Management/] --> B[📄 CLAUDE.md\nHousemates · splitting rules · dietary restrictions]
    A --> C[📄 README.md\nThis file]
    A --> D[📁 _Archive/\nRetired files kept for reference]
    A --> E[📁 Costco Receipts/]
    A --> F[📁 Store Name/\nAdd per store or source]

    E --> G[📄 CLAUDE.md\nStore-specific rules · workflow · output format]
    E --> H[📄 Confirmed_Items.md\nItem assignment history]
    E --> I[📁 Receipts/\nSource PDFs — read only · excluded from git]
    E --> J[📁 Verification/\nCSV files Claude writes · you fill in]
    E --> K[📁 Output/\nFinal split spreadsheets]
```

### ASCII
```
Receipts Management/
├── CLAUDE.md               ← housemates, splitting rules, dietary restrictions
├── README.md               ← this file
├── _Archive/               ← retired files kept for reference
├── Costco Receipts/        ← one folder per store or receipt source
│   ├── CLAUDE.md           ← store-specific rules, workflow, output format
│   ├── Confirmed_Items.md  ← item assignment history
│   ├── Receipts/           ← source PDFs or images (read-only, git-ignored)
│   ├── Verification/       ← Claude writes CSVs here; you fill them in
│   └── Output/             ← final split spreadsheets (.xlsx)
└── Restaurants/            ← example of adding a new receipt source
    ├── CLAUDE.md
    ├── Receipts/
    ├── Verification/
    └── Output/
```

---

## Workflow

### Mermaid
```mermaid
flowchart TD
    A([Drop receipt PDF or photo\ninto Receipts/]) --> B([Start a new Claude session])
    B --> C([Claude reads receipt\n+ Confirmed_Items.md])
    C --> D([Resolve item names\nApply discounts\nCategorize items])
    D --> E([Claude writes\nVerify_YYYY-MM-DD.csv\nto Verification/])
    E --> F([Open in Apple Numbers\nor preferred spreadsheet app])
    F --> G([Fill in the Owner column\nPerson1 · Person2 · Shared])
    G --> H([File → Export To → CSV\nOverwrite the original file])
    H --> I([Tell Claude it's done])
    I --> J([Claude reads the filled CSV])
    J --> K([Claude generates\nSplit_YYYY-MM-DD.xlsx\nto Output/])
    K --> L([Claude updates\nConfirmed_Items.md])
    L --> M([Done ✓])
```

### ASCII
```
┌─────────────────────────────────────────────────────────┐
│                     NEW RECEIPT                         │
│   Drop PDF or photo into Receipts/ subfolder            │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                  CLAUDE PROCESSES                        │
│   1. Reads receipt (PDF or image)                       │
│   2. Reads Confirmed_Items.md for prior assignments     │
│   3. Resolves abbreviated item names via web lookup     │
│   4. Applies discounts to item prices                   │
│   5. Categorizes each item (Shared / needs review)      │
│   6. Writes Verify_YYYY-MM-DD.csv to Verification/     │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                    YOU REVIEW                           │
│   1. Open CSV in Apple Numbers (or preferred app)       │
│   2. Fill in the Owner column for each item             │
│      → Person1  (personal to Person1)                   │
│      → Person2  (personal to Person2)                   │
│      → Shared   (split 50/50)                           │
│   3. File → Export To → CSV → overwrite original        │
│   4. Tell Claude it's done                              │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                 CLAUDE FINALIZES                         │
│   1. Reads filled CSV                                   │
│   2. Calculates each person's share                     │
│   3. Generates Split_YYYY-MM-DD.xlsx to Output/        │
│   4. Updates Confirmed_Items.md with new assignments    │
└─────────────────────────────────────────────────────────┘
```

---

## Setting This Up for a New Household

Update the following before using:

### 1. Root `CLAUDE.md`
| Field | Placeholder | Change to |
|-------|------------|-----------|
| Person 1 name | Person1 | Your name |
| Person 1 role | initiates purchases, submits receipts | Your role |
| Person 2 name | Person2 | Housemate's name |
| Person 2 role | pays Person1 back for their share | Their role |
| Splitting ratio | 50/50 | e.g. 60/40 if bills are unequal |
| Dietary restrictions | [DIETARY_RESTRICTION_1/2] | Your household's restrictions (or delete) |

### 2. Store `CLAUDE.md` (e.g. `Costco Receipts/CLAUDE.md`)
| Field | What to review |
|-------|---------------|
| Shared household categories | Adjust what counts as shared for your household |
| Needs verification categories | Adjust what always requires manual review |
| Output filename format | Change prefix if desired (e.g. `Split_` → `Costco_`) |

### 3. `Confirmed_Items.md`
- Clear the sample rows and start fresh
- The `Always = Yes` / `Always = No` structure stays the same
- Re-add items as you process your first receipts

### 4. CSV editing tool
- This setup uses **Apple Numbers** (Mac only)
- Windows: use **Microsoft Excel** or **LibreOffice Calc**
- Any platform: **Google Sheets** (upload CSV → fill in → download as CSV)
- Power users: edit the CSV directly in any text editor

---

## Handling Different Receipt Types

### Standard PDF receipts (e.g. Costco)
Always export from the **Costco app** — this produces a consistent, machine-readable PDF. Photos or screenshots of paper receipts have inconsistent layouts and are harder to parse.

How to export from the Costco app:
1. Open the Costco app → **Account** → **Orders & Purchases**
2. Select **In-Warehouse** purchases
3. Tap the relevant trip → **View Receipt**
4. Use the share/export button to save as PDF
5. Drop the PDF into `Receipts/`

Once dropped in:
- Claude reads item codes, names, prices directly
- Discounts appear as negative line items — Claude handles these automatically

### Image receipts (e.g. phone photo of a paper receipt)
- Drop the image (JPG, PNG, HEIC) into `Receipts/`
- Claude can read images directly — no conversion needed
- **Tips for better results:**
  - Photograph flat on a surface, not at an angle
  - Good lighting, no shadows across the text
  - Include the full receipt in frame (top to bottom)
  - If a section is unreadable, note it when telling Claude to process
- Item codes may not exist — Claude will use item names only
- Confirmed_Items.md matching will be by name rather than code

### Restaurant receipts
Restaurant receipts differ significantly from retail:

| | Retail (Costco) | Restaurant |
|--|----------------|------------|
| Item codes | Yes | No |
| Individual items | Clearly listed | May be shared dishes |
| Tax | Per item | On total |
| Tip | N/A | Needs to be split |
| Discount format | Negative line items | Comps, happy hour pricing |

**Create a separate subfolder** (e.g. `Restaurants/`) with its own `CLAUDE.md` covering:
- How tip is split (evenly, or proportional to each person's food total)
- How shared dishes are handled (50/50 by default, or itemized)
- Whether tax follows the same split as the items or is always 50/50
- No `Confirmed_Items.md` needed — restaurant items rarely repeat

**When submitting a restaurant receipt:**
- Note the restaurant name and date
- If it was a group dinner with more than 2 people, tell Claude who attended
- If tip was already added (auto-gratuity), flag it so Claude doesn't double-count

### Imperfect or partial receipts
- Faded thermal paper: photograph in bright light; if still unclear, manually type out any unreadable lines
- Torn or cut-off receipts: tell Claude what's missing so totals can be flagged as incomplete
- Email/digital receipts: screenshot or save as PDF and drop into `Receipts/`
- Receipts in another language: Claude can read and translate — just note the currency if not USD
