Here is a complete, fully formatted, professional **README.md** for your **PulseWave** repository. It includes colorful badges, emojis, structured tables, architecture overview, and setup instructions matching your actual FYP documentation.

Copy and paste this directly into your `README.md` file on GitHub:

```markdown
<div align="center">

# 🩸 PulseWave

### AI-Powered Blood Donor Coordination System for Lahore

[![FYP](https://img.shields.io/badge/UMT-Final%20Year%20Project-blue?style=for-the-badge&logo=academia&logoColor=white)](https://www.umt.edu.pk/)
[![BSCS](https://img.shields.io/badge/Degree-BSCS-purple?style=for-the-badge&logo=googlescholar&logoColor=white)](https://www.umt.edu.pk/)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![PostGIS](https://img.shields.io/badge/PostGIS-008000?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgis.net/)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

> **"Less noise, faster commitments, reliable coordination."**

</div>

---

## 📖 Overview

Finding blood for a patient in Lahore usually falls entirely on the family. Relatives call everyone they know and post appeals in WhatsApp groups, often without knowing who is actually free to donate. Messages keep circulating long after the need is over.

**PulseWave** addresses this gap by pairing a **learning-based donor selection method** with an **Android application** that invites donors in controlled waves. Instead of blasting hundreds of people at once, PulseWave estimates who is most likely to accept in time and sends fewer, smarter invitations.

The system ensures request integrity even when replies arrive late, multiple donors accept simultaneously, or the server restarts. PulseWave is a **coordination platform** — it is not a blood bank, and it does not judge whether blood is safe for transfusion.

---

## 🎯 Key Features

| Feature | Description |
| :--- | :--- |
| 🤖 **AI-1: Acceptance Prediction** | Regularised logistic regression estimates the probability that a donor will accept within the response window. |
| 🎲 **AI-2: Contextual Thompson Sampling** | Selects a fixed number of donors per wave while accounting for model uncertainty via approximate Bayesian inference. |
| 🛡️ **AI-3: Monitoring & Fail-Safe** | Tracks predicted vs actual acceptance, calibration, and unknown delivery rates; switches to a strong heuristic if performance drops below threshold. |
| 🌊 **Wave-Based Invitations** | Donors are invited in small waves to reduce disturbance and conserve volunteer goodwill. |
| 🔄 **Transactional Commitments** | Handles simultaneous acceptances, late replies, cancellations, and server restarts without double-booking. |
| 🔗 **Live Status Page** | A shareable link showing the real-time status of a request. |
| 📱 **Android App (Flutter)** | Separate screens for donors, requesters/caregivers, and coordinators. |
| 🔔 **Push Notifications** | Firebase Cloud Messaging for timely donor alerts. |
| 📍 **Location-Aware** | Uses PostgreSQL + PostGIS to estimate travel time and filter nearby candidates. |
| 🌐 **Bilingual UI** | Supports English and Urdu with simple area-based search. |

---

## 🏗️ System Architecture

PulseWave is built in layers:

```text
┌──────────────────────────────────────────────────────────────┐
│  Flutter Android App  │  Coordinator Interface  │ Status Page │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│                     FastAPI Backend                          │
│   Request States │ Candidate Filtering │ Selection Policy    │
│   Acceptance Transactions │ Outbox Worker │ Wave Management  │
└───────┬──────────────────────────────┬───────────────────────┘
        │                              │
┌───────▼─────────┐            ┌───────▼──────────────┐
│ PostgreSQL +    │            │ Learning Component   │
│ PostGIS         │            │ (Logistic Regression │
│ (Operational &  │            │  + Thompson Sampling │
│  Location Data) │            │  + Monitoring)       │
└─────────────────┘            └──────────────────────┘
        │
