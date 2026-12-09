<div align="center">

# ♻️ EcoSync

### Smart Waste & Circular Economy Operating Network

**Academic Capstone Proposal · Smart Municipal Waste Management Concept Proposed for Bhopal Municipal Corporation (BMC)**

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React 19](https://img.shields.io/badge/Frontend-React%2019-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Accessibility](https://img.shields.io/badge/Accessibility-WCAG%202.2%20AA-009B70?style=for-the-badge)](https://www.w3.org/WAI/standards-guidelines/wcag/)
[![Tests](https://img.shields.io/badge/Tests-110%20Passed-brightgreen?style=for-the-badge)](backend/tests/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<p align="center">
  <a href="#-executive-summary">Executive Summary</a> •
  <a href="#-the-best-of-ecosync-core-innovations">Core Innovations</a> •
  <a href="#-multi-role-portals">Portals</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-digital-accessibility-wcag-22-level-aa">Accessibility</a> •
  <a href="#-quickstart-guide">Quickstart</a> •
  <a href="#-demo-credentials">Demo Accounts</a> •
  <a href="#-testing--verification">Testing</a>
</p>

---

</div>

> [!NOTE]
> **Academic Project Disclaimer:**
> **EcoSync is an academic college project proposal and proof-of-concept prototype.** It is designed for educational and demonstration purposes to model smart municipal waste collection and circular economy operations for Bhopal. It is **not** an official platform of, nor is it endorsed, owned, or operated by, the Bhopal Municipal Corporation (BMC), BSCDCL, or CPCB.

---

## 📌 Executive Summary

**EcoSync** is an academic smart-city operating system proposal designed as a college capstone project for the **Bhopal Municipal Corporation (BMC)** across all **85 wards (Zones 1–14)**. It bridges **14,000+ households**, municipal collection drivers, certified Material Recovery Facilities (MRFs), and city administrators into a single unified operating network.

Designed to eliminate unverified landfill dumping at the Adampur Chhawani site, EcoSync replaces legacy paper manifests with:

* **Sub-second GPS vehicle tracking** and automated proximity alerts.
* **Point-of-collection digital weighment** calibrated to Central Pollution Control Board (CPCB) standards.
* **Closed-loop scrap marketplace trading** that mints transparent Extended Producer Responsibility (EPR) credits.
* **Gamified civic incentives** that reward source-segregation with property tax rebates.

---

## 🌟 The Best of EcoSync (Core Innovations)

```mermaid
stateDiagram-v2
    [*] --> Scheduled: 1. Pickup Booked (Citizen Portal)
    Scheduled --> Assigned: 2. Driver & Vehicle Allocated (Dispatch Engine)
    Assigned --> EnRoute: 3. Daily Sector Sweep Started (GPS Live)
    EnRoute --> NearYourDoor: 4. Proximity Alert (< 300m / Next in Queue)
    NearYourDoor --> Arrived: 5. Vehicle At Household Gate
    Arrived --> Collected: 6. Digital Weighment & Verification (Receipt Issued)
    Collected --> [*]: Diverted to MRF / Aerobic Composting Pit
```

### 1. 🚛 Live GPS Telemetry & Proximity Notification Engine

* Sub-second vehicle tracking visualized via **Leaflet GIS** and OpenStreetMap.
* Automated **proximity alerts** trigger when the municipal vehicle is within **300 meters** of the resident's doorstep, prompting households to bring out segregated bins.
* Accessible text alternative (`aria-live="polite"`) providing spoken telemetry (speed, route, driver name, ETA) for visually impaired and low-bandwidth users.

### 2. 🔄 6-Stage Collection Lifecycle & Verification

* Every pickup progresses through an auditable, six-stage state machine:
  $$\text{Scheduled} \longrightarrow \text{Assigned} \longrightarrow \text{En Route} \longrightarrow \text{Near Your Door} \longrightarrow \text{Arrived} \longrightarrow \text{Collected}$$
* Doorstep collection drivers verify segregation and log net kilogram weights using calibrated digital scales, generating immediate SMS receipts.

### 3. ⚖️ Standardized 4-Stream Waste Sorting

* **Green Stream (Wet Organic):** Food scraps, fruit/vegetable peels, garden cuttings; routed to decentralized aerobic composting.
* **Blue Stream (Dry Recyclables):** PET bottles, HDPE plastics, cardboard, metal cans, glass; routed to certified recovery hubs.
* **Red Stream (Domestic Hazardous):** Expired pharmaceuticals, paint solvents, chemical containers; routed to industrial containment.
* **Purple Stream (E-Waste):** Circuit boards, batteries, chargers, mobile electronics; high-yield recovery with auditable EPR minting.

### 4. 🧮 Interactive Circular Rewards Calculator

* Citizens simulate waste streams, weights ($1 - 50\text{ kg}$), and segregation quality on the public portal.
* Automatically computes:
  * **Earned EcoPoints:** Base $50\text{ pts}$ + weight bonus ($5\text{ pts/kg}$, capped at $50\text{ pts}$) $\times 1.2$ streak multiplier.
  * **Carbon Offset ($\text{kg CO}_2\text{e}$):** Evaluated via EPA WARM v15 landfill avoidance factors ($1.1\text{ to }5.2\text{ kg CO}_2\text{e/kg}$).
  * **Direct Cash Value:** Live Bhopal scrap benchmark payout estimates.

### 5. 📈 Live Scrap Price Board & EPR Credit Ledger

* Real-time benchmark price board for secondary commodities across Bhopal (PET, HDPE, Cardboard, Aluminium, Copper, E-Waste).
* Seven-day trend indicators with verified local MRF buyer tags.
* Brand producers and packaging manufacturers generate verifiable CPCB-compliant EPR credit certificates to satisfy statutory ESG obligations.

### 6. 📡 Zero-Drop Offline PWA for Dense Alleyways

* Driver application runs as a **Progressive Web App (PWA)** backed by an **IndexedDB** queue.
* Drivers navigating Bhopal's narrow, signal-dead alleyways log collections without interruption; all actions queue client-side and synchronize automatically upon reconnect with SHA-256 server idempotency.

### 7. 🎁 Dual Closed-Loop Rewards (Citizen Perks & Swachhata Mitra Incentives)

* **Login Rewards:**
  * **3-Tier Progression:** Bronze ($0-499\text{ pts}$), Silver ($500-1,999\text{ pts}$, zero dispute flags), and Gold ($2,000+\text{ pts}$).
  * **Municipal Public Rebates:** Verified redemption for **$5\% - 10\%$ BMC Annual Property Tax Rebates**, Bhopal Metro (Bhoj Metro) ₹250 travel passes, free $10\text{ kg}$ decentralized organic compost bags, and MPPKVVCL green electricity bill credits.
  * **Streak Protection:** $1.2\times$ clean segregation multiplier with automated 72-hour dispute appeal buffers.
* **Driver Performance Pay & Welfare:**
  * Performance-linked civic bonuses: **₹50 on-time morning sweep bonus**, **₹10 per verified digital scale log**, **₹150 weekly green speed / VRP fuel efficiency bonus**, and **₹500 monthly Ward Cleanliness Champion award**.
  * Integrated with **Direct Benefit Transfer (DBT)** to driver bank accounts and **Swachhata Mitra Suraksha Bima** (₹5,00,000 cashless healthcare coverage at AIIMS Bhopal).

### 8. 📰 Civic Knowledge Blog & 13-Point Smart-City FAQ Engine

* **Blog & Municipal Updates:** Educational articles on 4-stream kitchen sorting, Bhopal's 45 new zero-emission electric tippers, Arera Colony compost diversion case studies, and CPCB EPR regulatory guidelines.
* **Accessible FAQ Section:** WCAG 2.2 AA compliant accordion addressing project proposal scope, simulation mechanics, Legal Metrology scale calibration, citizen tax rebates, driver safety, and public helpline access.

### 9. 🚀 Smart-City Innovation Roadmap (Coming Soon Features)

* **AI Contamination Camera Pre-Scan:** 3-second on-device computer vision check validating household bins before collection.
* **Bhopal Metro NFC Tap-to-Ride:** Direct contactless conversion of EcoPoints into Bhoj Metro transit balances.
* **IoT Ultrasonic Smart Bin Sensors:** Real-time solar-assisted community bin fill-level alerts sent to nearest collection tippers.
* **Adampur Chhawani Bio-CNG Credits:** Converting household wet organic waste into direct discounts on piped gas and cooking cylinders.
* **RWA Community Green Pools:** Society-level point aggregation unlocking matching municipal park development grants.

### 10. 🎯 Smart Civic Delight & Field Optimization Features

* **WhatsApp "Alert My Colony" Link:** 1-click sharing of real-time collection vehicle arrival ETA directly to neighborhood and RWA WhatsApp groups.
* **Swachh Bharat & Swachh Bhopal Municipal Slogan Showcase:** Prominent landing page civic banner showcasing civic and environmental awareness slogans with tricolor accents.
* **"Skip Today's Sweep" Advance Notice:** Households out of town or generating zero waste notify drivers in advance, saving vehicle route fuel and idling while preserving their $1.2\times$ EcoPoints streak.
* **Client-Side Photo Compression:** Native in-browser canvas compression reducing 4–12 MB field camera photos to ~150 KB (95% bandwidth saved), ensuring instant upload over 2G/3G connections.
* **Morning Collection Alarm & Web Audio Chime:** Scheduled daily morning alert (07:15 AM) with pleasant 2-tone melodic chime and desktop/phone notification.
* **🌙 Dark Mode / Night Shift Theme:** Full class-based dark theme toggle integrated into the navbar and citizen header for evening and night market sanitation shifts.

---

## 👥 Multi-Role Portals

```
┌────────────────────────────────────────────────────────────────────────┐
│                        EcoSync Operating Grid                          │
└───────┬───────────────────┬───────────────────┬──────────────────┬─────┘
        │                   │                   │                  │
        ▼                   ▼                   ▼                  ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐   ┌──────────────┐
│  Citizen     │    │  Driver      │    │  Recycler    │   │  Municipal   │
│  Hub         │    │  PWA         │    │  MRF Desk    │   │  Command     │
└──────────────┘    └──────────────┘    └──────────────┘   └──────────────┘
```

| Portal | Core Capabilities | URL Route |
| :--- | :--- | :--- |
| **🏠 Login** | Modern sidebar navigation, 6-stage collection progress tracker, on-demand doorstep booking, missed pickup emergency filing, EcoPoints green wallet, housing society (RWA) leaderboards, and geo-tagged grievance resolution. | [`/dashboard/user`](http://localhost:5173/dashboard/user) |
| **🚛 Driver PWA** | Turn-by-turn stop sequencing, digital scale weighment logging across 4 waste streams, offline-first IndexedDB background queue, and daily route performance analytics. | [`/dashboard/driver`](http://localhost:5173/dashboard/driver) |
| **♻️ Recycler MRF Desk** | Facility rate-card publisher, public scrap price board updater, citizen lot intake verification, and digital CPCB Extended Producer Responsibility (EPR) certificate minting. | [`/dashboard/recycler`](http://localhost:5173/dashboard/recycler) |
| **🏛️ Municipal Command Desk** | Comprehensive city command dashboard covering all 85 wards, Nearest-Neighbor Vehicle Routing Problem (VRP) fleet dispatch, live GIS telematics, spatial complaint heatmaps, and aerobic compost batch oversight. | [`/dashboard/admin`](http://localhost:5173/dashboard/admin) |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph UI["Frontend Layer (React 19 · Vite · TypeScript · Tailwind CSS)"]
        A["Public Platform (EcoNav · Calculator · Price Board · Blog · FAQ)"]
        B["Login (Sidebar · 6-Stage Tracking · Green Wallet)"]
        C["Driver PWA (Offline IndexedDB · Weighment Scales)"]
        D["Recycler MRF Desk (Price Board · EPR Ledger)"]
        E["Municipal Command Desk (ICCC · VRP Dispatch · Heatmaps)"]
        F["WCAG 2.2 AA Accessibility Engine (Zustand Store)"]
    end

    subgraph API["FastAPI Backend Architecture (Python 3.11)"]
        G["REST API & WebSocket Telemetry Gateway"]
        H["Security Layer (JWT · Phone OTP · Rate Limiter)"]
        I["VRP Fleet Optimization Engine (Nearest-Neighbor)"]
        J["Gamification & Civic Rebates Engine"]
        K["CPCB Legal Metrology & EPR Validator"]
    end

    subgraph DB["Storage & GIS Infrastructure"]
        L[("PostgreSQL / SQLite Database")]
        M["Leaflet GIS & OpenStreetMap Engine"]
        N["Service Worker & Client-Side IndexedDB Store"]
    end

    UI <--> API
    API <--> DB
    C <--> N
```

---

## ♿ Digital Accessibility (WCAG 2.2 Level AA)

EcoSync treats accessibility as a foundational requirement:

* **High Contrast Mode:** Dedicated $>7:1$ contrast ratio with sharp boundaries and zero reliance on color alone.
* **Scalable Typography:** Four proportional tiers (`sm`, `base`, `lg`, `xl`) utilizing scalable `rem` units without layout clipping.
* **Screen Reader Optimization:** Semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<ol>`), ARIA live regions (`aria-live="polite"`), and non-visual text alternatives for GIS maps and telemetry.
* **Keyboard Navigation:** Universal focus management (`:focus-visible`), logical tab indexing, skip-to-content links (`.skip-link`), and escape key dismissals.
* **Motor Accessibility:** Touch targets calibrated to $\ge 44 \times 44\text{ CSS pixels}$ with generous interactive spacing.

---

## 🎨 Design System & Visual Tokens

The platform implements an 8px spacing system inspired by modern enterprise SaaS:

| Design Token | Hex Code | Purpose |
| :--- | :--- | :--- |
| **Primary Green** | `#009B70` | Primary branding, buttons, active states, progress indicators |
| **Deep Green** | `#006B4F` | Hover accents, section headers, badges |
| **Dark Navy** | `#101828` | High-contrast text, primary headings, dark surfaces |
| **Secondary Text** | `#475467` | Supporting body copy, metadata labels |
| **Background** | `#F7F9FC` | Clean civic background tone |
| **Card Background** | `#FFFFFF` | Elevated surfaces, modals, popovers |
| **Border Neutral** | `#E4E7EC` | Standard container outlines |
| **Light Green** | `#EAFBF4` | Soft pill badges, selection highlights |

---

## 🚀 Quickstart Guide

### Prerequisites

* **Node.js** (v18+ recommended) & **npm**
* **Python** (v3.11+)

---

### 1. Backend Setup

```bash
# Navigate to the backend directory
cd backend

# Create and activate Python virtual environment
# Windows (PowerShell):
python -m venv venv
.\venv\Scripts\activate

# Linux / macOS:
# python3 -m venv venv
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Start the API server
uvicorn app.main:app --reload --port 8000
```

> **API Server:** [`http://localhost:8000`](http://localhost:8000)  
> **Interactive Swagger Documentation:** [`http://localhost:8000/docs`](http://localhost:8000/docs)

---

### 2. Frontend Setup

```bash
# In a new terminal, navigate to the frontend directory
cd frontend

# Install dependencies
npm install

# Start Vite development server
npm run dev
```

> **Web Application:** [`http://localhost:5173`](http://localhost:5173)

---

## 🔑 Demo Credentials

To populate your local environment with representative Bhopal municipal wards, collection vehicles, scrap rate cards, and users, run the database seeder:

```bash
cd backend
python seed_dev.py
```

Log in using any of the seeded credentials on the [Login Screen](http://localhost:5173/login):

| Persona | Email | Phone Number | Password | Target Dashboard |
| :--- | :--- | :--- | :--- | :--- |
| **Citizen** | `aarav@citizen.org` | `9876543210` | `password123` | [`/dashboard/user`](http://localhost:5173/dashboard/user) |
| **Driver** | `rajesh.driver@ecosync.org` | `9876543211` | `password123` | [`/dashboard/driver`](http://localhost:5173/dashboard/driver) |
| **Recycler** | `vikram.malhotra@recycler.org` | `9876543212` | `password123` | [`/dashboard/recycler`](http://localhost:5173/dashboard/recycler) |
| **Municipal Admin** | `admin@ecosync.org` | `9876543213` | `password123` | [`/dashboard/admin`](http://localhost:5173/dashboard/admin) |

> **Development OTP Bypass:** When testing phone-based authentication in development mode, use code **`1234`** for instant verification.

---

## 🧪 Testing & Verification

EcoSync includes automated verification across both backend and frontend environments:

### Backend Test Suite (110 Tests)

```bash
cd backend
pytest tests/ -v
# Result: 110 passed (100% pass rate)
```

### Frontend Production Build & Typecheck

```bash
cd frontend
npm run build
# Result: 0 errors, built in ~11s
```

### Static Analysis & Linter

```bash
cd frontend
npm run lint
# Result: 0 errors
```

---

## 📍 Public Directory Reference & Simulated Coverage

* **Bhopal Municipal Corporation 24/7 Waste Control Room:** `1800-233-0014`
* **City Civic Helpline:** `155304`
* **Control Room Email:** `controlroom@bhopalcorp.gov.in`
* **Central Processing Site:** Adampur Chhawani Integrated Solid Waste Processing Plant, Bhopal, Madhya Pradesh
* **Civic Coverage:** All 85 BMC Wards across Zones 1–14

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
