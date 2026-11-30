# Build Log

Newest entries at the top. Each entry records what was built or run, where, and the result.

## 11/29/2026 (night) - Release v1.1.0: single sign-on on PRD; SSO setup guide

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Release **v1.1.0** published ("Microsoft Entra ID sign-in") and approved for PRD. | GitHub, Deploy to PRD run #19 | Check and deploy passed; 2 min 17 s. |
| 2 | Sign-in test on PRD: the application went to Microsoft with the PRD client ID; signed in as the work user. | PRD, application 300 | Home page opened as the work user. |
| 3 | `docs/DLA_SSO_SETUP_GUIDE.md`: how single sign-on was set up (Microsoft side, APEX side, testing, another environment, troubleshooting, secret renewal). 30 screenshots in `docs/images/sso-guide/`, with the e-mail address, directory name, database addresses and Azure IDs blurred. README links to it. | repository | Written. |

## 11/29/2026 - Microsoft Entra ID single sign-on (DEV, PRD prepared)

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Microsoft Entra ID directory (Entra ID Free, through an Azure pay-as-you-go account; no charges for Entra ID Free). Work user created for sign-in tests. | Azure portal | Directory ready. |
| 2 | App registration **Document Loading Agent DEV**: single tenant, Web redirect URI `https://<DEV host>/ords/apex_authentication.callback`, client secret. | Azure portal, App registrations | Created. |
| 3 | Web credential **Entra ID DLA DEV**, static ID `entra-id-dla`, Basic Authentication (client ID and secret, stored encrypted), valid for `https://login.microsoftonline.com/`. The static ID is the same in every workspace, so the imported application finds each workspace's own credential. | DEV, Workspace Utilities > Web Credentials | Created. |
| 4 | Authentication scheme **Microsoft Entra ID**: Social Sign-In, OpenID Connect provider, tenant discovery URL, scope `profile email`, user name `#preferred_username#`. Made the current scheme. Oracle APEX Accounts kept as a fallback scheme. | DEV, application 300, Shared Components > Authentication Schemes | Sign-in with the work user, consent, Home page; sign-out and sign-in again; sign-in again after the static ID rename. All passed. |
| 5 | App registration **Document Loading Agent PRD** (PRD redirect URI, its own client secret) and web credential **Entra ID DLA PRD** with the same static ID `entra-id-dla`, created before the release so the import uses it. | Azure portal; PRD, Workspace Utilities > Web Credentials | Created. |
| 6 | Application 300 exported to `apex/f300.sql`. The export carries the credential's name, static ID and URL only, no client ID or secret. Search of all tracked files for both database host names. | repository | Exported; 0 hits. |

## 11/25/2026 (late afternoon) - CI/CD Pipeline Setup Guide

| Step | What | Where | Result |
|---|---|---|---|
| 1 | `docs/DLA_CICD_PIPELINE_SETUP_GUIDE.md`: how the CI/CD pipeline was built (the pieces, checking the target database, wallet and secrets, the PRD environment, changelog.xml and the ledger, deploy.yml part by part, build-relay.yml, runs 1 to 9 and what they taught, a checklist for another project). Three more screenshots in `docs/images/` (secret names, PRD environment rules, deploy.yml triggers); none shows a secret value or a database address. README links to it. | repository | Written. |

## 11/25/2026 (late afternoon) - CI/CD Pipeline Developer Guide, README brought up to date

| Step | What | Where | Result |
|---|---|---|---|
| 1 | `docs/DLA_CICD_PIPELINE_DEVELOPER_GUIDE.md`: day-to-day use of the CI/CD pipeline (where things go, a database change, an APEX change, commit and push, the check, a release, approval, confirming on PRD, reading a failed run with runs 6 to 8, rollback). Nine screenshots in `docs/images/` (GitHub Actions, runs 15, 16 and 8, Releases, New release form, Compare Models on PRD); none shows a database address. | repository | Written. |
| 2 | `README.md`: "Design limits" (19c / APEX 24.2) replaced by "Built on" (26ai, APEX 26.1); status shows release v1.0.0 and phase 6; demo notes Tallulah Inactive; link to the developer guide. | repository | Written. |

## 11/25/2026 (afternoon) - DEV leftovers removed from GitHub

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Repository secrets DEV_DB_PASSWORD, DEV_DB_USER and DEV_WALLET_BASE64 deleted. Unused since the pipeline moved to PRD on 11/24 (deploy.yml references only PRD_ secrets and environment PRD). | GitHub, Settings > Secrets and variables > Actions | Left: PRD_DB_PASSWORD, PRD_DB_USER, PRD_WALLET_BASE64. |
| 2 | GitHub environment DEV deleted (its approval rule only). The DEV database is not affected. | GitHub, Settings > Environments | Left: PRD, 1 protection rule. |
| 3 | Demo rehearsal on PRD dropped: every page was run on PRD this week and the recorded demo video stands in for it. | - | Remaining-work list: all required items closed. |

## 11/25/2026 (afternoon) - Address out of the setup script, cleanup script, demo script for PRD

| Step | What | Where | Result |
|---|---|---|---|
| 1 | `relay/service/Setup-DLA-Relay.ps1` line 173: the example database address shown by the setup prompt was the real PRD address; replaced with a made-up one of the same shape. The installed relay service is not affected (the line only prints text during setup). The address remains in the history of commit d0b4b35 and later; not rewritten (rewriting would replace release v1.0.0, and GitHub keeps old commits reachable by id). | repository | Search of all tracked files for both database host names: 0 hits. |
| 2 | `db/utilities/DLA_99_DROP_ALL.sql`: also drops the Liquibase ledger tables DATABASECHANGELOG, DATABASECHANGELOGLOCK and DATABASECHANGELOG_ACTIONS, after a read-only check (new Block 0) that every ledger row is a DLA changeSet (id dla-...); otherwise it stops with ORA-20031 before dropping anything. Check 1 now lists the ledger tables too. Without this, a reinstall after a clean start would find a ledger saying every script had run, and the pipeline would install nothing. | repository | Not run (destructive; for a clean start only). |
| 3 | `db/utilities/DLA_15_RESET_DEMO_DATA.sql`: allowed on PRD by hand (demo data only, fictional invoices); the "still reading" message no longer mentions a PowerShell window. | repository | Header and message only. |
| 4 | `docs/DLA_DEMO_SCRIPT.md` updated for PRD: reset on PRD; set Tallulah Inactive on the Vendors page (added on PRD today, so GAS_06 would otherwise load); relay checked as the Windows service instead of started by hand; WATCH_MODEL already set by the pipeline; Upload and Compare fill in by themselves (no Refresh); close mentions release-only deploys. | repository | Written. Demo not yet rehearsed. |

## 11/25/2026 (midday) - Review page and Compare Models tested on PRD

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Review Invoices, GAS2_05 (Chattahoochee CMR-11063, printed total 3,239.60, lines 3,039.60): Total changed to 3039.60, Save and check again, Approve and load. | PRD, application 300 | No problems after the correction; loaded. |
| 2 | Review Invoices, GAS2_06 (Tallulah TCP-5588, unknown vendor): Add "Tallulah..." to vendors (adds the vendor and runs the checks again), Approve and load. | PRD, application 300 | Vendor added; no problems; loaded. Review list empty; set 2 now 6 of 6 loaded. First use of the Review page on PRD. |
| 3 | Compare Models, GAS2_03_clean_pinecrest_odorant.pdf (document 9), Read with both models. First OCI Generative AI read on PRD (settings from DLA_13 by the pipeline, web credential credentials_for_ocigenai_1). | PRD, application 300 | Both Read OK. Local model qwen2.5vl:7b 12.3 s (first read of the day), OCI google.gemini-2.5-flash 6.5 s. All 9 compared fields Same; 3 lines each, identical. |

