# RFID Time & Attendance System

A time and attendance system for a small UK manufacturing company, in two parts:

- **Clocking terminal** — ESP32-2432S028R "Cheap Yellow Display" (2.8" ILI9341 touchscreen) with an MFRC522 13.56 MHz RFID reader, reading MIFARE Classic 1K cards/fobs. Offline punch queue, NTP-synced time, OTA firmware updates.
- **Server** — Dockerised FastAPI backend + web app + database, running on a Raspberry Pi on the same LAN. Timesheets, corrections, absence and holiday tracking, configurable rules engine, reports, and a full audit trail. Internal network only — no cloud services.

## Getting started

The full build specification lives in [BUILD-PROMPT.md](BUILD-PROMPT.md). To begin the build, open this repository in Claude Code and paste in the contents of that file, then follow the build order it defines (data model and API contract first, then backend, web app, firmware, and OTA).

Before building, the spec expects answers to:

- Holiday year start date
- Whether holiday entitlement is in days or hours
- How many terminals
- Cards versus fobs
