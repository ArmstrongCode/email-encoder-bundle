# Build Prompt — RFID Time & Attendance System

Paste everything below into Claude Code from an empty project folder.

---

Build a complete time and attendance system for a small UK manufacturing company. Two parts: an ESP32-based RFID clocking terminal, and a Dockerised server running on a Raspberry Pi on the same LAN.

**1. Architecture**
- ESP32 terminal(s) on WiFi POST clock events to a REST API on the Pi.
- Pi runs a Docker Compose stack: FastAPI backend serving both the JSON API and the web app, plus the database. Use SQLite in WAL mode on a mounted volume unless you can justify Postgres; either way include an automated nightly backup to a second volume.
- Store all timestamps in UTC; display in Europe/London and handle BST/GMT changeovers correctly.
- Design for multiple terminals from day one — each has an ID and its own API token.

**2. Terminal hardware — build exactly this**
- ESP32-2432S028R "Cheap Yellow Display" (CYD): ESP32-WROOM with an integrated 2.8" ILI9341 240x320 touchscreen and onboard speaker on GPIO 26 — use the speaker for confirmation tones.
- MFRC522 13.56 MHz RFID reader wired to the unused SD-card slot's SPI bus (CS 5, SCK 18, MISO 19, MOSI 23), RST on a spare connector GPIO. Document the exact pin map in the README.
- MIFARE Classic 1K cards or fobs. Their UIDs are cloneable — acceptable for attendance, but never reuse these cards for door access.
- 5 V USB power; wall-mounted 3D-printed enclosure (remix an existing CYD enclosure design).
- Fallback if the CYD pin budget causes trouble: ESP32-S3 DevKitC with a separate 2.8" ILI9341 on SPI, same firmware.

