# TripOS Eternity

**Lifetime Multi-Trip & Family Finance Planner**

TripOS Eternity is a single-page web application designed for managing group travel finances—supporting both **Multi-Family** trips (rolling member shares up to family units and transaction handlers) and **Individual / Friends** trips[cite: 1]. It includes expense tracking, central cash pool and advance management, final settlement reconciliation, itemized passbooks, trip itineraries, checklists, a passenger booking directory, Excel (`.xlsx`) exports, and Firebase cloud sync[cite: 1, 3, 4].

---

## Key Features

### 1. Home & Analytics
* **Trip Overview & Budget Tracking:** Displays trip dates, duration, destination, group mode, designated Money Manager, and overall budget utilization[cite: 1].
* **Financial KPIs:** Tracks **Total Spent**, **Pool Collected**, **Available Pool Liquidity**, and **Active Roster** averages[cite: 1].
* **Interactive Charts:** Category-wise and cash-vs-bank expense breakdowns powered by Chart.js[cite: 1].
* **Group Snapshot:** Live credit, consumption, and net balance overview per family or participant[cite: 1].

### 2. Smart Expense Tracker
* **Flexible Split Modes:** Split bills **equally by selected members** (automatically rolled up to each family unit), by **exact ₹ amounts**, or by **percentage (%)**[cite: 1].
* **Funding & Payment Modes:** Track whether a bill was paid from the **Central Cash Pool** or **Out-of-Pocket**, along with **Cash**, **Bank / UPI**, or **Split (Cash + Bank)** payment portions[cite: 1].
* **Search, Filter & Sort:** Filter by keyword, category (`Travel`, `Stay`, `Food`, `Activities`, `Shopping`, `Misc`), or payer, and sort by date, amount, category, or payer[cite: 1].
* **Receipt Thumbnails:** Attach compressed receipt/bill images directly to expenses[cite: 1].

### 3. Cash Pool, Advances & Transfers
* **Central Money Manager Vault:** Record **Pool Deposits** (inflows from members/families), **Pool Advances** (funds sent from the pool for bookings), and **Member-to-Member** transfers[cite: 1].
* **Cash vs. Bank Tracking:** Monitor physical cash with the manager, bank/UPI balance, unspent advances held by members, and internal **Cash ↔ Bank** transfers[cite: 1].
* **Account-Wise Credits:** View pool deposits, bills paid, and advance usage per family or member[cite: 1].

### 4. Final Settlement & Itemized Passbooks
* **Zero-Variance Reconciliation:** Automatically calculates net credits, consumption, and net balances routed through the designated Money Manager[cite: 1].
* **Settlement Recording & Account Closure:** Record full or partial settlements/refunds, copy WhatsApp-ready settlement summaries or itemized passbooks, and mark settled accounts as closed[cite: 1].
* **Multi-Sheet Excel Export:** Export a 6-sheet `.xlsx` workbook via SheetJS covering settlements, expenses, pool/advances, booking directory, family passbooks, and cash/bank balances[cite: 1].

### 5. Itinerary, Checklist & Booking Directory
* **Day-by-Day Itinerary:** Schedule stops by day, date, time, category, booking status (`Planned`, `Booked`, `Completed`), estimated cost, and notes[cite: 1].
* **Group Checklist:** Add, assign, and check off packing or pre-trip tasks[cite: 1].
* **Booking Directory:** Store passenger names, ages, genders, phone numbers, and IDs (with privacy masking toggle and one-click copy for bookings)[cite: 1].

### 6. Multi-Trip Workspace, Archiving & Sync
* **Multiple Trips:** Switch between trips or create new ones from saved contacts or manual entries[cite: 1].
* **Trip Archiving:** Mark completed trips as read-only to preserve records, and reopen them if edits are needed[cite: 1].
* **Cloud Sync, Sync Codes & JSON Backups:** Syncs automatically via Firebase Authentication and Realtime Database, with manual **Sync Code** copy/paste and `.json` backup/restore support[cite: 1, 4].

---

## Tech Stack
* **Frontend:** HTML5, Tailwind CSS, custom CSS, and vanilla JavaScript[cite: 1]
* **Libraries:** Chart.js, SheetJS (`xlsx`), Phosphor Icons, and Inter font[cite: 1]
* **Backend / Sync:** Firebase Authentication & Firebase Realtime Database + `localStorage`[cite: 1, 4]

---

## Setup & Usage
1. Host `index.html` on a static web server or GitHub Pages (recommended over `file://` for ES module and Firebase Auth compatibility)[cite: 1, 4].
2. Sign in with your Firebase email and password on the login screen to unlock cloud sync[cite: 4].
3. Select or create a trip, configure your roster and Money Manager, and start logging expenses, pool entries, itinerary stops, and checklist items[cite: 1].
