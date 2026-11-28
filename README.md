# Hypercare Resource Planner

A shift planning dashboard for go-live **hypercare** support, with automatic shift rotation
and shift times in both US and India time zones.

> **Note:** Built at Bristlecone for client US Agribussiness S/4HANA hypercare. The code and
> resource data belong to the company and the client, so this repository describes the
> project only.

---

## 📌 Overview

After go-live, a support team works in two shifts across the US and India for several
weeks. Planning who works which shift each day, and in which time zone, was done by hand in
Excel.

This app reads the roster from Excel and builds the full schedule and a dashboard for each
hypercare phase.

## ✨ Features

- **Three hypercare phases**, each with its own date range and Excel file, and a phase switcher
- **Automatic schedule:** generates every day of the phase from its start and end dates
- **Weekly shift rotation:** each person swaps between S1 and S2 every 7 days, so both
  shifts stay covered
- **Two time zones:** every shift is shown in US Central (CST) and India (IST)
- **Daylight saving aware:** India is 10.5 hours ahead during US daylight saving time and
  11.5 hours otherwise, and the app adjusts the IST times automatically

## 📊 Dashboard

- KPI tiles: total resources, S1 and S2 headcount, US vs offshore, number of modules
- Hypercare progress bar: "Starts in X days", "Day N of M" or "Completed"
- Module coverage matrix: S1/S2 split for each module
- Daily coverage strip: people on each shift per day, with weekends highlighted
- Onsite / offshore split per shift
- Resource directory: search, filters for module, location and shift, and clickable
  email and phone links
- Day-by-day shift grid for every resource

## 🏗️ How It Works

```mermaid
flowchart LR
    A[Phase Excel<br/>Resource Roster<br/>Daily Shift Plan] --> B[Flask app<br/>builds schedule, rotation<br/>and CST / IST times]
    B --> C[Dashboard<br/>Vanilla JavaScript]
```

## 🛠️ Tech Stack

Python · Flask · OpenPyXL · Vanilla JavaScript · HTML/CSS


