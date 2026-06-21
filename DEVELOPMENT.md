# Development Guide

This repository contains a Jack Henry Symitar PowerOn script (`FINGOAL.EXTRACT`) that extracts transaction data from a Symitar core for transmission to FinGoal's enrichment and insights platform.

---

## Execution Order

PowerOn programs execute their sections in a strict order:

```mermaid
flowchart TD
    A["SETUP<br/>Open files, init enums, read FG.LAST, parse FG.TYPES, write CSV headers"] --> B["SELECT<br/>Filter: open accounts with at least one open share or loan"]
    B --> C["PRINT (per account)<br/>For each account: iterate shares → share txns, loans → loan txns"]
    C --> D["TOTAL<br/>Save last-run state to FG.LAST"]
```

1. **SETUP** — Opens output files (`FG.OUT`, `FG.ERROR`), initializes enum arrays, reads the last-run checkpoint from `FG.LAST`, parses type configuration from `FG.TYPES`, and writes CSV headers.
2. **SELECT** — Filters to only open accounts that have at least one open share (with `SHARECODE < 2`) or one open loan.
3. **PRINT** — Runs once per selected account. Iterates through each Share and Loan sub-record, categorizes them, then iterates their transactions collecting data since the last run.
4. **TOTAL** — Saves the new last-run date and sequence number to `FG.LAST`.

---

## Procedure Map

Every procedure, what it does, what globals it reads and writes, and who calls it:

| Procedure | Purpose | Key Globals Read | Key Globals Written | Called By |
|---|---|---|---|---|
| `GETLASTDATA` | Read `FG.LAST` to get checkpoint | `LASTNAME` | `LASTDATE`, `LASTSEQUENCE`, `ERR` | `SETUP` |
| `SAVELASTDATA` | Write new checkpoint to `FG.LAST` | `NEWTRANDATE`, `NEWSEQUENCE` | `FG.LAST` (file) | `TOTAL` |
| `GETTYPES` | Parse `FG.TYPES` config into `TYPES` array | `TYPESNAME`, `FLINE` | `TYPES()`, `TYPESDEFINED()`, `TYPESMAX` | `SETUP` |
| `CLEARTRANFIELDS` | Reset all transaction field globals between records | — | `ORIGDESCRIPTION()`, `TRANSACTIONID`, `SETTLEMENT`, `TRANDATE`, `AMOUNTNUM`, `STATUS` | `COLLECTSHARETRANSACTION`, `COLLECTLOANTRANSACTION` |
| `COLLECTSHARETRANSACTION` | Process one share transaction record — handle comment continuations, collect fields, output | `SHARE TRANSACTION:*`, `LASTDATE`, `LASTSEQUENCE` | `ORIGDESCRIPTION()`, `TRANDATE`, `TRANSACTIONID`, `SETTLEMENT`, `AMOUNTNUM`, `STATUS`, `NEWTRANDATE`, `NEWSEQUENCE` | `PRINT` (via `FOR EACH`) |
| `COLLECTLOANTRANSACTION` | Process one loan transaction record — same logic, inverted settlement | `LOAN TRANSACTION:*`, `LASTDATE`, `LASTSEQUENCE` | Same as above | `PRINT` (via `FOR EACH`) |
| `OUTPUTHEADERS` | Write the CSV header row to `FG.OUT` | — | `FG.OUT` (file) | `SETUP` |
| `OUTPUTDATA` | Write one CSV data row to `FG.OUT` | `UID`, `ACCOUNTID`, `TRANSACTIONID`, `ACCOUNTTYPE`, `SETTLEMENT`, `ORIGDESCRIPTION()`, `TRANDATE`, `AMOUNTNUM`, `STATUS` | `FG.OUT` (file) | `COLLECTSHARETRANSACTION`, `COLLECTLOANTRANSACTION` |
| `OUTPUTCSVFIELD` | Write one CSV field (with RFC 4180 quoting/escaping) | `CSVFIELD()`, `CSVFIELDLEN`, `CSVLASTFIELD` | `FG.OUT` (file) | `OUTPUTHEADERS`, `OUTPUTDATA` |
| `LOGERROR` | If `ERROR <> ""`, write to `FG.ERROR` and set `ERR = TRUE` | `ERROR`, `ERRCONTEXT` | `ERR`, `FG.ERROR` (file) | Many |
| `FATALPRINTERROR` | If `ERROR <> ""`, print to console and `TERMINATE` | `ERROR`, `ERRCONTEXT` | — (terminates) | `SETUP` |

---

## Critical Domain Gotchas

### Settlement Direction is Inverted for Loans vs Shares

