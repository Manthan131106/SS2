# EdVyro Cyber Security · Task 3: Security Log Investigation

Complete defensive investigation of synthetic multi-source authentication logs (`web`, `mobile`, `sso`) for the Vidyanta College Student Portal (`2026-11-15T18:30:20Z` to `2026-11-18T18:29:43Z` UTC / `2026-11-16 00:00:20` to `2026-11-18 23:59:43` IST).

## Deliverables

- **[`incident-report.pdf`](incident-report.pdf)** (`incident-report.docx`) — 4-page executive & technical incident report generated from the Task 3 template: executive summary, hourly login chart, detection rule summary, UTC + IST event timeline (`Evidence` / `Assumption` / `Unknown`), affected account action table (including why a password reset alone does not revoke persistent API tokens), ranked containment actions, and logging improvements.
- **[`notebooks/investigation-starter.ipynb`](notebooks/investigation-starter.ipynb)** & **[`normalised-events.csv`](normalised-events.csv)** (also in `notebooks/normalised-events.csv`) — Executed top-to-bottom Python analysis notebook producing normalised events, baseline metrics, detection rules (`BF-1`, `SP-1`, `SP-2`, `SA-1`, `UA-1`, `EX-1`), false-positive reconciliation against `data/change-calendar.csv` and `data/helpdesk-tickets.csv`, and an embedded hourly login volume chart.
- **[`investigation-workbook.xlsx`](investigation-workbook.xlsx)** — Completed spreadsheet route with filled `Maps`, extended `Events` (`time_utc` and `reason_std` across all 4,071 raw rows), `Rules`, `Timeline`, and `Accounts` tabs.
- **[`checklist.md`](checklist.md)** — Completed Task 3 quality and privacy verification checklist.

## Key Investigation Metrics & Findings

- **Normalisation:** `4,071` raw events (`web`: `2,291`, `mobile`: `1,624`, `sso`: `156`), `50` exact duplicate rows identified and removed, leaving `4,021` unique events with `0` unmapped actions, outcomes, or reasons. Reverse proxy `192.0.2.30`, ports, and brackets stripped; email domains removed and account IDs lowercased.
- **Baseline:** `2,590` login events (`1,994` success, `421` failure, `175` blocked = `23.01%` overall failure/blocked rate; `8.21%` excluding hosting & VPN attack sources, or `7.66%` excluding `svc-lms` rotation under `CHG-1150`). Exam rush on `17 Nov 09:00–10:59 IST` (`HD-3312`) reached `240` logins/hour (`15%` failure rate; campus NAT `192.0.2.10` filtered out as a false positive by the `>= 90%` spraying failure-rate threshold).
- **Detected Incidents:**
  - **`BF-1` Brute Force (`fac-214`, `HD-3301`):** `183` attempts (`20` failed, `163` blocked across 4 `account_lock` cycles, `0` successes) from `198.51.100.177` (`python-requests/2.32.3`). False positive `svc-lms` (`13` attempts from `192.0.2.5`) reconciled to `CHG-1150`.
  - **`SP-1`/`SP-2` Coordinated VPN Spray (`5` exit IPs `203.0.113.15`, `.23`, `.41`, `.58`, `.66`):** `239` logins targeting `238` accounts (`31` `unknown_account`, `235` failed/blocked = `98.3%` failure rate).
  - **`SA-1`/`UA-1`/`EX-1` Confirmed Compromises:**
    - `fac-227` (`203.0.113.58`): Exported `all-students-contact` (`1,478` rows) and created persistent API token `sync-tool`. Password reset (`adm-01`, `HD-3320`) did not revoke the token, enabling `15` `curl/8.11.1` API calls from `198.51.100.150` extracting `1,478` student records.
    - `stu-1188` (`203.0.113.23`, `HD-3307`): Logged in and updated account recovery phone (`profile_update field=phone`).
    - `stu-2207` (`203.0.113.41`): Silent compromise with no helpdesk ticket; requires forced session revocation, credential reset, and audit.
  - **Unconfirmed `UA-1`:** `stu-1366` iOS mobile session from outside-India IP `203.0.113.200` (`18` min after India web session `192.0.2.171`), with no failures or writes; flagged for out-of-band confirmation.
  - **Benign Reconciliations:** `adm-02` `1,478`-row export matched `CHG-1142`; `29`-minute quiet gap on `18 Nov` matched `CHG-1151`.

## Privacy & Scope Verification

All outputs use synthetic account IDs (`fac-214`, `fac-227`, `stu-1188`, `stu-2207`, `stu-1366`, `svc-lms`, `adm-01`, `adm-02`) and documentation-range IP addresses (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`). No real names, email addresses, passwords, tokens, or personal data appear in any file.

**Submission Repository:** https://github.com/Manthan131106/SS2