## 11/25/2026 (morning) - First release: v1.0.0 to PRD

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Release v1.0.0 created on the Releases page: new tag `v1.0.0` on `main`, title "v1.0.0 — Document Loading Agent", release notes listing the application, the DLA_* objects, the two readers, the relay service and the checks. Published. | GitHub | First release of the repository. |
| 2 | Run 15, started by the event "Release v1.0.0 published", waited for approval on environment PRD and was approved. | GitHub Actions | Deploy to PRD completed successfully in 2 min 19 s. Proves that the deploy job runs only from a published release, as changed in run 14. |

## 11/24/2026 (night) - Relay as a Windows service

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Pattern taken from the Stick-IT relay kit: WinSW 2.12.0 wrapper (same file, SHA-256 05b82d46...a0da), a double-click setup that asks for administrator rights, one service per environment, settings readable by SYSTEM and Administrators only, restart on failure, rolling logs. | - | - |
| 2 | `relay/dla-relay.js` 1.3.0: when built as DLA-Relay.exe, reads `dla-relay-settings.json` from the .exe's folder. Nothing else changed. | repository | Test build with pkg 6.26.0: DLA-Relay.exe, 57,675,298 bytes. |
| 3 | `relay/service/`: `Setup-DLA-Relay.cmd`, `Setup-DLA-Relay.ps1` (asks DEV or PRD, the database address and the token; checks the token against the documents endpoint, which answers 400 for a right token and 401 for a wrong one and stores nothing; finds pdftoppm for the installing user and writes its path, because SYSTEM cannot find it; warns if Ollama is not answering; installs to `C:\Program Files\DLA Relay PRD`; `/uninstall` removes one), `DLA-Relay-Service.xml` (template). | repository | PowerShell parser: no errors. |
| 4 | `.github/workflows/build-relay.yml` (new): on a push that changes `relay/`, or by hand, builds DLA-Relay.exe, adds the checked wrapper and the setup files, and publishes them as the download DLA-Relay-Setup. No secret, no approval, no database. `deploy.yml`: pushes that change only `relay/` or `build-relay.yml` no longer start the database pipeline. `.gitignore`: built kit and .exe files. README: "The relay as a Windows service". | repository | Committed. |
| 5 | Build relay, run 1 (built on ubuntu-latest), kit downloaded, setup run on the PC. | GitHub Actions + PC | Setup checks passed (token accepted, pdftoppm found, Ollama answering) and the service installed, but it stopped at once: DLA-Relay.exe failed with "V8 rejected the bytecode cache" (bytecode made on Linux does not load on Windows). WinSW restarted it every 30 s. |
| 6 | `build-relay.yml`: built on windows-latest (as the Stick-IT relay is) with `--no-bytecode --public-packages "*" --public`. Same settings first proven on a Linux build: banner shown, settings read from the program's own folder. | repository | Committed. |
| 7 | Build relay, run 2; old kit deleted from Downloads; new kit downloaded; setup run again. | GitHub Actions + PC | Setup removed the broken service and installed DLA Invoice Relay PRD: Running, relay 1.3.0, settings from `C:\Program Files\DLA Relay PRD`, Database PRD, Token set, Watch C:\DLA\inbox, pdftoppm found. |
| 8 | Six PDFs from `samples\invoices-gas-set2` copied into `C:\DLA\inbox`, no relay window open. | PRD + relay service | 4 Loaded (GAS2_01 to 04), 2 Needs review (GAS2_05 wrong total, GAS2_06 unknown vendor), 6 to 8 s each. |
| 9 | Run 12 (build log only) went through approval and re-imported the same application. `deploy.yml`: CHANGELOG.md, README.md, docs/ and samples/ added to paths-ignore, so a push that changes only documents does not start the database pipeline. | repository | Committed. |
| 10 | Every push to main still asked to deploy to production (run 13, a pipeline-only change, waited for approval with nothing to deploy). `deploy.yml`: a push to main now runs only the check job; the deploy job runs only for a published GitHub release (`on: release: published`, `if: github.event_name == 'release'`). README pipeline section updated. | repository | Committed. |

## 11/24/2026 (evening) - Pipeline target moved from DEV to PRD

| Step | What | Where | Result |
|---|---|---|---|
| 1 | `db/utilities/DLA_20_PRD_CHECK.sql` (read-only) run on PRD as WKSP_WKSPPRDWORKSPACE. | PRD, SQL Developer | APEX 26.1.6; workspace PRD_WORKSPACE; no DLA objects, no Liquibase ledger; PKG_IMAGINARY_SPEC_READ VALID; ORDS enabled, path prd_workspace; credential credentials_for_ocigenai_1 present; applications 106, 200, 201 (300 free). |
| 2 | `.github/workflows/deploy.yml`: secrets PRD_WALLET_BASE64 / PRD_DB_USER / PRD_DB_PASSWORD; environment `PRD`; first-run changelog-sync removed (PRD starts empty, every script runs); `APEX_WORKSPACE` passed to `apex_import.sql` and `verify.sql` as `&apex_workspace`. README environment table and pipeline section updated. | repository | Committed. |
| 3 | Three repository secrets created: `PRD_WALLET_BASE64`, `PRD_DB_USER`, `PRD_DB_PASSWORD`. GitHub environment `PRD` created, required reviewer garyhapex. | GitHub | Saved. |
| 4 | Run 6: first deploy to PRD, approved. | GitHub Actions | Failed in verify: DLA_PKG body INVALID, ledger 3 of 12 (DLA_01, 08, 17 only). Liquibase stopped at DLA_02: its body calls DLA_RELAY_PKG, which did not exist yet, so the test at the end of the script raised. The Liquibase step still returned success; the APEX import ran; verify caught it. |
| 5 | Specs before bodies. `DLA_02_PACKAGE.sql` split into `DLA_02_PACKAGE_SPEC.sql` and `DLA_02_PACKAGE_BODY.sql`; the spec of DLA_RELAY_PKG split out of `DLA_04_RELAY_DATABASE.sql` into `DLA_04_RELAY_SPEC.sql`. `changelog.xml` order: 01, 08, 17, 02 spec, 04 spec, 02 body, 04 (token, relay body, ORDS), 03, 10, 11, 13, 16, 18, 19 (14 changeSets). `deploy.yml`: the Liquibase step now fails when the ledger row count is short of the changeSet count. Script headers: "do NOT run on PRD" replaced by "DEV by hand; PRD by the pipeline". README install order renumbered to match. | repository | Committed. |
| 6 | Run 7: second deploy to PRD, approved. | GitHub Actions | Failed in the Liquibase step, as designed (ledger 3 of 14): Liquibase refused to run because the checksum of `DLA_01_CREATE_TABLES.sql` had changed (its header line was edited in step 5). Proves the checksum covers the file contents, so `runOnChange` reruns an edited script; DLA_01 is run-once and must never be edited. |
| 7 | `DLA_01_CREATE_TABLES.sql` put back exactly as it was (header line included). | repository | Committed. |
| 8 | Run 8: third deploy to PRD, approved. | GitHub Actions | All 14 changeSets ran (ledger 14 of 14; DLA_08 and DLA_17 show RERAN after their header edits, proving runOnChange). Verify failed: DLA_PKG body INVALID, because DLA_19 added columns to DLA_VENDORS after the package was compiled. |
| 9 | `db/deploy/recompile.sql` (new): recompiles every INVALID object whose name starts with DLA. New pipeline step between the Liquibase update and the application import. | repository | Committed. |
| 10 | Run 9: fourth deploy to PRD, approved. | GitHub Actions | Passed in 45 s. Liquibase: nothing new (ledger 14 of 14). Recompile: 0 objects (DLA_PKG had already recompiled itself on first use after run 8, when the automation called it). Application 300 imported into PRD_WORKSPACE; automation Active; verify OK, 0 invalid DLA objects. |
| 11 | PRD application checked by hand: login page, Vendors (9: 5 from DLA_01, 4 from DLA_10; Tallulah left out on purpose as the unknown-vendor case), Upload Invoice empty. | PRD, app | As expected. |
| 12 | Relay pointed at PRD: `relay\dla-relay-settings.json` (not in Git) `ords_base_url` changed to the PRD host, `relay_token` replaced with PRD's own RELAY_TOKEN (generated by DLA_04 in run 8). Relay restarted. | PC | Banner: Database PRD, Token set (64 characters). |
| 13 | Six PDFs from `samples\invoices-gas` copied into `C:\DLA\inbox` with Upload Invoice open on PRD. First attempt: nothing arrived because the relay window had been closed (the relay runs only while its window is open); relay restarted. | PRD + relay | 2 Loaded, 4 Needs review, same as DEV. First read 63 s (model loading), then about 9 s each. |
| 14 | Open item: the relay runs in a PowerShell window, so closing the window stops it. Next: install it as a Windows service. | - | Done the same night (Windows service entry above). |

