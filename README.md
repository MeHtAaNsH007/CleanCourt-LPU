# CleanCourt LPU | UMS-Integrated Food Court Cleanliness System

A 100% serverless, UMS-integrated campus sanitation and property maintenance platform built for **Lovely Professional University (LPU)** using **AWS Amplify**, **AWS Lambda (Python)**, and **Amazon DynamoDB**.

---

## Problem & Solution
Overflowing dustbins and uncleared tables across campus food courts often go unreported or lack structured accountability between students, campus maintenance supervisors, and housekeeping staff using basic keypad phones.

**CleanCourt LPU** bridges this gap without requiring expensive hardware or mobile apps for sanitation workers:
1. **4-Digit Block & Asset Mapping:** Every dustbin and seating table carries a 4-digit campus code (e.g., `3401` for Block 34 Bin 01) mapped directly to its block supervisor and assigned keeper.
2. **Student Live Reporting & Smart Redirection:** Students log in with their LPU UMS credentials, enter the 4-digit asset code, and capture a live camera photo (`+10 Verified Points` for bins, `+5 Verified Points` for tables). Submitting a report flips the asset status to **RED** on the live campus map and immediately guides the student to the nearest **GREEN** (empty) dustbin.
3. **Keypad-Phone Friendly Keeper Verification:** Sanitation keepers log cleared bins on a physical sign-off sheet (`Bin No. + ✓`). Block supervisors verify the sheet on their UMS Admin dashboard and tap **Mark GREEN** to credit student points—or **Reject** fake uploads.

---

## Serverless AWS Architecture
- **Frontend:** Responsive HTML5/CSS3/Vanilla JavaScript hosted on **AWS Amplify**
- **Backend API:** Stateless Python REST handler deployed on **AWS Lambda** (Function URL with CORS)
- **Database:** **Amazon DynamoDB** (`UMS_Directory`, `Assets`, and `Reports` tables)

---

## Anti-Cheat, Gamification & Student Council Governance
- **Strict Anti-Cheat Controls:** Live camera capture enforcement (gallery uploads blocked), 5-minute cooldown between submissions, maximum 5 reports per day, and duplicate prevention on assets already marked **RED**.
- **Escalating Penalties:** Rejected/staged reports incur `-20 Verified Points`, a strike on the student's record, immediate disqualification from that week's rewards, and a permanent semester reward ban upon reaching **4 strikes**.
- **Multi-Spot Combo Bonus:** Reporting 4+ verified spots across multiple bins or zones in a single day unlocks a `+25 Point` Combo Bonus.
- **Weekly Leaderboard & 3-to-1 Badge Crafting:** Top 10 weekly contributors earn tiered badges (`#1 Diamond`, `#2 Gold`, `#3 Silver`, `#4–10 Bronze`). Badges automatically craft upward (`3 Bronze → 1 Silver`, `3 Silver → 1 Gold`, `3 Gold → 1 Diamond`) to determine Student Council leadership eligibility (`Council Executive Lead` / `Council Block Lead`).

---

## Demo Credentials & Test Asset Codes

### UMS Login Accounts
| Role | User ID / Reg. No. | Password | Name |
| :--- | :--- | :--- | :--- |
| **Student** | `12515738` | `Lpu@12515` | Ansh Mehta |
| **Block 34 Supervisor** | `EMP3401` | `Admin@34` | Rajesh Kumar |
| **Chief Maintenance Admin** | `EMP0001` | `Admin@00` | Dr. S. K. Sharma |

### Pre-Seeded Campus Asset Codes
- **`3401`** — Block 34 - Main Entry Dustbin 01 (`+10 pts`)
- **`3402`** — Block 34 - North Food Counter Bin 02 (`+10 pts`)
- **`3403`** — Block 34 - Exit Gate Dustbin 03 (`+10 pts`)
- **`3411`** — Block 34 - Central Seating Table 11 (`+5 pts`)
- **`3601`** — Block 36 - UniMall Food Court Bin 01 (`+10 pts`)

---

## Developer
**Ansh Mehta** (`12515738`)  
B.Tech Computer Science and Engineering (AI & ML) — Lovely Professional University
