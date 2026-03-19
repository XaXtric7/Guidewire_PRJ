# 🚀 GigShield – AI-Powered Parametric Insurance for Gig Workers

**Phase:** 1 (Ideation & Foundation)  
**Status:** Workflows Implemented, Frontend Pending  
**Last Updated:** March 2024

---

## 📌 Overview

**GigShield** is an AI-powered parametric insurance platform designed to protect gig workers—especially food delivery partners—from income loss caused by external disruptions like extreme weather, pollution, or local restrictions.

Unlike traditional insurance, GigShield uses **parametric triggers** to automatically detect disruption events and issue **instant payouts** without requiring manual claims.

---

## 🎯 Problem Statement

Gig workers (e.g., delivery partners) face:

- 🌧️ Income loss due to weather disruptions
- ⏱️ Time-sensitive work affected by external conditions
- 📉 No financial safety net
- 🚫 Complex and slow traditional insurance claims

---

## 💡 Solution

GigShield provides:

- ⚡ Automated claim detection (no paperwork)
- 🤖 AI-assisted risk profiling and fraud detection
- 💸 Instant payouts (within 2 hours)
- 📊 Weekly micro-insurance model aligned with gig income cycles

---

## 👤 Target Persona

### Food Delivery Partners (Zomato / Swiggy)

**Why this segment?**

- High exposure to environmental risks
- Peak earnings coincide with high-risk periods
- Real-time dependency on outdoor mobility

---

## 📖 Persona-Based Scenarios

### 🌧️ Scenario 1: Extreme Weather

- **Persona:** Rajesh, 28, Mumbai
- **Trigger:** Rainfall > 50mm in 3 hours (6–10 PM)
- **Impact:** ₹800–1200 income loss
- **Response:** Auto payout of 70% income

---

### 🌫️ Scenario 2: Severe Air Pollution

- **Persona:** Priya, 32, Delhi
- **Trigger:** AQI > 400
- **Impact:** 4–6 hours lost work
- **Response:** Compensation per hour lost

---

### 🚧 Scenario 3: Local Disruption

- **Persona:** Amit, 25, Bangalore
- **Trigger:** Area curfew / restriction
- **Impact:** ₹1500 daily loss
- **Response:** Location-based payout

---

## 🔄 Application Workflow

### 1️⃣ Onboarding Phase

- Worker registration (platform, location, earnings)
- AI-assisted risk profiling
- Weekly premium calculation
- Policy activation

---

### 2️⃣ Monitoring Phase

- ⏱️ Hourly tracking of:
  - Weather
  - AQI
  - Location accessibility
- Parametric trigger evaluation

---

### 3️⃣ Claim Phase

1. Automatic trigger detection
2. Fraud validation (AI + rules)
3. Claim approval
4. 💸 Instant payout

---

## ⚙️ System Architecture

### A. Onboarding & Risk Assessment

**Inputs:**

- Location
- Platform type
- Weekly earnings
- Work hours

**Processing:**

- Historical weather analysis
- Risk scoring

**Output:**

- Weekly premium (₹50–150)

---

### B. Parametric Monitoring

**Tracked Parameters:**

| Parameter   | Threshold    |
| ----------- | ------------ |
| Rainfall    | >30 mm/hour  |
| Temperature | >42°C / <5°C |
| AQI         | >300         |
| Wind Speed  | >40 km/h     |

---

### C. Automated Claims Logic

```text
IF (Weather > Threshold)
AND (Worker in affected zone ±500m)
AND (Active during working hours)
AND (Policy active)
THEN Trigger Claim
```

---

## 💰 Weekly Premium Model

### Formula

```
Weekly Premium = (Weekly Earnings × Risk Score × Coverage %) / 52
```

### Example

- Earnings: ₹7000
- Risk Score: 0.15
- Coverage: 70%

➡️ Premium ≈ ₹101/week

---

### Risk Factors

- 🌍 Geographic Risk (40%)
- 🌦️ Seasonal Risk (30%)
- 🏙️ Zone Risk (20%)
- 👤 Individual Risk (10%)

---

### Premium Tiers

| Risk Level | Premium  | Coverage |
| ---------- | -------- | -------- |
| Low        | ₹50–75   | 70%      |
| Medium     | ₹76–125  | 70%      |
| High       | ₹126–150 | 70%      |

---

## ⚠️ Payout Constraints (Sustainability)