## 11/24/2026 - CI/CD pipeline (GitHub Actions, approval, Liquibase, APEX import)

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Three repository secrets created: `DEV_WALLET_BASE64` (DEV wallet zip as base64), `DEV_DB_USER`, `DEV_DB_PASSWORD`. | GitHub, Settings → Secrets and variables → Actions | Saved. |
| 2 | `.github/workflows/deploy.yml`: job "3. Check scripts and connection" (header block in every db script; SQLcl installed with `gvenzl/setup-oracle-sqlcl@v1`; log in to DEV with the wallet) and job "5. Deploy to DEV and verify" (needs the check, targets environment `DEV`). `db/deploy/release.sql` (first release: DLA_02) and `db/deploy/verify.sql` (0 invalid DLA objects). | repository | Committed. |
| 3 | GitHub environment `DEV` created; required reviewer garyhapex; prevent self-review off. | GitHub, Settings → Environments | Saved. |
| 4 | Run 1: pushed, check passed (1 min 14 s), approved, deploy ran release.sql and verify. | GitHub Actions | Passed. DLA_PKG compiled, no errors, VALID; 0 invalid DLA objects. |
| 5 | `db/deploy/apex_import.sql`: imports application 300 into DEV_WORKSPACE from `apex/f300.sql`, then re-enables automation `read-waiting-documents` (APEX disables automations on import). New pipeline step runs it after the database scripts. `verify.sql` also checks application 300 exists and the automation is ACTIVE. Application exported (11/24 17:44). | repository | Committed. |
| 6 | Run 2: approved and deployed. | GitHub Actions | Passed in 40 s. Import "COMPATIBLE", application 300 recreated; automation Active, last execution about a minute after the deploy (checked in Shared Components → Automations). |
| 7 | `db/deploy/changelog.xml`: Liquibase list of the 12 install scripts in install order, each run through SQLcl (`runOracleScript`, source FILE); every script except DLA_01 has `runOnChange`. The release step in `deploy.yml` replaced by a Liquibase update; when the ledger table does not exist yet, `lb changelog-sync` first records the scripts as already run. `verify.sql`: ledger must hold one row per changeSet. `release.sql` removed. | repository | Committed. |
| 8 | Run 3: approved and deployed. | GitHub Actions | Passed in 1 min 26 s. Ledger created; changelog-sync recorded 12; update: Run 0, Previously run 12, Total 12. Application import and verify passed (ledger 12 of 12). |

## 11/23/2026 - Repository published

| Step | What | Where | Result |
|---|---|---|---|
| 1 | `CHANGELOG.md` rewritten as a plain build log; `README.md` rewritten (all scripts in install order, pages, relay setup). | repository | Committed. |
| 2 | Python 3.14.10, Git for Windows 2.56.1 (winget) and git-filter-repo 2.47.0 (pip) installed. | PC | Installed. |
| 3 | Git history rewritten with git-filter-repo: `docs/DLA_SESSION_HANDOFF.md` and `samples/invoices-gas/GAS_04_missing_date_kennesaw_ridge_locating.pdf` removed from every commit; pushed with `--force`. | PC and GitHub | 33 commits; neither file in any commit. |
| 4 | Repository visibility changed to public. | GitHub, Settings | Public. |

## 11/22/2026 - Repository moved out of OneDrive; two old test scripts removed

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Found 87 of 273 Git history files unreadable in the OneDrive copy (`C:\Users\garyh\OneDrive\Documents\GitHub\document-loading-agent`). Cause: a Git repository inside OneDrive. | old folder | Old folder left untouched until the new one was verified. |
| 2 | Cloned the repository fresh with GitHub Desktop to `C:\Users\garyh\GitHub\document-loading-agent`. | new folder | 56 files, Git integrity check clean, in step with origin/main. |
| 3 | Searched the full history for `relay/dla-relay-settings.json`. | new folder | Never committed. The relay token has never been on GitHub. |
| 4 | Copied `relay\dla-relay-settings.json` (243 bytes) from the old folder to the new one. Ignored by Git. | new folder | Identical to the old copy. |
| 5 | Deleted `db\relay\DLA_05_QUEUE_SAMPLE_INVOICE.sql` and `db\relay\DLA_07_STAGE_LATEST_EXTRACTION.sql` (one-time 11/19 tests, replaced by the upload page and DLA_PKG). | new folder | `db\relay` holds DLA_04, DLA_06, DLA_09. |
| 6 | Checked all 18 sample PDFs with qpdf before deleting the old folder: 12 were damaged in the new clone (Git treated them as text and added Windows line endings). GitHub's stored copies were fine. Added `*.pdf binary` and `*.png binary` to `.gitattributes`, restored the PDFs from Git. | new folder | 18 of 18 PDFs pass qpdf. |
| 7 | The other five repositories in `C:\Users\garyh\GitHub` were moved out of OneDrive the same way. | all repos | Nothing lost. Old OneDrive copies deleted. |
| 8 | Relay stopped and restarted from `C:\Users\garyh\GitHub\document-loading-agent`. | PC | Banner OK: settings, converter, Watch, token, DEV database. |

## 11/21/2026 (evening, 5:55 PM) - Read time bar on Upload Invoice; relay 1.2.1 and 1.2.2; sample set 2