┌───────▼──────────────────────────────────────────────────────┐
│  Firebase Cloud Messaging  │  Phone OTP  │  Routing Service   │
└──────────────────────────────────────────────────────────────┘
```

### Request Lifecycle
1. A request is submitted and saved with an **outbox entry** in a single transaction.
2. A worker filters candidates and applies the **selection policy**.
3. Invitations are sent via **Firebase Cloud Messaging**.
4. Each response updates **commitments transactionally**.
5. The system then sends another wave, pauses, finds a replacement, or closes the request by expiry or completion.

---

## 🧪 Research & Experiments

PulseWave is a **research + product** FYP. Our experiments compare **six selection schemes** at **15, 30, and 60-minute** windows:

- Number of requests that reach their **commitment target**
- Number of **invitations used**

### Simulators
- **Simulator A** — used for training and tuning.
- **Simulator B** — written independently with nonlinear behaviour, correlated unavailability, and different delays; used strictly for **testing**.

We also test:
- 🧊 **Cold-start donors** (no history)
- 📉 **Calibration** (Brier score + calibration plots)
- 🧱 **Server restarts & simultaneous acceptances**

> If the learned method does not outperform a simpler baseline, we will adopt the simpler method and report it honestly.

---

## 🧰 Tech Stack

| Layer | Technology |
| :--- | :--- |
| 📱 Mobile App | Flutter (Dart) |
| ⚙️ Backend | FastAPI (Python) |
| 🗄️ Database | PostgreSQL + PostGIS |
| 🧠 AI / ML | NumPy, SciPy, scikit-learn, pandas |
| 🔔 Notifications | Firebase Cloud Messaging (FCM) |
| 🔐 Auth | Phone OTP |
| 🗺️ Routing | Travel-time routing service (distance fallback) |
| 🔧 Version Control | Git + GitHub |
| 📋 Project Management | Jira, Slack |

---


## 🚀 Getting Started

### Prerequisites
- Flutter SDK (latest stable)
- Python 3.10+
- PostgreSQL 14+ with PostGIS extension
- Firebase project (for FCM)
- OTP service credentials

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/PulseWave.git
cd PulseWave
```

### 2️⃣ Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env          # Add DB, FCM, OTP keys
uvicorn app.main:app --reload
```

### 3️⃣ ML / Simulator Setup
```bash
cd ml
pip install -r requirements.txt
python experiments/run_benchmark.py
```

### 4️⃣ Flutter App Setup
```bash
cd mobile_app
flutter pub get
flutter run
```

---

## 🧭 Project Scope

### ✅ Included
- Android prototype for Lahore (donor, requester, coordinator)
- Emergency and planned blood requests
- Wave-based invitations with replacements
- Shareable live status page
- Two independent simulators and benchmarking
- Privacy controls and real-device testing
- *(If time allows)* UMT blood society pilot, SMS backup, opt-in Trusted Circles

### ❌ Out of Scope
- Nationwide service or live blood stock
- Booking/eligibility checks for individual patients
- Suggesting alternative blood groups
- NADRA record access, fraud detection, demand prediction
- Public donor maps, call masking, chat, incentives
- iOS app and full reinforcement learning

---

## 🛡️ Ethics & Privacy

- Donors can **ignore or decline** any invitation with **no penalty**.
- Availability settings, cooldown periods, and contact-sharing preferences are respected.
- **No public rankings or rewards** that might pressure someone to donate.
- New donors start with **neutral history values**, and their results are reported **separately**.
- We do **not** collect clinical histories.
- Consent is taken for data collection and separately for sharing contact details.
- All learned results from synthetic data are presented as **simulation results**, not real-world claims.

---

## 👥 Target Users & Beneficiaries

| User | Role |
| :--- | :--- |
| 🧑‍⚕️ **Patients / Caregivers** | Submit blood requests for themselves or patients without smartphones |
| 🩸 **Volunteer Donors** | Receive wave invitations and accept/decline |
| 🛠️ **Coordinators** | Review reports, manage requests, close old appeals |
| 🏥 **Blood Services** | Indirect benefit from improved attendance (no clinical endorsement claimed) |

---

## 📊 Evaluation Metrics

- ✅ Share of requests reaching **commitment target**
- 📨 Number of **invitations sent**
- ⏱️ **First acceptance time**
- ❌ Cancellations & unfulfilled requests
- 📈 **Calibration** (Brier score, calibration plots)
- 🧊 **Cold-start performance**
- 🔁 Robustness under **server restarts & simultaneous acceptances**

---

## 🗓️ Development Methodology

- **Agile Scrum** — two-week iterations over eight months
- **Jira** — product backlog & sprint tracking
- **Slack** — team communication
- **GitHub** — version control, branches per sprint, commit traceability to PB-IDs

---

## 🔗 Related Work

- **PSCA Virtual Blood Bank** (15 helpline/app) — large registry, manual matching, no live per-request status
- **EBlood Pakistan v2.0.0** — CNIC + OTP verified, public request list, no ranking, no requester-side acceptance count
- **redlife.pk** — not tested in depth; no claims made
- **Traditional channels** — phone calls & social media with manual follow-up

---


**Department of Computer Science**  
**School of Systems and Technology**  
**University of Management and Technology (UMT), Lahore**

---

<div align="center">

### ⚠️ Disclaimer
PulseWave is an **academic Final Year Project** developed at UMT. It is a coordination tool only and does **not** provide medical advice, blood safety judgements, or clinical guarantees. All learned results are based on synthetic simulation data.

**Made with ❤️ and ☕ in Lahore, Pakistan 🇵🇰**

</div>
```

---