**3. Terminal firmware**
- PlatformIO, Arduino framework. TFT_eSPI or LVGL for the display, MFRC522 and ArduinoJson libraries, LittleFS for the offline queue.
- Idle screen: company name and logo (fetched from the server's branding settings), current time, "Tap your card".
- On tap: "Welcome, [name]" when clocking in or "Goodbye, [name]" when clocking out, with IN/OUT status, the time, hours worked today, and holiday days remaining. High tone and green for success; low tone and red for failure. Unknown card: "Card not recognised — see the office".
- Debounce: ignore the same card within 10 seconds.
- Offline mode: if the API is unreachable, queue punches in LittleFS with the timestamp taken at tap time, display "OFFLINE — recorded", sync automatically on reconnect. Punches must survive power cycles.
- NTP sync on boot and hourly; refuse to record punches until time has synced at least once.
- Heartbeat POST every 60 seconds: terminal ID, firmware version, queue depth.
- WiFi credentials and API token stored in NVS via a first-boot config portal — never in source code.
- Enrolment mode, entered from the web UI: the next unknown card tapped is captured and offered for assignment.

**4. Over-the-air firmware updates**
- Admin uploads a firmware .bin with a version number in the web settings. Terminals compare versions at heartbeat, download over LAN HTTP, flash the inactive OTA partition, reboot, and self-verify before marking the image valid — automatic rollback if the new firmware fails to boot.
- Queued offline punches survive an update. Allow updating a single chosen terminal first before rolling out to all.

**5. Data model — propose before building**
Employees (name, payroll ref, department, active, shift pattern, holiday entitlement), cards (UID → employee, active, issued/revoked dates, revocation reason), punches (raw, immutable), corrections (overlaying punches, with editor, timestamp, mandatory reason), shift patterns, working-calendar overrides, absence types (configurable), absence records, return-to-work forms, web users (linked to employee record, hashed password, access level, forced-change flag, locked flag), settings (effective-dated rule configuration), branding, report definitions, terminals (including reported firmware version), audit log (actor, timestamp, entity, action, before/after values, reason).
Raw punches are never edited or deleted — corrections overlay them.

**6. Web application**
- Auth: login screen, username/password, sessions. Three access levels assignable per person, hierarchical: system admin (everything, including user accounts, access levels, terminals, and settings), time and attendance admin (employees, cards, corrections, approvals, absence, reports, rules configuration), employee (own records, read-only).
- Accounts are created by a system admin and linked to employee records — no self-registration. New accounts get a temporary password with forced change on first login.
- Password reset is admin-only: an admin issues a new temporary password. No self-service reset flow, no email recovery. Lock accounts after repeated failed logins; only an admin can unlock.
- Fully responsive: every screen must work well on a phone viewport as well as desktop — live board, timesheets, forms and settings included.
- Live board: everyone currently on site with clock-in time, printable as a fire roll call.
- Employees and cards: CRUD; enrol a new employee's card via terminal enrolment mode or manual UID entry; replace a broken or lost card in one flow — the old card is revoked immediately and kept in history, the new card works straight away.
- Timesheets: monthly view per employee — daily in/out pairs, breaks, daily total, overtime, absence, holiday remaining, monthly total. Approve and lock a month once checked.
- Corrections: fix missed or wrong punches with a mandatory reason; audit trail visible on each record.
- Exceptions dashboard: missed clock-outs, single punches, punches outside the expected calendar, unknown cards, offline terminals. Any exception can be dismissed or waived by an admin with a mandatory reason.
- Audit trail page: every change in the system shown line by line in chronological order — timestamp, who did it, what was affected, the action, before and after values, and the reason where one was given. Filterable by date range, user, affected employee and action type; exportable.
- Employee self-view: own punches, timesheet, holiday balance, and any return-to-work forms awaiting completion.
- Settings pages (admin-only): all rules-engine parameters, absence types, bank holiday calendar, company closure days, working-calendar overrides, terminal management and firmware upload, access-level assignment, and branding — configurable system name plus logo upload (PNG/SVG, size- and type-validated) shown in the web header, on PDF outputs, and on terminal idle screens.
- Filters throughout: date range, employee, department, status — export the current filtered view to CSV. Also a payroll CSV: one row per employee per period with normal hours, overtime hours, and absence by type.

**7. Rules engine — configurable, not hard-coded**
- Rounding: none / nearest 5 / nearest 15 minutes, direction configurable.
- Lateness grace period (e.g. 5 minutes).
- Breaks: either punched, or automatic deduction (e.g. 30 minutes unpaid after 6 hours worked).
- Overtime: daily and weekly thresholds as separate buckets.
- Shifts spanning midnight attribute hours to the correct day.
- Missed clock-out: auto-close at a configurable cut-off with an exception flag — never silently.
- Every parameter above is edited in the web settings UI by admins, not in config files. Rule changes are effective-dated and audit-logged, and never retroactively alter approved or locked timesheets.
- Rules are defaults, not straitjackets: an admin can override the computed outcome on any individual record, but every discretionary override requires a mandatory reason and is written to the audit trail.

**8. Expected working calendar**
- Generated automatically per employee from their shift pattern, UK bank holidays, company closure days, and approved absences.
- Any single day can be manually overridden by an admin — different hours, an extra day, a day off — without altering the underlying pattern. Overrides are audit-logged.
- Lateness, missed-punch detection and exceptions all evaluate against this calendar, not against a naive Monday–Friday assumption.

**9. Absence, holiday allowance and return-to-work**
- Absence types are configurable data, not a hard-coded list. Each type defines: paid or unpaid, whether it deducts annual leave, whether it requires a return-to-work form, and whether half days are allowed. Seed with: annual leave, sickness, bank holiday, maternity, paternity, shared parental, adoption, compassionate, jury service, medical appointment, training, TOIL, no work / sent home, lay-off, suspension, unpaid leave, other.
- Partial days are routine, not an edge case: an employee often works the morning then takes the afternoon as half-day holiday, or is sent home when there is no work. Support full-day, AM/PM half-day, and — where entitlement is in hours — custom time-range absences. On such days the expected hours shrink by the absence portion, worked hours still come from punches, holiday-type absences deduct the correct fraction of allowance, and no false exception fires for the early clock-out.
- Keep employee-requested holiday and employer-initiated "no work / sent home" as separate types — one deducts allowance, the other doesn't, and each carries its own paid/unpaid setting. An admin can apply a same-day partial absence to several employees at once.
- Discretion per instance: on any individual absence an admin can override the type defaults — pay an unpaid type, skip the allowance deduction, or the reverse — and can make manual allowance adjustments (credit or debit). Every such decision requires a reason and is audit-logged.
- Holiday allowance per employee in days or hours, pro-rata for starters and leavers, optional carry-over cap. Remaining balance = entitlement minus booked and taken, visible to the employee in self-view, on their timesheet, and on the terminal after a tap.
- Return-to-work: when an absence of a flagged type ends, the employee is prompted at next login to complete an RTW form — absence dates, reason category, fit note received yes/no, comments, declaration. A time and attendance admin reviews and signs it off. Stored against the absence record.
- UK bank holidays pre-loaded per year and editable.

**10. Reports**
- Report builder: pick a dataset (punches, timesheets, absences, exceptions, audit log), choose columns, filters (date range, employee, department, absence type, status), grouping and totals; preview on screen; download as CSV, or PDF for formatted output. Save report definitions for reuse.
- Keep the fixed outputs too: the monthly timesheet and the payroll CSV.

**11. Security — what is and is not plain text**
- Never stored in plain text: user passwords (argon2id or bcrypt), terminal API tokens (hashed server-side, shown once at creation), session secrets.
- All server secrets come from environment variables or Docker secrets — nothing sensitive committed to the repository; provide a .env.example.
- On the terminal, WiFi credentials and the API token live in NVS only, never in source.
- Deliberately plain text: names, departments, card UIDs (identifiers, not secrets), punch records, settings.
- Restricted data: sickness reasons and return-to-work forms are visible only to admins and the employee concerned.
- Passwords and tokens must never appear in application logs. Backups contain personal data: lock file permissions and keep them on the LAN.

**12. Compliance and data handling**
- Immutable audit log of every change, capturing actor, timestamp, before and after values, and reason: punch corrections, employee edits, rule and calendar changes, card assignments, firmware uploads, discretionary overrides and waived exceptions.
- Working Time Regulations flags: rolling 17-week average exceeding 48 h/week, under 11 h rest between shifts, over 6 h without a break.
- Retention: keep records at least 6 years; per-employee data export and an anonymise-on-leaving function.

**13. Non-functional**
- Runs on Raspberry Pi (arm64). Containers restart unattended and survive power loss.
- Internal network only: everything binds to the LAN and nothing is exposed to the internet. No cloud services, external APIs, or telemetry at runtime — NTP is the only outbound call, and the system carries on using last-synced time if the internet drops. Plain HTTP on the trusted LAN is acceptable; add self-signed TLS only if it doesn't complicate deployment.
- The web port is configurable via a .env value consumed by docker-compose (sensible default such as 8080); a container restart applies it.
- Seed script with demo employees, cards, absences and two weeks of punches for testing.
- README: wiring diagram and full pin map (including the MFRC522-to-CYD mapping), docker compose instructions, first-run system admin creation, how to enrol and replace a card, and how to push an OTA update.

**14. Build order and validation**
1. Propose the full data model and API contract; wait for my approval before writing code.
2. Backend, database, seed data — with automated tests for the rules engine covering rounding, midnight spans, the March and October DST changeover days, calendar overrides, holiday allowance arithmetic, and part-worked days combining punches with a partial-day absence.
3. Web application.
4. Firmware, with a mock-server test mode so it can be developed without hardware.
5. OTA update path proven end to end.
6. End-to-end walkthrough document.

After every phase: validate your work against this specification and the automated tests, correct anything that is wrong, then validate again — repeat until it passes cleanly before starting the next phase. Finish with a final validation pass of the entire specification.

Before assuming anything, ask me: the holiday year start date, whether entitlement is in days or hours, how many terminals, and cards versus fobs.