| Step | What | Where | Result |
|---|---|---|---|
| 1 | The seconds counting up while a model reads never matched the final number. Decision: a sliding bar inside the row while reading, the seconds only when done. | design | Approved from a mockup. |
| 2 | Page 0, region "Status badge colours": CSS `.dla-bar` (grey track, orange slider, `dla-bar-move` 1.4 s) added above the "Live regions refresh quietly" line. | DEV, Page Designer | Saved. |
| 3 | Page 2, report "Documents": SECONDS now returns the bar HTML while RUNNING, nothing while PENDING, `ROUND(elapsed_ms/1000) || ' s'` once done; column heading "Read time", Escape Special Characters N. Page JavaScript: the 1-second `setInterval` count-up removed. Query 3,839 characters (under the ~4,000 save limit). | DEV, Page Designer | Saved, no errors. Finished rows show 6 s, 8 s, 13 s. |
| 4 | A new row sits PENDING for up to 5 s (relay poll) plus up to 3 s (page poll) before the read is RUNNING, so the bar appeared late. Page 2 query: PENDING now returns the empty `dla-bar` track (still grey), the orange slider only while reading. First save was rejected (builder session had ended); builder reopened, change redone and saved (7:15 PM). | DEV, Page Designer | Saved, no errors. |
| 5 | Second run (7:16 PM, 6 to 13 s each): the grey track sat with no slider between invoices. Cause: the relay's `setInterval` asks for work every 5 s even right after finishing a job, plus up to 3 s page poll. `relay\dla-relay.js` 1.2.1: after a job it asks again after 250 ms (`hadWork` flag, `ASK_AGAIN_AFTER_WORK_MS`); the 5-second wait stays for idle. | relay | Syntax checked with `node --check`. |
| 6 | Relay 1.2.1 restarted; reset; six PDFs dropped again (7:22 PM). | DEV + relay | 3 to 6 s per invoice (model warm, no idle gap); slider moves row to row; counts and timing accurate. |
| 7 | Exported and committed ("Read time bar on Upload Invoice; relay 1.2.1 no idle gap"). | GitHub | Pushed. |
| 8 | New sample set with only 2 of 6 stopping. New folder `samples\invoices-gas-set2\` with six PDFs (GAS2_01 to GAS2_06): four clean (Magnolia, Chattahoochee, Pinecrest, Oconee Ridge), GAS2_05 wrong total (Chattahoochee CMR-11063, 3,239.60 printed vs 3,039.60 real), GAS2_06 unknown vendor (Tallulah TCP-5588). Same look as set 1; made by `samples\make_gas_set2_invoices.py` (reportlab), kept in the repository. | samples | 7 files written, 2,514 to 2,626 bytes each. Run at 7:33 PM: 4 Loaded, 2 Needs review, 6 to 7 s each. |
| 9 | Speed check: 6 to 7 s vs 3 to 6 s is run-to-run variation; the real loss is the 12 to 13 s first read after 5 idle minutes (Ollama's default keep_alive). `relay\dla-relay.js` 1.2.2: every read sends `keep_alive: '24h'` (`OLLAMA_KEEP_ALIVE` constant). Relay restarted. `ollama ps`: qwen2.5vl:7b, 5.4 GB, 100% GPU, UNTIL 53 seconds (before) → 24 hours from now (after a 1.2.2 read). | relay | Reset; set 2 run at 7:41 PM: first 12 s (model had already unloaded at 7:39), then 8, 6, 6, 6, 6 s; 4 Loaded, 2 Needs review. 6 s is the card's steady speed. |

## 11/21/2026 (evening, 5:40 PM) - Fresh data; page 5 fix after a reset

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Reset (DLA_15) run. | DEV | 6 documents, 8 reads, 2 invoices, 51 audit rows removed; vendors 10, settings 12 kept. |
| 2 | The six new sample PDFs copied into `C:\DLA\inbox` with Upload Invoice on screen. | DEV + relay | 2 Loaded, 4 Needs review, 6 to 12 s each, local model. Page filled by itself. |
| 3 | Page 5 showed "ORA-01403: no data found" after the reset: P5_INVOICE_ID still held an invoice the reset deleted. New Before Header process "Forget an invoice that no longer exists" clears the item when the invoice is gone. | DEV, Page Designer | Checked: page 5 shows the list (2 loaded invoices). |

## 11/21/2026 (evening, 5:20 PM) - Vendors page: Status drop-down, who columns, Oconee Ridge rename

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Column must say "Status" with "Active"/"Inactive" in a drop-down, not On/Off with a switch. ACTIVE_YN column on page 6 changed to a select list, static values Active;Y, Inactive;N, no null, heading Status. | DEV, Page Designer | Done; shows Active/Inactive. |
| 2 | Tallulah switched to inactive on the Vendors page, so GAS_06 shows the unknown-vendor case again. | DEV, app | Saved. |
| 3 | `DLA_18_RENAME_SAMPLE_VENDOR.sql` run. | DEV | 1 row updated: vendor 24 is now Oconee Ridge Utility Locating LLC. |
| 4 | Rows added from the app showed Added by = ORDS_PLSQL_GATEWAY. `db\data\DLA_19_VENDOR_WHO_COLUMNS.sql`: adds LAST_UPDATED_BY / LAST_UPDATED_ON, trigger DLA_VENDORS_WHO_TRG fills CREATED_BY/ON and LAST_UPDATED_BY/ON from APEX APP_USER (database user outside APEX), corrects the Tallulah row to GHALL. | DEV | Trigger ENABLED, VALID; Tallulah GHALL. |
| 5 | Page 6: Last updated by / Last updated on added to the grid (display only). | DEV, Page Designer | Checked in the app. |

## 11/21/2026 (evening, 5:10 PM) - Add vendor from Review; new Vendors page

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Page 3: button ADD_VENDOR in "Problems found" (green, fa-plus, label 'Add "&P3_VENDOR_NAME." to vendors', shown only while P3_VENDOR_ID is null). Process "Add the vendor to the vendor list" (after submit, seq 5): inserts the vendor (or reactivates it), sets P3_VENDOR_ID, logs VENDOR_ADDED. "Save the corrections..." now runs for SAVE,APPROVE,ADD_VENDOR. Branch target now carries `&success_msg=#SUCCESS_MSG#` (page 3 messages now show). | DEV, Page Designer | Tested on GAS_06: Tallulah added, picked, checks ran again, "No problems". |
| 2 | Page 6 "Vendors" (menu, fa-truck): editable Interactive Grid on DLA_VENDORS from the wizard; VENDOR_ID hidden, Active = switch defaulting to Y, Added by / Added on read-only. | DEV, page wizard + Page Designer | Works. The switch was replaced by a Status drop-down in the next entry; rows added from the app showed Added by = ORDS_PLSQL_GATEWAY (fixed by DLA_19). |

## 11/21/2026 (afternoon, 3:25 PM) - Sample invoices made clearly fictional

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Checked by web search that no sample vendor name and no bill-to name matched a real company. | - | None matched. |
| 2 | All six `samples\invoices-gas` PDFs: Bill To changed to "Gary Hall LLC"; footer now "Fictional vendor, items and amounts; not a real invoice."; "SAMPLE ONLY" under INVOICE in the header. GAS_04: vendor "Kennesaw Ridge Utility Locating LLC" changed to "Oconee Ridge Utility Locating LLC", invoice number KRL-2026-1107 to ORL-2026-1107, file renamed `GAS_04_missing_date_oconee_ridge_locating.pdf`. Layout, lines, totals and the planted mistakes unchanged. | repository | Written and checked (sizes match, text checked). |
| 3 | `db\data\DLA_18_RENAME_SAMPLE_VENDOR.sql` (new): renames the vendor in DLA_VENDORS, keeping VENDOR_ID. `DLA_10_GAS_VENDORS.sql` updated to the new name for rebuilds. | repository | Run on DEV in the 5:20 PM entry. |

## 11/21/2026 (afternoon, 3:15 PM) - Local-model run, quiet live updates, Refresh buttons removed

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Decision: the local model is the agent; Compare Models is there when someone wants a comparison. Reset (DLA_15), WATCH_MODEL = OLLAMA (DLA_16), six PDFs into the inbox with page 2 on screen. | DEV + relay | Passed. Page 2 filled in by itself: 2 Loaded, 4 Needs review, 5 to 13 s each. |
| 2 | The Documents report redrew with the APEX spinner, which looked like a page refresh. Page 0: live regions get class `dla-quiet`, which hides the APEX loading spinner, so only the changed row's flash shows. Refresh buttons (REFRESH) removed from page 2 and page 4. | DEV, Page Designer | Saved. |

## 11/21/2026 (afternoon, 3:00 PM) - OCI run, compare, live updates on Home, Upload Invoice and Compare

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Reset (DLA_15), WATCH_MODEL = OCI_GENAI (DLA_16), six gas PDFs into `C:\DLA\inbox`. | DEV + relay | Passed. 6 received, 2 loaded by the agent, 4 waiting; OCI 5.4 s average. |
| 2 | The reset deleted the local model's reads from the earlier test, so Compare had nothing on the local side until "Read with both models" was clicked per invoice. | DEV | Compare run on GAS_05, GAS_04, GAS_03: all fields Same; local 4.4 to 8 s, OCI 4.8 to 5.8 s. |
| 3 | Decision: no Refresh button, no 30-second timer; rows change by themselves. | design | Approved from a mockup. |
| 4 | Page 0 region "Status badge colours" now also holds `dlaLive` (one script for the app): every 3 seconds (15 when the tab is hidden) it calls the page's LIVE_STATUS Ajax callback, compares the answer with the last one, and only when something changed refreshes the named regions, flashes the changed rows (found by `data-doc`), and shows a notice top right in the badge colours ("GAS_03 needs review", "GAS_01 loaded by the agent", "Both models have read ..."). Regions are named by title, because APEX 26.1 renders R-ids for regions whose Static ID shows only as a default in Page Designer. A green "Live" dot sits on the watched region's title. | DEV, Page Designer | Saved. |
| 5 | Pages 1, 2, 4 each got Ajax callback LIVE_STATUS (read-only JSON: id, file, status, extraction-id+status fingerprint for the last 50 documents) and page JavaScript calling `dlaLive.start`. Page 2: the 30-second timer is gone; seconds count up every second while a model reads. Page 4: only the chosen invoice counts; its message now says the local column "fills in by itself". Home: cards and Latest documents refresh. Badges carry `data-doc`. | DEV, Page Designer | Tested: GAS_03 compare, local column filled in by itself with no click; Live dot on Home, page 2, page 4; notice shows top right. |

