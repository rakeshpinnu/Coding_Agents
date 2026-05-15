# Unicorn Name Generator — REFramework Conversion Summary

## 1. Source Process Overview

**Source project:** `C:\Users\HP\Documents\UiPath\UnicornNameGenerator`  
**Entry point:** `Main.xaml` (single linear workflow, no child XAML files)

### Business flow (end-to-end)

1. **Read input** — Open `CreateUnicornNameInput.xlsx` (Sheet1), read all rows into `dtValues` (columns: `Name`, `Month`, `Unicorn Name`).
2. **For each row** — Open Chrome at `https://www.rpasamples.com/unicornname`:
   - Type `Name` into the name field.
   - Select `Month` from the birthday month dropdown.
   - Click **Get Name**.
   - Read generated unicorn name from the label.
   - Store result in the current row’s `Unicorn Name` column (in memory).
3. **Write output** — Re-open the same Excel file and write each row’s `Unicorn Name` to column **C** starting at **C2** (`WriteCellX` with `AutoIncrementRow`).

### Integrations and assets

| Type | Detail |
|------|--------|
| Application | Google Chrome — RPA Samples “Find Unicorn Name” page |
| Data | Excel file (hardcoded path in source) |
| Orchestrator queue | Not used in source |
| Credentials / assets | None |
| APIs / DB | None |

### Dependencies (source `project.json`)

- `UiPath.Excel.Activities` [3.5.1]
- `UiPath.System.Activities` [26.4.0-preview]
- `UiPath.UIAutomation.Activities` [25.10.31]

### Object Repository

UI elements captured under `.objects\JZpa\...` (name field, month dropdown, Get Name button, unicorn name label, browser screen).

---

## 2. Source Workflow Mapping

| Source (linear) | REFramework target | Purpose |
|-----------------|-------------------|---------|
| `Main.xaml` — Read Range | `Framework\InitAllApplications.xaml` | Read Excel → enqueue items |
| `Main.xaml` — For Each Row (UI) | `Framework\ProcessUnicornName.xaml` | One transaction: web + get name |
| `Main.xaml` — For Each Row (Write Cell) | `Framework\ProcessUnicornName.xaml` | Write unicorn name to Excel per item |
| N/A | `Framework\GetTransactionData.xaml` | `GetQueueItem` from configured queue |
| N/A | `Framework\SetTransactionStatus.xaml` | Standard success / BRE / system exception handling |
| N/A | `Main.xaml` (state machine) | REFramework lifecycle |
| `InitAllSettings.xaml` | Unchanged | Load `Config.xlsx` + assets |
| `CloseAllApplications.xaml` | Template (logging only) | End-of-run cleanup hook |

---

## 3. REFramework Implementation Summary

| Phase | Workflow | Implementation |
|-------|----------|----------------|
| Init settings | `InitAllSettings.xaml` | Default — loads `Data\Config.xlsx` |
| Init apps | `InitAllApplications.xaml` | Reads input Excel; adds one queue item per data row |
| Get transaction | `GetTransactionData.xaml` | `GetQueueItem` using `Config("OrchestratorQueueName")` and `Config("OrchestratorQueueFolder")` |
| Process | `Process.xaml` | Invokes `ProcessUnicornName.xaml` |
| Set status | `SetTransactionStatus.xaml` | Default REFramework (screenshots on system exception) |
| Close apps | `CloseAllApplications.xaml` | Default trace logging |

**New workflow:** `Framework\ProcessUnicornName.xaml` — contains the original UI and Excel write logic for a single queue item.

---

## 4. Queue Design (`UnicornNameGeneratorQueue`)

**Queue name (Config):** `UnicornNameGeneratorQueue` — must match Orchestrator queue name.

**One queue item = one input row** (non-empty `Name`).

### SpecificContent schema

| Field | Type | Description |
|-------|------|-------------|
| `Name` | String | Person name from Excel |
| `Month` | String | Birthday month (e.g. January) |
| `RowIndex` | Integer | 0-based data row index (maps to Excel output row) |

### Reference

`{Name}-{Month}` (e.g. `Alice-January`) — used as `TransactionItem.Reference` and `out_TransactionID`.

### Output row mapping

Excel cell: `{OutputExcelColumn}{OutputExcelStartRow + RowIndex}`  
Default: column **C**, start row **2** → first item writes **C2**, second **C3**, etc. (same as source `AutoIncrementRow` from C2).

### Retry

- Orchestrator queue retry policy (configure on queue in Orchestrator).
- REFramework `MaxRetryNumber` = **0** (queue-driven retries only).
- `RetryNumberGetTransactionItem` / `RetryNumberSetTransactionStatus` = **2** (template defaults).

---

## 5. Dependencies Added/Changed

| Package | Source | REFramework target |
|---------|--------|-------------------|
| `UiPath.Excel.Activities` | 3.5.1 | 3.5.1 |
| `UiPath.System.Activities` | 26.4.0-preview | 26.4.0-preview |
| `UiPath.UIAutomation.Activities` | 25.10.31 | **26.4.1-preview** (template) |
| `UiPath.Testing.Activities` | — | 25.10.2 (template test cases) |

No additional NuGet packages were required beyond the REFramework template.

---

## 6. Configuration Changes (`Data\Config.xlsx`)

### Settings sheet (updated / added)