> [!WARNING]
> For **Shares**, a positive `BALANCECHANGE` means money flowed IN → **credit**.  
> For **Loans**, a positive `BALANCECHANGE` means the balance increased (borrowing) → **debit**.  
> The settlement assignment is intentionally opposite between `COLLECTSHARETRANSACTION` and `COLLECTLOANTRANSACTION`. Do NOT "fix" this — it is correct.

| Record Type | `BALANCECHANGE >= $0.00` | `BALANCECHANGE < $0.00` |
|---|---|---|
| Share Transaction | `CREDIT` | `DEBIT` |
| Loan Transaction | `DEBIT` | `CREDIT` |

### Comment/Continuation Transaction Records

Symitar stores multi-line transaction descriptions as separate transaction records:

- **`COMMENTCODE = 1` + `REGECODE = 0`** → Stand-alone comment (not attached to a real transaction). These are **discarded**.
- **`COMMENTCODE = 1` + `REGECODE = 1`** → Continuation comment for the *previous* real transaction. The `COMMENT` field is appended to the `ORIGDESCRIPTION` array.
- **`COMMENTCODE = 0`** → A real transaction record. After collecting its data, a call to `OUTPUTDATA` flushes the accumulated description.

The `ORIGDESCRIPTION` array is printed in **reverse order** (see `OUTPUTDATA` lines 656-661) because continuation records arrive in reverse chronological order in the Symitar traversal.

### The `ACCOUNTTYPE = 0` Reset Between Sub-records

`ACCOUNTTYPE` is NOT explicitly reset between Share/Loan iterations. It is set by the cascading `IF` checks at the top of each `FOR EACH SHARE` / `FOR EACH LOAN` block. If no category matches, it remains `0` (UNKNOWN) and the sub-record's transactions are skipped.

---

## File I/O: Letter Files

The script reads from and writes to Symitar "Letter" files:

| File | Purpose | Mode |
|---|---|---|
| `FG.TYPES` | Configuration — type-to-category mapping | Read |
| `FG.LAST` | Checkpoint — last run date and sequence number | Read then Write |
| `FG.OUT` | Output — the CSV extract sent to FinGoal | Write |
| `FG.ERROR` | Error log | Write |

---

## External Dependencies

The script includes:
```poweron
#INCLUDE "RB.LISTEXPAND.DEF"
#INCLUDE "RB.LISTEXPAND.PRO"
```

These are **standard Symitar library files** provided by Jack Henry on every core installation. They provide:
- `LISTEXPANDBEGIN` — Reset procedure for the list parser
- `LISTEXPAND` — Parse a range-list string (e.g., `"1-5,10,20-30"`) into an array of booleans
- Variables prefixed `LE` (e.g., `LETEXTVAL`, `LEMAXINDEX`, `LELIST()`, `LEERRORFLAG`, `LEERRORTEXT`)

These files do **NOT** exist in this repository. Do NOT attempt to create or modify them.

---

## Known TODOs

The following intentional placeholders exist in the source:

| Location | Marker | Description |
|---|---|---|
| Line 500 | `[TODO: FILTER TRANSACTIONS]` | Placeholder for potential share transaction filtering logic (e.g., excluding internal transfers) |
| Line 566 | `[TODO: FILTER TRANSACTIONS]` | Same placeholder for loan transactions |

---

## CSV Serialization Details

The `OUTPUTCSVFIELD` procedure implements RFC 4180 CSV writing:

1. **Quoting:** Fields are ONLY quoted if they contain a comma (`,`), double quote (`"`), or newline (`\n`). Simple alphanumeric fields are written unquoted.
2. **Escaping:** Double quotes inside a field are escaped by doubling them (`""` per RFC 4180).
3. **Multi-part fields:** The `ORIGDESCRIPTION` may span multiple array elements (up to 10 × 40 chars). These are concatenated with a space separator into a single CSV field.
4. **Row termination:** `CSVLASTFIELD = TRUE` signals the last field in a row, which triggers `FILEWRITELINE` (with newline) instead of `FILEWRITE` + delimiter.

---

## Testing & Modifying

PowerOn cannot be executed locally without a Symitar core environment. When modifying:

1. Adhere strictly to PowerOn syntax rules — see `.cursorrules`.
2. Do NOT introduce variables outside the `DEFINE` block.
3. Be aware of Symitar's CHARACTER field length limits (default 132 chars, or as specified like `CHARACTER(40)`).
4. Test changes by deploying to a Symitar test environment via PC Transfer (see `README.md`).
5. Check `FG.ERROR` after each test run for any logged issues.