## 11/21/2026 (afternoon, 2:30 PM) - Reset, local-model test, status badges on every page

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Reset with `DLA_15_RESET_DEMO_DATA.sql`, WATCH_MODEL = OLLAMA, all six gas PDFs copied into `C:\DLA\inbox` at once. | DEV + relay on the new PC | Passed. 6 received, 2 loaded by the agent (GAS_01, GAS_02), 4 waiting for a person; local model average 7.7 s per read. |
| 2 | On page 2, "In review" and "SUCCESS" looked alike and said nothing about what to do. Solid status badges, same colours throughout the application. | design | Approved from a mockup. |
| 3 | Page 0: static region "Status badge colours" (footer slot) holds the one CSS for every badge: `.dla-b` plus Loaded/Approved green #2E7D32, Needs review orange #E65100, Error red #C62828, Being read blue #1565C0, Rejected dark grey #424242; white text. | DEV, Page Designer | Saved. |
| 4 | Page 2 Documents: "Status" column is a badge (Needs review → opens that invoice on Review Invoices; Loaded → opens it on Loaded Invoices). "Read" column says Read OK / Reading now / Waiting for the relay / Read failed. | DEV, Page Designer | Saved and checked: 4 orange, 2 green, links open the right invoice. Live refresh unchanged. |
| 5 | Page 1 Home "Latest documents": "What happened" is a badge in the same colours and still a link. Card left edges changed to the same three colours. | DEV, Page Designer | Saved and checked. |
| 6 | Page 3 "Problems found": Severity is a badge (Error red, anything else orange). Query given a header block. | DEV, Page Designer | Saved and checked on GAS_03 (red Error). |
| 7 | Page 4 "What each model read": Agree? is a badge (Same green, Different red, blank stays blank); the Read status row says Read OK / Read failed instead of SUCCESS / ERROR. Old dla-agree CSS removed from page 4. | DEV, Page Designer | Saved and checked on GAS_02 (Read OK; Agree blank until OCI reads it). |
| 8 | Page 5 left as is: every row there is already loaded, so there is no status to show. | - | - |

## 11/21/2026 (afternoon, last) - Dashboard redone as clickable cards; new Loaded Invoices page

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Home redesigned as clickable cards, plus a new Loaded Invoices page. | design | Approved from a mockup. |
| 2 | Page 5 "Loaded Invoices" (menu entry, icon fa-money): list of every loaded invoice (vendor link, number, dates, total, loaded by AGENT or a person, loaded on, file). Click a vendor: the invoice PDF on the left (Ajax callback SHOW_DOCUMENT, x01 = invoice id), "Invoice as loaded" (label/value), lines, and the audit trail on the right; "Back to the list". | DEV, Page Designer | Saved and checked on CMR-10977: PDF shows, 5 lines, 7 audit rows ending LOADED by AGENT. Lesson: a hidden item must sit in a region that renders, or its value never reaches the page JavaScript. |
| 3 | Page 1 Home: "What the agent has done" is now a PL/SQL Dynamic Content region drawing 8 clickable cards (received → Upload Invoice; loaded by agent / after review → Loaded Invoices; waiting / rejected → Review Invoices; failed → Upload Invoice; local and OCI seconds → Compare Models), with coloured left edges and icons, styled by page CSS. "Seconds per read" region removed (its two cards are in the same region). "Latest documents": file name and "What happened" are links (Loaded Invoices for loaded, Review for waiting, Compare otherwise). | DEV, Page Designer | Saved and checked: the Waiting card opens Review Invoices. The Cards report template was tried first and looked broken (stretched bars); dropped. |
| 4 | Application icon: rocket replaced with the blue document icon (Edit Application Definition → User Interface → Change Icon). | DEV, App Builder | Saved; shows on Home. |

## 11/21/2026 (afternoon, later) - Phase 4: Dashboard, demo script, first application export