To ensure long-term viability:

- Max payout per event: ₹500–700
- Max weekly payout: ₹1500
- Target loss ratio: 60–70%

---

## 📊 Parametric Trigger Framework

| Trigger Type | Threshold | Payout    |
| ------------ | --------- | --------- |
| Heavy Rain   | >30 mm/hr | ₹150/hr   |
| Extreme Heat | >42°C     | ₹150/hr   |
| Pollution    | AQI >300  | ₹150/hr   |
| High Winds   | >40 km/h  | ₹150/hr   |
| Zone Closure | Boolean   | ₹1200/day |

---

## 🤖 AI/ML Integration

### 1. Risk Profiling

- AI-assisted analysis of:
  - Weather history
  - Location risk
- Generates personalized premium insights

---

### 2. Fraud Detection

Detects:

- 📍 Location mismatch
- 🔁 Duplicate claims
- ⏰ Invalid timing
- 📊 Abnormal patterns

**Decision Logic:**

- Fraud score >80 → Reject
- 50–80 → Manual review
- <50 → Approve

---

### 3. Role of AI (Refined)

- Used for:
  - Insights
  - Anomaly detection
- Core decisions remain **rule-based** for reliability

---

## 🧠 Smart Advisory Feature (Future Enhancement)

- Predicts upcoming risks
- Suggests:
  - Early work hours
  - Zone switching
  - Policy pause

---

## 🌐 Platform Choice

### Web Application (PWA)

**Why Web-first?**

- No installation barrier
- Faster deployment
- Lower cost
- Works on low-end devices

**Features:**

- Offline access
- Push notifications
- Mobile responsiveness

---

## 🛠️ Tech Stack

### Frontend

- React.js + TypeScript
- Tailwind CSS + shadcn/ui

### Backend

- n8n (workflow automation)

### AI

- OpenAI GPT (via LangChain)

### Database

- n8n Data Tables (MVP)
- PostgreSQL (future)

### APIs

- Weather: OpenWeatherMap
- AQI: IQAir / CPCB

### Payments

- Razorpay

### Notifications

- Twilio / Firebase

### DevOps

- Vercel
- GitHub Actions
- Sentry

---

## 📆 Development Plan

### ✅ Weeks 1–2 (Completed)

- Workflow design
- AI integration
- Parametric triggers
- Database schema

---

### 🚧 Weeks 3–4

- React frontend
- Dashboard
- API integration

---

### 🔜 Weeks 5–6

- Testing
- Optimization
- Documentation
- Demo

---

## 📁 Repository Structure

```
├── README.md
├── workflows/
│ ├── onboarding.json
│ ├── monitoring.json
│ └── claims.json
├── frontend/
├── docs/
└── tests/
```

---

## 📈 Unit Economics (Sample)

- Users: 1000
- Avg Premium: ₹100/week → ₹1,00,000
- Expected Claims: ₹60,000
- Profit: ₹40,000

---

## 🏆 Key Differentiators

- ⚡ Instant payouts
- 🤖 AI-assisted system
- 📅 Weekly micro-payments
- 🔒 Fraud-resistant
- 📊 Transparent triggers

---

## 📊 Success Metrics

### Phase 1

- 100% workflow automation
- Dynamic pricing
- 5+ trigger conditions

---

### Post Launch

- ⏱️ Claim time < 2 hrs
- 🎯 Accuracy > 95%
- 🧾 Onboarding < 5 min

---

## ⚠️ Risks & Mitigation

| Risk           | Mitigation                |
| -------------- | ------------------------- |
| API limits     | Caching + multiple APIs   |
| False triggers | Validation layers         |
| Fraud          | AI + rule checks          |
| Low adoption   | Incentives                |
| Data errors    | Multi-source verification |

---

## 🏛️ Regulatory Consideration

- Will align with **IRDAI guidelines**
- Potential sandbox or insurer partnership model

---

## 🚀 Future Roadmap

- Multi-platform integration (Zomato/Swiggy)
- Expansion to:
  - Ride-hailing drivers
  - Construction workers
- Predictive analytics
- Native mobile app

---

## 📬 Next Steps

1. Pilot with 50 users
2. Financial validation
3. Regulatory consultation
4. Platform partnerships

---

## 📌 Project Info

**Project Name:** GigShield  
**Type:** AI + FinTech + InsurTech  
**Stage:** MVP Development

---
