<div align="center">

# 🏥 NHFRI HIMS
### Hospital Information Management System — Legacy-to-Web Migration

A full-stack case study from my work building and migrating a hospital's
operations software — from a 42-module desktop system I've co-developed since 2014,
to a modern web application.

[![Next.js](https://img.shields.io/badge/Next.js_14-000000?style=for-the-badge&logo=next.js&logoColor=white)](#)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](#)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](#)
[![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)](#)
[![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)](#)

</div>

---

## 📋 Table of Contents

- [Background](#-background)
- [Web Migration — Overview](#-web-migration--overview)
- [System Architecture](#-system-architecture)
- [My Role](#-my-role)
- [Tech Stack](#-tech-stack)
- [Impact at a Glance](#-impact-at-a-glance)
- [Modules Delivered](#-modules-delivered)
- [Engineering & Reliability Highlights](#-engineering--reliability-highlights)
- [Note on Scope](#-note-on-scope)
- [Let's Connect](#-lets-connect)

---

## 🏢 Background

Since joining in **November 2014**, I've been one of the core developers on this
hospital's in-house **desktop Hospital Management System** (C#, .NET, Oracle) — a
**42-module** solution still running in production today, across the original
branch and a second branch (Darus Salam), which came online in **January 2016**
running the same system. I've personally built and maintained the majority of
these modules, including:

- **Reception** — OPD ticket counter workflow (cutting + printing), patient
  admission (IPD and staff-specific flows), doctor/ward transfer, a live
  waiting-room queue display board (room-wise waiting/visited patient counts
  per doctor), attendant pass card issuance with issue/return tracking,
  hospital statistics reporting (date-range, branch-wise), and flexible,
  user-configurable report generation (doctor-wise, monthly/yearly, and
  more).
- **Cash Counter / Billing** — the single enforced entry point for every test,
  service, advance, and voucher payment across the whole system (no other
  module can record a test or take cash manually) — handles Cash, Card, and
  MFS (mobile banking); auto-prints a barcoded token (across two Epson
  printer formats) scanned at the hospital's on-site bank booth to settle the
  transaction; day-end and fully user-configurable reporting.
- **Bill** — generates IPD patient bills, and produces the various
  government/ministry-mandated reports each requires, in their own specific
  format.
- **ETT (Exercise Tolerance Test) Reporting** — a standardized
  report-generation module for the cardiac stress-test lab, producing one
  consistent clinical report format regardless of how the patient was
  registered (OPD, IPD, Free, or Staff).
- **Cardiac Wellness Center** — long-term cardiac follow-up care across
  three structured programs: Post-Procedure follow-up, Heart Failure
  management (health-card issuance, telephonic follow-up prescriptions), and
  Hypertension (HTN) follow-up — each with new/follow-up patient entry,
  inpatient history tracking, and patient lists across both hospital
  branches, plus registry export to Excel.
- **Echocardiography (Echo) Reporting** — standardized report generation
  across 6 study types (2D, Color Doppler, Congenital, Pediatric, TEE, DSE)
  and every patient category (OPD, IPD, Staff, Free) — fully
  software-generated, no manual reports; dynamic, custom-date-range
  productivity tracking showing report volume per doctor or per technician.
- **Cath Lab** — one wristband-barcode scan checks a patient into the Cath
  Lab (auto-pulling admission, diagnosis, and bed details); a second scan
  after the procedure auto-adds the billing entry, and any stent or device
  used is itself barcode-scanned straight onto the patient's bill.
  Structured clinical-outcome entry forms cover several specialized
  procedure types (Severe PAH, TOF, Pulmonary Valvuloplasty, medical device
  implants), each with its own patient list. Day-end and month-end
  doctor-wise procedure counts are compiled for email reporting.
- **Financial Assistance Fund** — tracks patients receiving
  charitable/subsidized treatment across three sponsor funds (Bashundara
  Group, Lillah Fund, World Vision), each with its own patient entry,
  patient list, and year-wise summary reporting.
- **Freedom Fighters' Welfare** — tracks patients registered under the
  government's Freedom Fighter welfare benefit, with an admin-approval step
  before a patient is confirmed eligible, OPD/IPD-split patient lists, and
  year-wise summary reporting.
- **Hospital Statement** — monthly OPD/IPD statistics entry (by department
  and consultant), separately for each branch, compiled into one Integrated
  Form report for submission to hospital leadership.
- **HRM (Human Resource Management)** — the hospital's full staff-lifecycle
  system: employee master data (personal, educational, professional,
  salary), CV/recruitment tracking, attendance with a structured
  leave-application/approval workflow, department-specific duty rosters
  (Cath Lab, CSSD, IT, Security, Canteen, and more), ID card issuance,
  hostel allotment, and an extensive administrative reporting suite
  (department/designation/grade/district-wise staff counts, attendance and
  late-count summaries) used for both day-to-day HR and compliance
  reporting.
- **InPatient (IPD) Management** — built the clinical History Sheet
  documentation forms (with dedicated cardiology and pediatric variants), and
  the government-format Death Certificate module (Medical Certificate of
  Cause of Death, with branch-specific and gender-specific variants); also
  contributed ongoing updates across the module's other patient-management
  forms.
- **Surgery (Cardiac Surgery)** — documentation for the cardiac surgery
  department across four procedure types (CABG, Valve, CABG+Valve, and
  Congenital): operation registration and OT case lists, surgical team
  setup, pre/post-operative Echo and Pathology result comparison, and
  clinical-format Discharge Summary, Investigation, and Operation Notes
  reports generated separately for each procedure type.
- **Utility (Shared Reporting Toolbox)** — built the Supervisor Report hub, a
  single consolidated screen letting ward supervisors pull any of 25+
  day-to-day operational reports (daily/monthly patient statement, bed
  statement, death notes, OPD ticket statement, nurse/HCA/ward-assistant
  distribution and absentee lists, OT and procedure lists, admitted-under/
  package statements, casual leave) for a chosen date range, separately for
  each branch; this shared utility module is used across the whole system,
  and I've contributed small updates to many of its other report forms over
  time as well.

These are the modules I've built end-to-end — over a decade on this system,
I've touched nearly every module in some form.

A handful of modules exist only at one branch — Darus Salam independently runs
its own **Pediatric** and **Vascular Surgery** modules on top of the shared set
above, which is where the 42-module count comes from.

Alongside this, I independently built and maintain a separate **Pharmacy POS**
system and a **Canteen Management** system for the hospital (C#, .NET, SQL
Server).

This repository documents the **next chapter**: migrating that decade of
hospital-domain knowledge into a modern web stack, running across the hospital's
own network at both branches. Every screen in the desktop HMS requires a staff
login, even for a routine lookup like checking a notice or a holiday — so a
patient or visitor could only get that information through a staff member. The
web migration's main goal is closing that gap: every module gets a real API and
UI, and the modules that make sense for direct, unassisted use (notices,
complaint status, holiday lookup, admission requests) get a no-login page of
their own, while the legacy systems above stay live and keep writing to the same
production database throughout the migration, with zero downtime.

## 🧭 Web Migration — Overview

**National Heart Foundation Hospital & Research Institute (NHFH&RI)** is migrating
its day-to-day hospital operations software to a modern web application — Next.js
on the frontend, ASP.NET Core on the backend. I started this web migration in
**July 2026**, rebuilding each module with real production data, real concurrent
users, and zero tolerance for downtime.

## 🏗️ System Architecture

Both the new web stack and the legacy systems write directly to the **same production relational database** — every new
feature has to coexist safely with writers it doesn't control, which shapes
most of the concurrency patterns throughout this project.

```mermaid
graph LR
    subgraph Client["Client"]
        A["Next.js 14 (App Router)<br/>React + Tailwind CSS"]
    end
    subgraph Server["Server"]
        B["ASP.NET Core Web API<br/>Clean Architecture + Dapper"]
    end
    subgraph Data["Data"]
        C[("Production Database")]
    end
    subgraph Legacy["Still-Running Legacy Systems"]
        D["Legacy Web Screens"]
        E["C# WinForms Desktop HMS<br/>42 modules, since 2014"]
    end

    A -- "REST / JSON" --> B
    B -- "parameterized SQL" --> C
    D -- "direct writes" --> C
    E -- "direct writes" --> C
```

## 👨‍💻 My Role

**Full-stack developer**, owning features end-to-end:

- Additive schema changes on a **live production database**, never breaking the legacy
  systems still running against it
- REST APIs following Clean Architecture (Domain / Application / Infrastructure)
- The corresponding Next.js / React interface, built for non-technical hospital
  staff and the public
- A security and privacy review of every feature before it goes live

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 14 (App Router), React, Tailwind CSS |
| **Backend** | ASP.NET Core Web API, Clean Architecture, Dapper |
| **Database** | Oracle — the same production database the legacy HMS below writes to |
| **Legacy stack (since 2014)** | C# WinForms, Classic ASP.NET, Oracle |
| **Patterns** | Repository + Unit of Work, lock-and-retry for tables shared with legacy systems |

*The separate Pharmacy POS and Canteen Management systems mentioned above run on
their own SQL Server database — they don't share data with the core HMS/web stack.*

## 📊 Impact at a Glance

| | |
|---|---|
| 🏥 **12 years** | building this hospital's software, 2014–present |
| 🧩 **42-module system** | the majority personally built, in the legacy desktop HMS across 2 branches |
| 🎫 **Tens of thousands** | of live complaint records handled by the rebuilt helpdesk |
| 📢 **Thousands** | of live notices migrated to the new public-facing system |

## 🚀 Modules Delivered

### 📢 Notice & Communication System

<details>
<summary><b>Public notice board, view-tracking, full audit history</b></summary>

- Public, no-login notice board replacing a login-only legacy screen —
  search, date filters, "new" badges tracked per visitor, attachment preview.
- **View-tracking** ("who's seen this") for both staff and public visitors, joined
  against existing device/employee records rather than adding new tracking
  infrastructure.
- **Edit / Close / Reopen with full audit trail** — a new audit table records every
  change (who, when, what the text used to say), restricted to the original author
  or an admin.
- Role-based permissions throughout: only active staff can post, only the author
  or an admin can edit, and view-counting stays correct under concurrent use.
- **SMS/Email communication log** — a searchable, paginated audit view across
  every outbound SMS and email the system sends (appointment confirmations,
  admission requests, automated alerts), with the sending doctor and patient
  resolved onto each record, all-time and daily send/success/failure stats, a
  full-detail view for truncated message bodies, CSV export of the current
  filtered result set, and a per-category volume breakdown.
- **Staff ID-card-ready SMS alert** — notifies a staff member by SMS once their
  printed ID card is ready for pickup. Deliberately built as a manual,
  one-person-at-a-time trigger rather than a background job scanning HR records
  for "card issued" staff, so a routine API restart can never mass-text an old
  backlog; includes a live name/mobile preview before sending and a searchable
  send-history view joined against HR employee records (name, department,
  designation).

</details>

### 🎫 Complaint / Helpdesk System

<details>
<summary><b>Public ticketing, QR verification, print slips, privacy-first design</b></summary>

- Public ticket submission with branch + department routing,
  priority levels, and status lookup by ticket number or QR code.
- **Printable complaint slips** reusing the app's existing letterhead print
  pipeline, with an embedded QR code linking straight to the ticket's live status.
- **Privacy-first public pages**: purpose-built, server-filtered endpoints that
  return only what a visitor needs and never any personal data.
- **Consistent ticket numbering** shared safely between the new app and the legacy
  screens that write to the same records.

</details>

### 📅 Appointment & Consultant Suite

<details>
<summary><b>Booking, a hospital-wide date switch, and a slot-scheduling tool</b></summary>

- **Book Appointment** — walk-in booking rebuilt from a legacy booking
  screen, built to stay write-compatible with it (handles concurrent-insert
  collisions on a table both apps write to); enforces a hard, race-condition-safe
  capacity cap against the generated slot schedule, and flags cross-doctor
  duplicate bookings for staff without blocking them.
- **Patient lookup & admission workflow** — mobile/Patient-ID autofill against
  full appointment history (not just the current day), a same-day "Admit
  Request" action server-enforced to apply only to today's entries, and a
  standalone lookup so staff can verify a patient's claimed booking by phone
  number alone.
- **Duplicate Admit Request prevention** — server-side check blocking a second
  pending admission request for the same patient; a deliberate second pass
  against live data caught two real gaps the first version missed — a
  cancelled request being treated as still "pending", and stray whitespace on
  patient IDs defeating an exact-match comparison and letting 8 real duplicate
  pairs through.
- **Admit Request Summary Report** — a new report page breaking down
  Requested/Admitted/Pending/Cancelled admission requests per doctor per day,
  built for an audience ranging from consulting professors to ward attendants.
- **Focused Admit entry point** — a dedicated `/admit` route for staff who only
  handle admissions, implemented as a thin wrapper reusing the same booking
  component rather than a duplicated page, so a future fix to one applies to
  both.
- **Appointment Date Switch** — a single-row "current booking date" control used
  hospital-wide, redesigned with a complete, append-only audit trail, without
  altering the existing production table.
- **Consultant Time Setup** — mirrors an existing legacy desktop screen: generates
  per-doctor daily appointment slots from a start time, interval, and patient count.
  Replaced the native time-picker's start-time field with an explicit hour/minute +
  AM/PM control after realizing a wide chamber-hours window (9 AM–10 PM) meant a
  correctly-entered 9 AM and an accidentally-left-AM 9 PM both stored as the
  identical 24-hour value, a class of silent data-entry error the existing
  out-of-hours warning couldn't catch.
- **Consultant Management** — admin CRUD mapping hospital staff to the "active
  consultants" used across every booking module; contact details (email, mobile)
  captured here write to the one HR record shared with the rest of the hospital's
  systems, so the data stays usable system-wide instead of becoming a module-local
  duplicate that can drift out of date.
- **SMS notifications** — a reusable, provider-agnostic SMS sending/logging
  service (behind a third-party gateway), triggered on booking confirmation and
  on admission requests; every attempt is logged for traceability, and the
  gateway call is fully isolated so a delivery failure can never turn an
  already-successful booking into a false failure response.
- **Historical list lookup** — staff can pull up and print a past day's
  appointment or admission list for any consultant; the booking form itself is
  made unreachable once a past date is selected, since the write path has no
  date restriction of its own to fall back on.
- **Public Admit Request board** — a no-login page where anyone can submit an
  admission request and check its live status (Pending/Admitted/Cancelled) by
  patient details alone, the same server-filtered privacy approach as the
  other public pages, feeding the same admission queue staff already work from.
- **No-slot daily alert** — a scheduled job emails a consultant automatically if
  no appointment schedule has been generated for them for the day, instead of
  staff finding out only when a patient shows up with no slot available.
- **HR-leave-aware booking** — appointment and admission booking now cross-check
  the hospital's own HR-leave-approval records in real time, blocking a new OPD
  or Admit booking for a consultant on an approved leave day (previously only an
  ad-hoc, manually-marked day off was enforced). A live cross-reference against
  existing bookings, run right after this went live, surfaced one already-booked
  patient colliding with a leave approved after the booking — leading to a
  standing conflict list on the leave-management page so any future case like it
  surfaces on its own instead of needing a manual check. A later hospital-wide
  policy change allowed Admit (never a new OPD booking) to proceed specifically
  on a consultant's last approved leave day; a data check run before shipping it
  found roughly 8% of the past year's approved leaves are single-day, which would
  have silently defeated the entire leave-block if the exception had been scoped
  as "any day of a short leave" instead of "the final day only."

</details>

### 🏠 Staff Portal & Dashboard

<details>
<summary><b>Public staff portal, performance-first dashboard</b></summary>

- Rebuilt the public homepage from a generic marketing template into a real staff
  portal — live OPD/IPD/CAG/CABG counts, module shortcuts and an announcements board,
  with operational data kept behind sign-in.
- Dashboard redesigned for performance: independently-loading cards instead of one
  blocking request, and server-side pagination + infinite scroll so each widget loads
  only the rows it shows.

</details>

### 🛏️ Live Bed Statement

<details>
<summary><b>Public ward/cabin occupancy board, no login required</b></summary>

- Ward/cabin-wise Total/Occupied/Empty bed counts for both hospital branches, read
  live off existing reporting views — a public, no-login page for a quick
  glance, plus a themed version embedded in the authenticated dashboard, both built
  on one shared data-fetching hook instead of duplicating the polling logic.
- Auto-refreshes every 30s without blocking the UI: pauses while the browser tab is
  backgrounded and catches up instantly on refocus; a failed refresh keeps the last
  good data on screen with a stale-data notice, rather than blanking the view.
- A bilingual (Bangla/English), color-coded combined-branch summary stat and a
  consistent "live" indicator are reused across the public page, the dashboard
  page, and the home-page embed, so every surface that shows this data reads as
  one system rather than three different ones.

</details>

### 🎓 ECG Bonanza — Live Conference Quiz

<details>
<summary><b>Standalone real-time quiz tool: QR join, anonymous participants, live leaderboard</b></summary>

- Built a self-contained, conference-ready quiz application end-to-end for a
  medical conference — a login-protected admin side, and fully anonymous
  student / projector views reachable only by a join code or QR, with zero impact
  on the main application's navigation or permissions.
- **Race-free live timing** — every client (admin monitor, projector display,
  each participant's phone) independently computes the current question, phase,
  and remaining time from a single stored start timestamp on each poll; no write
  ever advances the session state, so concurrent polling from dozens of devices
  can never desync or double-fire a transition.
- **Anti-cheat by construction** — the correct answer for a question is never
  present in any response while that question is still live; a dedicated
  adversarial review pass (reviewing my own feature against itself) caught and
  closed a subtler leak where a submission's own response quietly confirmed
  correctness before the round had closed.
- Automatic scoring with a time-based tiebreaker, duplicate-submission and
  re-join handling (a dropped connection resumes the same participant instead of
  being rejected), and a printable results / leaderboard page.
- A **super-admin-gated reset** to wipe all quiz data between events, enforced
  both in the UI and independently on the server, so a forged request from a
  non-admin account is rejected even if the control were somehow reached.

</details>

### 🧩 IT Asset Tracking *(early stage)*

<details>
<summary><b>Phase 1 of a planned, department-agnostic asset registry</b></summary>

- Asset registry UI (Add/Edit/Delete, duplicate-ID validation, searchable
  dropdowns) designed so Department/Category/Branch stay dynamic master data —
  built to be reusable by other departments (Biomedical, Facilities), not
  IT-specific.

</details>

### 📡 IT Network Directory

<details>
<summary><b>Floor-wise IP/PABX reference for IT staff, built on a decade-old internal table</b></summary>

- Found and reused an existing internal table that had quietly been tracking
  IP addresses for years with no API or UI in front of it, instead of creating
  a parallel one — renamed and extended it in place, keeping its ~180 existing
  rows intact.
- Models each branch's actual building layout (separate floor ranges per
  building, one branch with none) as plain configuration rather than new
  schema, so a site-specific structural detail doesn't leak into the database.
- Status-toggle only, no hard delete, consistent with the rest of the system's
  no-destructive-writes convention on production data.

</details>

### 📅 Holiday Calendar & Public Lookup

<details>
<summary><b>Admin-managed holiday calendar feeding a public, no-login lookup page</b></summary>

- **Bulk entry tools** — a weekly-recurrence generator (e.g. every Friday across
  a date range) and a paste-a-list parser accepting several date formats,
  replacing what had been roughly a hundred one-by-one manual entries a year.
- **Provisional-date handling** — moon-sighting-dependent holidays (Eid and
  similar observances) are flagged as provisional with a one-click day-shift
  control, since their gazetted date can move by a day once the moon is
  actually sighted.
- **Copy-to-next-year** — carries forward only the fixed-date holidays (never
  the weekly or moon-dependent ones) into the following year, with duplicate
  detection against whatever's already entered.
- **Public holiday lookup** — a no-login page showing the next upcoming
  holiday with a countdown, served by a dedicated read-only endpoint that
  never exposes the admin view's internal audit fields.
- Default list ordering changed from a flat date sort to "nearest upcoming
  first, then most recent past" — a flat sort was burying what mattered most
  under whichever year happened to have the latest entries.

</details>

### ⚙️ Platform Engineering

<details>
<summary><b>Menu/permissions system, data-access layer, branch master data</b></summary>

- A reusable data-access wrapper that standardises parameter binding across
  admin screens, so every query is built the same safe way.
- Designed a dynamic, database-driven menu + role-permission system so new pages
  can be wired up without a deployment.
- Introduced a proper master-data table for hospital branches, replacing an
  ad-hoc, schema-per-branch convention.

</details>

## 🔒 Engineering & Reliability Highlights

- 🔐 **Privacy by design** — public pages use purpose-built, server-filtered
  endpoints and never return personal data.
- 🕵️ **Review before launch** — every feature gets a dedicated security and privacy
  review (authorization, input validation, data minimisation) before it goes public.
- ⚔️ **Concurrency-safe against legacy systems** — tables written to by both the
  new app and still-running legacy systems use table-level locking plus
  retry-on-collision, instead of assuming exclusive ownership; business
  invariants (like a hard appointment-slot capacity cap) are checked inside
  that same locked transaction so they can never be raced past.
- 🔒 **Additive-only database changes** — every schema change on the live
  production database was designed to never alter or drop an existing column or
  table.
- 🔍 **Root-caused, not patched** — issues are traced to their actual cause and
  fixed there, rather than worked around.
- 🧱 **External-dependency isolation** — the third-party SMS gateway integration
  is wrapped so a delivery failure there can never cascade into a false failure
  on the underlying booking/admission API call.
- 🧮 **Aggregate-query edge cases caught before production** — a reporting query
  that passed every manual test still had two latent failure modes only a
  zero-activity day would expose: a database restriction on mixing a scalar
  subquery with aggregate functions, and an aggregate function silently
  returning null instead of zero when no rows match, either of which would
  have crashed a non-nullable field on the first fully quiet day. Both were
  found and fixed by deliberately testing that edge case, not by waiting for
  it to happen in production.
- 🧭 **Framework behavior verified, not assumed** — a URL-hash-based feature
  flag silently got stuck after client-side navigation, because Next.js's
  router updates history without firing the browser's native `hashchange`
  event; traced to the actual cause and replaced with the router's own
  `useSearchParams()`, which stays in sync on every client-side navigation.
- 🕰️ **Designed for sessions no one remembers to end** — a page that derived
  "today" once at load time would have silently saved new entries under
  yesterday's date for any session left open past midnight; the date and a
  cached "next business day" value now both self-correct in the background,
  without requiring a refresh or logout.
- 🖨️ **Print driven by content-readiness, not a load event** — a hidden-iframe
  print flow relied on the iframe's `load` event to know when to fire; that
  event could arrive before the content was written (a silent no-op) or
  reflect the iframe's own blank starting document instead (a blank printout),
  depending on exactly when the handler was attached. Replaced with an
  explicit wait on the one genuinely asynchronous part — the letterhead image
  — capped by a timeout, so printing can never hang or fire too early. It
  backs every print feature in the app, so the fix applied everywhere at once.
- 🕐 **Date-parsing consistency audited, not assumed** — a date-only string and
  a full timestamp parse differently in JavaScript (UTC vs. local time); a
  days-until calculation mixed both forms and happened to still be correct for
  this hospital's fixed time zone, but only by a comfortable-looking margin.
  Traced by hand rather than left as "correct today, fragile tomorrow," and
  standardized on one parsing path.

## 📝 Note on Scope

> This repository is a **written case study** of work delivered across these
> projects — it does not contain the hospital's source code, real data, or
> internal infrastructure details.

## 🤝 Let's Connect

I'm actively building production software across ERP, HIMS, and accounting
systems — happy to talk about this project, a role, or a new build.

- 💼 **LinkedIn**: [linkedin.com/in/azizulhaquesohel](https://www.linkedin.com/in/azizulhaquesohel/)
- 📧 **Email**: [azizulbcse@gmail.com](mailto:azizulbcse@gmail.com)
- 🐙 **GitHub**: [@azizulbcse](https://github.com/azizulbcse)