| Step | What | Where | Result |
|---|---|---|---|
| 1 | `apex/f300.sql`: first export of application 300 (App Builder → Export / Import → Export, format SQL, Standard), moved into `apex\`. Every commit that touches the application now includes a fresh export. | DEV + repository | Done, 221 KB. |
| 2 | Page 1 Home turned into the dashboard (Page Designer): hero text "The model reads. The database decides. A person approves only what was stopped."; badge list "What the agent has done" (invoices received, loaded by the agent, loaded after review, waiting, rejected, read errors; one query, one badge per column, Badge List template, 3-column grid); badge list "Seconds per read" (average per reader over successful reads); classic report "Latest documents" (file, received, from, read by, seconds, what happened). All from existing tables; no scripts. | DEV, Page Designer | Saved and checked in the running app: 4 received, 2 loaded by the agent, 2 waiting; local 16.5 s over 5 reads (includes the 55 s first load), OCI 5.8 s over 3. Lesson: the Badge List template makes one badge per column (heading = label, value = cell), so the query is one row with one column per number. |
| 3 | `docs/DLA_DEMO_SCRIPT.md`: the 3-minute demo (Home → drop six PDFs in the inbox → Upload Invoice fills by itself → Home → Review GAS_03 → Compare GAS_03 → close), with a 5-step setup the day before and what to do if a row stays at Waiting. | repository | Written. Not yet rehearsed end to end. |

## 11/21/2026 (afternoon) - Phase 4: The compare page (page 4), built and tested

| Step | What | Where | Result |
|---|---|---|---|
| 1 | `db/tables/DLA_17_COMPARE_COLUMN.sql`: adds PURPOSE (LOAD or COMPARE) to DLA_EXTRACTIONS so a compare read is never staged or loaded. | DEV, as WKSP_WKSPPRDWORKSPACE | Done. 4 existing reads marked LOAD. |
| 2 | `db/relay/DLA_04_RELAY_DATABASE.sql`: QUEUE_EXTRACTION takes P_PURPOSE; RECEIVE_RESULT skips staging, the decision and the document status for a COMPARE read. | DEV, as WKSP_WKSPPRDWORKSPACE | Compiled, no errors. Token, prompt, WATCH_MODEL and the 3 endpoints kept. |
| 3 | `db/packages/DLA_02_PACKAGE.sql`: EXTRACT_DOCUMENT takes P_PURPOSE (same rule); new COMPARE_DOCUMENT reads a document with OCI now and queues it for the local model, both marked COMPARE; refuses while a compare read is still running (ORA-20098). | DEV, ADMIN | Compiled, no errors. |
| 4 | Page 4 "Compare Models" built in Page Designer: navigation entry with icon fa-columns; select list P4_DOCUMENT_ID (submits on change); buttons "Read with both models" (process calls DLA_PKG.COMPARE_DOCUMENT, success message from P4_MESSAGE) and "Refresh"; region "Invoice" (iframe fed by Ajax callback SHOW_DOCUMENT, as on page 3); region "Side by side" with classic reports "What each model read" (latest read per model from DLA_EXTRACTIONS, JSON_TABLE, one row per field, Agree? column Same/Different, blank until both reads are SUCCESS), "Lines: local model" and "Lines: OCI Generative AI". Regions show only when an invoice is picked. | DEV, Page Designer | Saved. First saves failed with ORA-01401 until the pick list's "Display Null Value" was set to Y (not YES). Classic report queries carry no ORDER BY (default sort on the first column) because sortable columns and ORDER BY cannot mix. |
| 5 | Tested on document 62 (GAS_03): Read with both models. | DEV + relay on the new PC | Passed. OCI 6.4 s then 4.4 s; local model 12 s (first call after idle reloads the model onto the card). All 11 fields and 3 lines "Same". Green message shows. Nothing staged: review queue unchanged. |

## 11/21/2026 - New desktop set up and proven (no code changes)

| Step | What | Where | Result |
|---|---|---|---|
| 1 | New PC: Acer Predator Orion 6000 (Core Ultra 7 265KF, RTX 5060 Ti 16 GB, 16 GB DDR5, 1 TB), Windows user `garyh`. SQL Developer 26.2 (four connections, wallets in `C:\wallets`) and GitHub Desktop installed. | New PC | Done. |
| 2 | Node.js v26.13.1 LTS (`C:\Program Files\nodejs`, npm 11.20.0). PowerShell refused `npm` ("running scripts is disabled"); fixed with `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`. | New PC | `node -v` = v26.13.1, `npm -v` = 11.20.0. |
| 3 | Poppler 26.09.0 with `winget install --id oschwartz10612.Poppler -e` (unpacked under `%LOCALAPPDATA%\Microsoft\WinGet\Packages\...\poppler-26.09.0\Library\bin`; winget put `pdftoppm` on PATH). | New PC | Done. |
| 4 | Ollama (OllamaSetup.exe, no account) and `ollama pull qwen2.5vl:7b` (6.0 GB). | New PC | `ollama list` shows qwen2.5vl:7b 6.0 GB. |
| 5 | `relay\dla-relay-settings.json` carried over from the laptop (ords_base_url, relay_token, watch_folder; no Poppler path, the relay finds pdftoppm on PATH). Nothing changed. | New PC | Checked. |
| 6 | `db/data/DLA_16_WATCH_MODEL.sql` run with the line set to OLLAMA (file changed to match in this commit). | DEV | WATCH_MODEL = OLLAMA, updated 21-NOV-26. |
| 7 | Relay 1.2.0 started (`node relay\dla-relay.js`); it created `C:\DLA\inbox` with `done` and `failed`. Two gas PDFs copied into the inbox one after the other. | New PC and DEV | Passed. First invoice 55 s (includes loading the model onto the card), second 6 s. The laptop took 262 to 319 s. |

## 11/19/2026 (late evening) - Phase 4: The review page, and the watched folder (written)

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Open check from the last session: `db/relay/DLA_09_PROCESS_STAGED.sql` run. | DEV | Closed. Document 7 (GAS_04) is staged invoice 12 and its flag is "The invoice date is missing." The model left the date blank as instructed and the check stopped it. The 60-second read was simply a fast read. Nothing to fix. |
| 2 | Built page 3, Review Invoices, in application 300 (Page Designer). Queue of PENDING staged invoices; the invoice file shown beside the fields (Ajax callback `SHOW_DOCUMENT` streams `DLA_DOCUMENTS.FILE_BLOB`); editable fields with a vendor pick list; flags and lines; buttons Save and check again (re-runs `DLA_PKG.VALIDATE_STAGING`), Approve and load (`DLA_PKG.LOAD_INVOICE`, LOADED_BY = the reviewer), Reject. Human Task not used. | DEV, Page Designer | Done and saved. Menu entry with icon. |
| 3 | Tested page 3 on real data. | DEV | Passed. GAS_04 (missing date): date typed, Save and check again cleared the flag, Approve and load created the invoice with LOADED_BY = GHALL. GAS_05 (duplicate): rejected with a comment; document REJECTED. GAS_03 and GAS_06 left waiting on purpose, as demo material. Known: the green success message does not show after the branch back to the page; decisions are correct. |
| 4 | Page 3 layout tightened: the queue hides while an invoice is open (Back to the list brings it back), shorter comment box, shorter frame. | DEV, Page Designer | Done. The whole review fits one screen. |
| 5 | Watched folder, database side: `db/relay/DLA_04_RELAY_DATABASE.sql` now adds `DLA_RELAY_PKG.RECEIVE_DOCUMENT` and a third endpoint `POST /dla/relay/documents` (same token header). Stores the file in `DLA_DOCUMENTS` with UPLOADED_BY = WATCHED_FOLDER and queues it, exactly as an upload on page 2. Test 2 added (wrong token 401, wrong type 400). | - | Written. Not yet run on DEV. Run as WKSP_WKSPPRDWORKSPACE; token and prompt are kept. |
| 6 | Watched folder, PC side: `relay/dla-relay.js` 1.2.0. New optional setting `watch_folder`. Every 5 s the folder is listed; a file is sent only when its size is unchanged between two looks (handles a file still being written); sent files move to `done\`, refused or non-invoice files to `failed\` with a `.txt` note; a file that cannot be sent (database unreachable) is tried 5 times, then set aside. Only .pdf, .png, .jpg, .jpeg. | - | Written. Tested against a stand-in database server: a sample PDF sent and moved to done; a .txt, an empty .pdf and a refused file moved to failed with notes. Not yet run against DEV. |
| 7 | `db/utilities/DLA_99_DROP_ALL.sql` now also deletes the ORDS module `dla.relay` and drops `DLA_RELAY_PKG`. Must now run as WKSP_WKSPPRDWORKSPACE. | - | Written. Not run (it is destructive). |
| 8 | Still owed at the end of the session: export of application 300 into `apex/`. | - | Done 11/21. |

## 11/20/2026 - Phase 4: The watched folder, live

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Ran `db/relay/DLA_04_RELAY_DATABASE.sql` (third endpoint `POST /dla/relay/documents`, `DLA_RELAY_PKG.RECEIVE_DOCUMENT`). | DEV, as WKSP_WKSPPRDWORKSPACE | Done. Token unchanged. |
| 2 | Added `watch_folder` = `C:\DLA\inbox` to `relay/dla-relay-settings.json`; started relay 1.2.0. | Local PC | Banner: `Watch : C:\DLA\inbox`. The relay created the folder with `done` and `failed` inside it. |
| 3 | Copied all six gas PDFs from `samples/invoices-gas/` into `C:\DLA\inbox`. | Local PC and DEV | Passed. Found at 08:59:20, all six sent by 08:59:26 in file-name order (documents 21 to 26, extractions 21 to 26), moved to `done`, GAS_01 picked up for reading at 08:59:30. Nobody touched the application. All six stopped for a person as expected (each is a duplicate of an invoice already loaded or waiting). |

## 11/20/2026 - Phase 4: OCI Generative AI, the second reader

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Model chosen (checked against Oracle's model pages that morning): `google.gemini-2.5-flash` on OCI Generative AI. Takes a PDF as a document directly (no picture conversion), on-demand in Chicago, answers in seconds. The workspace credential `credentials_for_ocigenai_1` (OCI native signing) already exists in DEV_WORKSPACE from the label platform. | - | Decided. |
| 2 | `db/packages/DLA_02_PACKAGE.sql`: `EXTRACT_DOCUMENT` built. GENERIC chat request with a TEXT part (the prompt) and a DOCUMENT part (the PDF inline as base64; IMAGE for a picture), signed with the workspace credential, one retry on 429/5xx, then the same two steps as the relay path (PARSE_EXTRACTION, PROCESS_STAGING under savepoints). `db/data/DLA_13_OCI_MODEL.sql`: settings OCI_MODEL, OCI_ENDPOINT, OCI_CREDENTIAL, OCI_COMPARTMENT_OCID; the OCID is read from the label platform's package source in the same schema so it is never typed or committed. | - | Written. |
| 3 | Ran `DLA_02_PACKAGE.sql` (ADMIN), then `DLA_13_OCI_MODEL.sql`. | DEV | DLA_02 clean. DLA_13 stopped on its own check: it read USER_SOURCE, which as ADMIN holds ADMIN's objects, found no OCID and stopped with ORA-20013. Fixed to ALL_SOURCE with the owner; ran again, five settings set, credential found. |
| 4 | First OCI read: six gas PDFs dropped on page 2 with OCI_GENAI. | DEV | Oracle answered every one in about 6.5 s with the invoice read correctly, but all six stored as ERROR "not valid JSON": Gemini wraps its JSON in a ```json fence and the fence-stripping used DBMS_LOB.INSTR backwards, which it cannot do. Fixed with REGEXP_REPLACE. |
| 5 | `db/utilities/DLA_14_REMOVE_OCI_ERROR_ROWS.sql` written to remove the six ERROR test documents. Ran twice in SQL Developer as ADMIN: ORA-12860 both times (Autonomous Database runs SQL Developer's DML in parallel on the HIGH service). Script fixed with `ALTER SESSION DISABLE PARALLEL DML`. | DEV | Six ERROR rows removed. |
| 6 | Second OCI read: the six gas PDFs again with OCI_GENAI (documents 35 to 40, extractions 33 to 38). | DEV | Passed. Read in 5.7 to 7.8 s each, staged and checked, all six stopped for a person with the right reasons (duplicates, bad total, missing date, unknown vendor). Gemini read "Tallulah Cathodic" correctly and left the missing invoice date blank, both things the local model got wrong. Two readers, one set of checks, same decisions. |
| 7 | `db/utilities/DLA_15_RESET_DEMO_DATA.sql` written and run: empties documents, reads, staging, invoices and audit; keeps vendors and settings; refuses to run while a read is RUNNING. Reason: every invoice dropped this morning stopped as a duplicate because the same six PDFs were already loaded or waiting; a demo needs a clean start each time. | DEV | Done. All tables empty, 9 vendors kept. Dropping the six gas PDFs in `C:\DLA\inbox` now replays the whole story: two load, four stop. |
| 8 | Folder-to-OCI: `DLA_PKG.READ_WAITING_DOCUMENTS` (DLA_02), `DLA_RELAY_PKG.RECEIVE_DOCUMENT` now reads the new setting `WATCH_MODEL` (DLA_04: OLLAMA queues for the relay, OCI_GENAI leaves the file UPLOADED for the automation), `db/data/DLA_16_WATCH_MODEL.sql` sets it (one marked line to switch). APEX Automation "Read waiting documents" created in Shared Components: scheduled, FREQ=MINUTELY;INTERVAL=1, Always, one Execute Code action calling `dla_pkg.read_waiting_documents(20)`, error handling Ignore, status Active. | DEV | All three scripts ran clean (one harmless ORA-04068 on the first call after the recompile). Passed: GAS_01 copied into `C:\DLA\inbox` at 10:05:16 → relay stored it as document 41 "Waiting for the OCI reader" → automation picked it up on the next minute → Gemini read it in 6.5 s → checked, approved by the agent, loaded as invoice 21 (4 lines, 6,775.00). Nobody touched the application and the relay did no reading. Page 2 does not yet auto-refresh for a row waiting on the automation. |

## 11/19/2026 - Phase 3: Checks and the agent's decision (started)

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Ran `db/tables/DLA_08_VALIDATION_COLUMNS.sql`, `db/packages/DLA_02_PACKAGE.sql` (VALIDATE_STAGING, PROCESS_STAGING, LOAD_INVOICE built) and `db/relay/DLA_04_RELAY_DATABASE.sql` (the decision now runs after every read). | DEV, as WKSP_WKSPPRDWORKSPACE | Done, clean on the first run. |
| 2 | Ran `db/relay/DLA_09_PROCESS_STAGED.sql`. | DEV | Passed. Both staged invoices were clean; the agent approved and loaded both with no person involved. Invoice 1: Prairie Fastener Supply Co. INV-10001, 364.00, 3 lines. Invoice 2: Fox Valley Packaging LLC FVP-22310, 1960.67, 4 lines. No flags. The stop-for-review path has not been exercised yet; it needs the problem invoices. |
| 3 | Created 6 fictional natural gas invoices as PDFs in `samples/invoices-gas/` (pipe, meters and regulators, odorant, locating, cathodic protection): 2 clean, 1 wrong total, 1 missing date, 1 duplicate number, 1 unknown vendor. Wrote `db/data/DLA_10_GAS_VENDORS.sql`. Page 2 now takes several files in one drop. | - | Files made and checked. Script not yet run. Invoices not yet uploaded. |
| 4 | Ran `db/data/DLA_10_GAS_VENDORS.sql`. | DEV | Done. 9 vendors: the first 5 and the 4 gas vendors. |
| 5 | Dropped all 6 gas PDFs on page 2 in one drop. | DEV and Local PC | Multi-file upload passed: documents 4 to 9 queued in file-name order and read one at a time, 267 to 300 seconds each, with nobody touching anything. |
| 6 | Ran `db/relay/DLA_09_PROCESS_STAGED.sql` to see each decision. | DEV | 5 of 6 decisions right. Loaded by the agent: GAS_01 (MPP-48213, 6775.00), GAS_02 (CMR-10977, 7161.80). Stopped for a person, with the right reason: GAS_03 (subtotal 8,335.00 plus tax 0.00 is 8,335.00, but the total says 8,535.00), GAS_05 (duplicate of MPP-48213), GAS_06 (vendor not in the vendor list). Wrong: GAS_04 was loaded. It has no invoice date; the model put the due date, 12/12/2026, in the invoice date field, so the missing-date check saw a date and passed it. Also found: the model read "Tallulah Cathodic" as "Tallulah Catholic" on GAS_06 (first misread in 9 reads), and LOADED_BY shows the database user instead of AGENT. |
| 7 | Fixes written: `db/packages/DLA_02_PACKAGE.sql` (new check 9: an invoice date in the future is an error; LOADED_BY is now the approver), `db/data/DLA_11_GAS_TEST_FIXES.sql` (new prompt: the invoice date is only the date beside the Invoice Date label, never another date; copy names letter by letter; corrects LOADED_BY on invoices already loaded), `db/utilities/DLA_12_REREAD_DOCUMENT.sql` (takes document 7 back and queues it to be read and decided again). `db/relay/DLA_04_RELAY_DATABASE.sql` carries the same new prompt for a new install; it does not need to be run again. | - | Written. |
| 8 | Ran `db/packages/DLA_02_PACKAGE.sql`, `db/data/DLA_11_GAS_TEST_FIXES.sql`, then `db/utilities/DLA_12_REREAD_DOCUMENT.sql` for document 7. | DEV | All clean. LOADED_BY corrected to AGENT on the loaded invoices. Document 7 taken back and read again in 276 seconds. |
| 9 | Ran `db/relay/DLA_09_PROCESS_STAGED.sql`. | DEV | Document 7 now stops for a person (IN_REVIEW): 6 of 6 gas decisions right. But the new prompt did not work as intended. The model still put the due date in the invoice date field, and it now returned both dates as 12/12/2026 instead of 2026-12-12. The invoice stopped only because that form could not be read as a date, so the invoice date came out empty. Two things learned: this model does not reliably follow the instruction, and the first new prompt changed the date form, which would also stop clean invoices. |
| 10 | Second fix written: `db/packages/DLA_02_PACKAGE.sql` now reads dates as YYYY-MM-DD or MM/DD/YYYY (new private function TEXT_TO_DATE), so a copied due date is read and then caught by the future-date check. Prompt in `db/data/DLA_11_GAS_TEST_FIXES.sql` (and `db/relay/DLA_04_RELAY_DATABASE.sql`) now also says to write every date as YYYY-MM-DD. `db/utilities/DLA_12_REREAD_DOCUMENT.sql` now takes a list of documents: 5 (GAS_02, clean, must load again) and 7 (GAS_04, must stop). | - | Written. |
| 11 | The three files run again. The first time, SQL Developer ran the old copy of `DLA_12` it still had open in a tab, so only document 7 was re-read (read 3 of document 7, 286 seconds). After reopening the files from disk: `db/packages/DLA_02_PACKAGE.sql`, `db/data/DLA_11_GAS_TEST_FIXES.sql` and `db/utilities/DLA_12_REREAD_DOCUMENT.sql` (documents 5 and 7). | DEV | Done. SQL Developer runs the copy in its tab, not the file on disk: reload a changed file before running it. |
| 12 | Result of the re-reads, checked on the Upload Invoice page. | DEV | Passed. Document 5 (GAS_02, clean) was read in 319 seconds and loaded again by the agent with the final prompt. Document 7 (GAS_04, no invoice date) stopped for a person, IN_REVIEW. All six gas invoices now end in the right place: 2 loaded, 4 stopped. Open: document 7's last read took only 60 seconds and its flag text has not been looked at; checked and closed in the next entry. |

## 11/19/2026 - Phase 2: AI extraction (started)

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Checked PC hardware. | Local PC | 32 GB RAM, Intel Iris Xe graphics. Models run on the processor. |
| 2 | Installed Ollama. | Local PC | Done. |
| 3 | Pulled `llama3.2-vision` (7.8 GB) and tested. | Local PC | Failed. Error: unknown model architecture 'mllama'. Llama 3.2 Vision is not supported on Ollama 0.30.0 and later. Model removed. |
| 4 | Pulled `qwen2.5vl:7b` (6.0 GB). | Local PC | Done. |
| 5 | Tested `qwen2.5vl:7b` on `samples/invoices/DLA_01_clean_prairie_fastener.png`. | Local PC | Passed. Model answered invoice number INV-10001 and total due $364.00, both correct. |
| 6 | Ran `db/data/DLA_03_SET_LOCAL_MODEL.sql`. | DEV, as ADMIN | Done. OLLAMA_MODEL = qwen2.5vl:7b. |
| 7 | Design decision. | - | No ngrok. The local model is reached with a Node relay that calls out to ORDS, the same pattern as the Stick-IT print relay. |
| 8 | Ran `db/relay/DLA_04_RELAY_DATABASE.sql`. | DEV, as WKSP_WKSPPRDWORKSPACE | Done, clean on the first run. DLA_RELAY_PKG VALID. Test: wrong token HTTP 401, right token HTTP 200 with an empty work list. ORDS module dla.relay has GET work and POST work/:extraction_id, both with header X-DLA-Relay-Token. ORDS path prd_workspace. |
| 9 | Wrote `relay/dla-relay.js` (Node, no npm packages). | - | Written. Tested against stand-in database and model servers: picks up work, calls the model, posts the answer, refuses a PDF with a clear error, reports a wrong token. Not yet run against DEV and Ollama. |
| 10 | Ran `db/relay/DLA_05_QUEUE_SAMPLE_INVOICE.sql` (one-time test script; removed from the repository 11/22). | DEV | Done. Sample invoice 1 loaded and queued as extraction 1. |
| 11 | First run of `relay/dla-relay.js` 1.0.0. | Local PC | Partly worked. The relay reached ORDS, the token was accepted, it picked up extraction 1 and posted an answer back. The call to Ollama failed: connect ECONNREFUSED ::1:11434. "localhost" resolved to the IPv6 address, where Ollama does not listen. Extraction 1 stored as ERROR. |
| 12 | Fixed `relay/dla-relay.js`, now 1.0.1. | Local | Done. Ollama address changed to http://127.0.0.1:11434. |
| 13 | Second run of `relay/dla-relay.js` 1.0.1, sample invoice queued again as extraction 2. | Local PC and DEV | Passed, end to end. Relay picked up the invoice from ORDS, qwen2.5vl:7b read it in 262 seconds, the relay posted the answer, the database stored it as valid JSON with status SUCCESS. |
| 14 | Ran `db/relay/DLA_06_CHECK_EXTRACTIONS.sql`. | DEV | Every field correct against the sample invoice: vendor, invoice number INV-10001, invoice date 2026-11-02, due date 2026-12-02, all 3 lines (description, quantity, unit price, amount), subtotal 364.00, tax 0.00, total 364.00. Audit log shows the queue, the failed first attempt and the success. |
| 15 | Ran `db/packages/DLA_02_PACKAGE.sql` with PARSE_EXTRACTION built (JSON_TABLE into staging). | DEV | Done, clean on the first run. Package and body VALID. |
| 16 | Ran `db/relay/DLA_07_STAGE_LATEST_EXTRACTION.sql` (one-time test script; removed from the repository 11/22). | DEV | Passed. Extraction 2 staged as header 1: Prairie Fastener Supply Co. matched to vendor ID 1, INV-10001, dates 02-NOV-26 and 02-DEC-26, subtotal 364, tax 0, total 364, 3 lines (174, 78, 112). No flags. |
| 17 | Created APEX application 300, Document Loading Agent. | DEV, DEV_WORKSPACE | Done. Home, Login and Global pages. |
| 18 | Ran `db/packages/DLA_02_PACKAGE.sql` (adds SUBMIT_DOCUMENT, the call behind the upload page) and `db/relay/DLA_04_RELAY_DATABASE.sql` (each answer is now staged automatically). | DEV, as WKSP_WKSPPRDWORKSPACE | Done, both clean. Packages VALID. Token unchanged. |
| 19 | Built page 2, Upload Invoice, in application 300. | DEV, Page Designer | Done and run. Drop zone, model select list, Read Invoice button, Submit document process, Documents report with Refresh. Icons on regions, buttons and the menu entry. |
| 20 | Tried to upload a PDF on page 2. | DEV, application 300 | Refused: the page only accepted PNG and JPG. Design fault: real invoices are PDFs. |
| 21 | Relay 1.1.0: converts each PDF page to a picture with pdftoppm (Poppler) before sending it to the model. | Local | Written. Tested against stand-in servers with a real sample PDF: converted, sent as a PNG, answer posted. Not yet run against DEV and Ollama. Needs Poppler installed on the PC. |
| 22 | Installed Poppler 25.07.0 with winget; restarted the relay. | Local PC | Done. Relay 1.1.0 start-up shows: PDFs converter found (pdftoppm). |
| 23 | Page 2 changed to accept PDF, PNG and JPG; unsaved-changes warning turned off; Read Status shows plain words with an icon; Seconds counts up live; the report refreshes itself every 30 seconds only while a read is in progress. | DEV, Page Designer | Done and checked in the running page. |
| 24 | Uploaded `DLA_02_clean_fox_valley_packaging.pdf` by dragging it onto page 2. | DEV and Local PC | Passed, end to end, with nobody touching anything after the upload. Relay converted the PDF to a picture, qwen2.5vl:7b read it in 309 seconds, the answer was stored and staged automatically as header 2 with 4 lines. Every field correct: Fox Valley Packaging LLC, FVP-22310, 2026-11-05, 2026-12-05, 4 lines (840.00, 350.40, 324.00, 318.00), subtotal 1832.40, tax 128.27, total 1960.67. |

## 11/19/2026 - Phase 1: Foundation

| Step | What | Where | Result |
|---|---|---|---|
| 1 | Ran `db/utilities/DLA_00_INVENTORY.sql`. | DEV, as ADMIN | Done. Workspace DEV_WORKSPACE, schema WKSP_WKSPPRDWORKSPACE. No existing DLA_ objects. Application ID 300 chosen. |
| 2 | Created project folder and structure. | Local, GitHub folder | Done. |
| 3 | Published repository `document-loading-agent` (private). | GitHub, with GitHub Desktop | Done. |
| 4 | Ran `db/tables/DLA_01_CREATE_TABLES.sql`. | DEV, as ADMIN | Done. 10 tables created, all VALID. DLA_SETTINGS 5 rows, DLA_VENDORS 5 rows. |
| 5 | Ran `db/packages/DLA_02_PACKAGE.sql`. | DEV, as ADMIN | Failed. Package body did not compile: PLS-00231, a private function was called inside SQL statements. |
| 6 | Fixed `db/packages/DLA_02_PACKAGE.sql`. | Local | Done. The user name is now read into a variable before the SQL statements. |
| 7 | Reran `db/packages/DLA_02_PACKAGE.sql`. | DEV, as ADMIN | Done. Package and package body VALID. Test returned ACTIVE_MODEL = OLLAMA and wrote audit row PHASE1_INSTALL. |
| 8 | Created 6 fictional sample invoices (PDF and PNG). | `samples/invoices/` | Done. |

**Phase 1 complete.** Next: Phase 2, AI extraction with both models.