| Name | Value | Notes |
|------|-------|-------|
| `OrchestratorQueueName` | `UnicornNameGeneratorQueue` | **Updated** |
| `OrchestratorQueueFolder` | *(empty)* | Modern folder path if not using classic |
| `InputExcelPath` | `C:\Users\HP\Downloads\CreateUnicornNameInput.xlsx` | **Added** — adjust per environment |
| `InputExcelSheet` | `Sheet1` | **Added** |
| `OutputExcelColumn` | `C` | **Added** |
| `OutputExcelStartRow` | `2` | **Added** |
| `UnicornNameUrl` | `https://www.rpasamples.com/unicornname` | **Added** |

### Constants sheet

Unchanged (REFramework defaults: `MaxRetryNumber`, logging messages, screenshot folder, etc.).

---

## 7. Exception Handling Strategy

| Exception type | When | REFramework behavior |
|----------------|------|---------------------|
| **BusinessRuleException** | Empty `Name` or `Month` in queue item | Thrown in `ProcessUnicornName.xaml` → **Failed** (Business) via `SetTransactionStatus` |
| **System.Exception** | UI timeout, Excel failure, browser crash | Caught in `Main.xaml` → screenshot (`TakeScreenshot.xaml`) → **Failed** (Application); queue retry per Orchestrator |
| **Init failure** | Excel/queue load errors | `SystemException` in Initialization → End Process |

Standard REFramework states: Init → Get Transaction → Process → Set Status (loop) → End Process.

---

## 8. Logging Strategy

| Level | Location | Message examples |
|-------|----------|------------------|
| **Info** | `InitAllApplications` | Queue load start/complete, item count |
| **Info** | `Process` / `ProcessUnicornName` | Transaction start, unicorn name + cell written |
| **Info** | `GetTransactionData` | Get transaction item (template) |
| **Warn** | `GetTransactionData` | Retry on get-item failure |
| **Trace** | Init/Close templates | Opening/closing applications |
| **Error** | `SetTransactionStatus` | Via REFramework on failures |

Log fields `out_TransactionID`, `out_TransactionField1` (Name), `out_TransactionField2` (Month) populated in `GetTransactionData.xaml`.

---

## 9. Manual Steps Required After Conversion

### Queue creation

1. In Orchestrator, create queue **`UnicornNameGeneratorQueue`** (exact name).
2. Add queue fields: **Name** (String), **Month** (String), **RowIndex** (Number) — or let items define schema on first add.
3. Set retry policy as needed (e.g. 1–2 retries for application exceptions).

### Config and data

1. Update `Data\Config.xlsx` → `InputExcelPath` for each environment (Dev/Test/Prod).
2. Ensure input Excel has columns **Name**, **Month** on **Sheet1** (header row).
3. Confirm `OrchestratorQueueFolder` if using folder-based queues.

### Robot / Orchestrator

1. Publish project from Studio.
2. Connect robot to Orchestrator (required for queue activities).
3. Run process from Orchestrator or Studio with robot connected.

### Credentials / assets

None required for this process (no assets in source).

### Testing steps

1. Clear or use empty `UnicornNameGeneratorQueue`.
2. Place test input file at configured path.
3. Run process — verify Init adds N items to queue.
4. Verify each transaction: Chrome automation, Excel column C updated.
5. Confirm queue items → **Successful**; failed rows → **Failed** with reason.
6. Compare Excel output to original linear run.

---

## 10. Validation Checklist

- [ ] `Data\Config.xlsx` — `OrchestratorQueueName` = `UnicornNameGeneratorQueue`
- [ ] Queue exists in Orchestrator with matching name
- [ ] Input Excel path exists and has `Name`, `Month` columns
- [ ] Chrome available on robot machine
- [ ] Object Repository present under `.objects` (copied from source)
- [ ] Init adds one queue item per non-empty Name row
- [ ] `GetTransactionData` returns Nothing when queue empty (process ends)
- [ ] Each transaction writes correct cell in column C
- [ ] Business validation fails empty Name/Month with BusinessRuleException
- [ ] System UI errors capture screenshot in `Exceptions_Screenshots`
- [ ] Source project **not** modified (`UnicornNameGenerator` unchanged)

---

## 11. Known Assumptions / Limitations

1. **Source path** — Input file path defaults to the same location as the original linear project (`Downloads\CreateUnicornNameInput.xlsx`).
2. **Queue load every run** — `InitAllApplications` enqueues all rows on each process start; duplicate runs add duplicate items unless the queue is cleared or deduplication is handled in Orchestrator.
3. **Month values** — Must match dropdown options (January–December) as in the source; invalid months may cause UI exceptions (system), not business rules.
4. **Excel concurrent access** — Each transaction opens Excel to write one cell; parallel robots on the same file are not supported.
5. **Browser** — Chrome required; URL and selectors from RPA Samples site (site changes may break automation).
6. **CLI validation** — `uip rpa validate` was not available in this environment; open project in Studio and run **Validate File** / **Build** before publish.
7. **Object Repository** — Copied from source; re-indicate in Studio if selectors fail after UI changes.
8. **User note** — Instructions referenced `LinearProcess` as do-not-modify path; actual source analyzed was `UnicornNameGenerator`.

---

*Conversion applied to:* `c:\Users\HP\Documents\UiPath\UnicornNameGenratorConvertedtoReframework`  
*Source analyzed (read-only):* `C:\Users\HP\Documents\UiPath\UnicornNameGenerator`
