## Phase 1: Ideation & Foundation

---

## 1. Requirement Analysis & Persona-Based Scenarios

### Chosen Persona: Food Delivery Partners (Zomato/Swiggy)

**Why Food Delivery?**

- Highest exposure to weather-related disruptions
- Strict time-sensitive deliveries affected by external conditions
- Peak earning hours coincide with extreme weather events (lunch/dinner rushes)
- Real-time dependency on outdoor mobility

### Key Scenarios

#### Scenario 1: Extreme Weather Event

**Persona:** Rajesh, 28, Zomato delivery partner in Mumbai

- **Trigger:** Heavy rainfall (>50mm in 3 hours) during evening peak (6-10 PM)
- **Impact:** Unable to complete deliveries, loses ₹800-1200 for the evening
- **Insurance Response:** Automatic claim triggered, instant payout of 70% lost income

#### Scenario 2: Severe Air Pollution

**Persona:** Priya, 32, Swiggy partner in Delhi

- **Trigger:** AQI exceeds 400 (Severe category)
- **Impact:** Health advisory limits outdoor work, loses 4-6 hours of work
- **Insurance Response:** Parametric trigger activates, compensates for lost hours

#### Scenario 3: Local Disruption

**Persona:** Amit, 25, delivery partner in Bangalore

- **Trigger:** Sudden area curfew due to local unrest
- **Impact:** Cannot access delivery zones, loses full day income (₹1500)
- **Insurance Response:** Location-based validation + instant payout

---

## 2. Application Workflow

### User Journey

┌─────────────────────────────────────────────────────────────┐
│ ONBOARDING PHASE │
├─────────────────────────────────────────────────────────────┤
│ 1. Worker Registration (Platform, Location, Avg. Earnings) │
│ 2. AI Risk Profiling (Weather patterns, Zone risk score) │
│ 3. Weekly Premium Calculation │
│ 4. Policy Activation │
└─────────────────────────────────────────────────────────────┘
↓
┌─────────────────────────────────────────────────────────────┐
│ MONITORING PHASE │
├─────────────────────────────────────────────────────────────┤
│ • Hourly weather monitoring (Rain, Temp, AQI) │
│ • Location tracking (Zone accessibility) │
│ • Parametric trigger evaluation │
└─────────────────────────────────────────────────────────────┘
↓
┌─────────────────────────────────────────────────────────────┐
│ CLAIM PHASE │
├─────────────────────────────────────────────────────────────┤
│ 1. Automatic Trigger Detection │
│ 2. AI Fraud Detection (Anomaly check, Location validation) │
│ 3. Claim Validation │
│ 4. Instant Payout Processing │
└─────────────────────────────────────────────────────────────┘

### Detailed Workflow Components

**A. Onboarding & Risk Assessment**

- Worker submits: Platform type, city, average weekly earnings, work hours
- AI analyzes: Historical weather data, zone risk factors, seasonal patterns
- Output: Personalized weekly premium (₹50-150 based on risk)

**B. Parametric Monitoring**

- Real-time APIs track: Weather conditions, AQI levels, traffic disruptions
- Trigger thresholds:
  - Rain: >30mm/hour
  - Temperature: >42°C or <5°C
  - AQI: >300
  - Wind speed: >40 km/h

**C. Automated Claims**

- No manual claim filing required
- System auto-detects trigger events
- AI validates legitimacy
- Instant payout within 2 hours

---

## 3. Weekly Premium Model

### Pricing Structure

**Base Premium Calculation:**
Weekly Premium = (Average Weekly Earnings × Risk Score × Coverage %) / 52

**Example Calculation:**

- Average weekly earnings: ₹7,000
- Risk score: 0.15 (Mumbai monsoon season)
- Coverage: 70% of lost income
- **Weekly Premium: ₹101**

### Risk Score Factors

1. **Geographic Risk (40%):** Historical weather disruption frequency
2. **Seasonal Risk (30%):** Monsoon, summer, winter patterns
3. **Zone Risk (20%):** Urban density, infrastructure quality
4. **Individual Risk (10%):** Work hours, platform type

### Premium Tiers

| Risk Level | Weekly Premium | Coverage |
| ---------- | -------------- | -------- |
| Low        | ₹50-75         | 70%      |
| Medium     | ₹76-125        | 70%      |
| High       | ₹126-150       | 70%      |

**Why Weekly?**

- Aligns with gig worker payout cycles
- Affordable micro-payments
- Flexibility to opt-in/out weekly
- Matches cash flow patterns

---

## 4. Parametric Triggers

### Trigger Definition

Parametric insurance pays out when predefined external conditions are met, regardless of actual loss proof.

### Our Trigger Framework

| Trigger Type     | Parameter         | Threshold | Payout Formula |
| ---------------- | ----------------- | --------- | -------------- |
| Heavy Rain       | Rainfall (mm/hr)  | >30mm     | ₹150/hour lost |
| Extreme Heat     | Temperature (°C)  | >42°C     | ₹150/hour lost |
| Severe Pollution | AQI               | >300      | ₹150/hour lost |
| High Winds       | Wind Speed (km/h) | >40       | ₹150/hour lost |
| Zone Closure     | Geofence breach   | Boolean   | ₹1200/day      |

### Trigger Validation Logic

IF (Weather_Condition > Threshold)
AND (Worker_Location = Affected_Zone)
AND (Time = Working_Hours)
AND (Policy_Status = Active)
THEN Initiate_Claim()

### Data Sources

- **Weather:** OpenWeatherMap API (free tier)
- **AQI:** CPCB/IQAir API
- **Location:** Mock GPS data / Platform API simulation
- **Zone Status:** Manual flags + news API integration

---

## 5. AI/ML Integration Strategy

### A. AI-Powered Premium Calculation

**Model:** GPT-4 based risk assessment agent

**Input Features:**

- Worker location (city, zone)
- Platform type (Zomato/Swiggy)
- Average weekly earnings
- Historical weather data for location
- Seasonal patterns

**Process:**

1. LangChain agent queries weather API for historical data
2. Analyzes disruption frequency in worker's zone
3. Calculates personalized risk score
4. Outputs structured premium recommendation

**Implementation:**

- Node: `AI Risk Profiler` (LangChain Agent)
- LLM: OpenAI GPT-4
- Tools: Weather API integration
- Output: Structured JSON with premium, risk score, reasoning

### B. AI-Powered Fraud Detection

**Model:** GPT-4 based anomaly detection agent

**Fraud Patterns Detected:**

1. **Location Fraud:** Worker claims disruption but GPS shows different zone
2. **Duplicate Claims:** Multiple claims for same event/time
3. **Pattern Anomalies:** Unusual claim frequency
4. **Timing Fraud:** Claims outside working hours

**Process:**

1. Claim data sent to fraud detection agent
2. Agent analyzes: Location consistency, claim history, trigger validity
3. Cross-references with weather API data
4. Outputs fraud probability score (0-100%)

**Validation Rules:**
IF fraud_score > 80: Reject claim
IF fraud_score 50-80: Manual review
IF fraud_score < 50: Auto-approve

**Implementation:**

- Node: `AI Fraud Detector` (LangChain Agent)
- LLM: OpenAI GPT-4
- Output: Structured validation result with fraud score

### C. Predictive Analytics (Future Enhancement)

- Predict high-risk periods for proactive worker alerts
- Optimize premium pricing based on claim patterns
- Seasonal trend analysis for better risk modeling

---

## 6. Platform Choice: Web Application

**Decision: Web-First Approach**

**Rationale:**

1. **Accessibility:** No app download barrier, works on any device
2. **Development Speed:** Faster MVP deployment
3. **Updates:** Instant updates without app store approval
4. **Cost:** Lower development and maintenance costs
5. **Reach:** Accessible on feature phones via mobile browsers

**Progressive Web App (PWA) Features:**

- Offline capability for policy viewing
- Push notifications for claim approvals
- Mobile-responsive design
- Add to home screen option

**Future:** Native mobile app post-MVP validation

---

## 7. Tech Stack

### Frontend

- **Framework:** React.js with TypeScript
- **UI Library:** Tailwind CSS + shadcn/ui
- **State Management:** React Context / Zustand
- **Maps:** Leaflet.js for location visualization
- **Charts:** Recharts for analytics dashboard

### Backend & Workflow Automation

- **Workflow Engine:** n8n (Low-code automation)
  - Webhook triggers for onboarding
  - Scheduled triggers for weather monitoring
  - AI agent nodes for risk profiling and fraud detection
  - Database operations for policy/claim management

### AI/ML

- **LLM:** OpenAI GPT-4 (via n8n LangChain nodes)
- **Framework:** LangChain for agent orchestration
- **Structured Output:** JSON schema validation

### Database

- **Primary:** n8n Data Table (for MVP)
- **Future:** PostgreSQL for production scale

### APIs & Integrations

- **Weather:** OpenWeatherMap API (free tier)
- **AQI:** IQAir API / CPCB data
- **Payments:** Razorpay (sandbox mode)
- **SMS/Notifications:** Twilio (trial) / Firebase Cloud Messaging

### DevOps

- **Hosting:** Vercel (frontend) + n8n Cloud (workflows)
- **Version Control:** GitHub
- **CI/CD:** GitHub Actions
- **Monitoring:** n8n execution logs + Sentry (error tracking)

---

## 8. Development Plan (6-Week Breakdown)

### ✅ Weeks 1-2: Foundation (Current Phase)

**Completed:**

- [x] Problem analysis and persona selection
- [x] Core workflow design in n8n
- [x] AI risk profiling implementation
- [x] AI fraud detection implementation
- [x] Parametric trigger logic
- [x] Database schema design

**n8n Workflows Built:**

1. **Worker Onboarding Flow**
   - Webhook trigger → AI Risk Profiler → Policy Creation → Database Save
2. **Weather Monitoring Flow**
   - Hourly scheduler → Weather API → Active Policies Check → Claim Trigger
3. **Claim Processing Flow**
   - AI Fraud Detector → Validation → Payout/Rejection → Database Update

### Weeks 3-4: Frontend & Integration

**Goals:**

- [ ] Build React frontend with onboarding form
- [ ] Create policy dashboard for workers
- [ ] Implement claims history view
- [ ] Connect frontend to n8n webhooks
- [ ] Add real-time weather display
- [ ] Build admin analytics dashboard

**Deliverables:**

- Functional web application
- User authentication system
- Responsive mobile design

### Weeks 5-6: Testing & Refinement

**Goals:**

- [ ] End-to-end testing with mock scenarios
- [ ] AI model fine-tuning based on test data
- [ ] Performance optimization
- [ ] Security audit
- [ ] Documentation completion
- [ ] Demo video preparation

**Deliverables:**

- Production-ready MVP
- Test coverage report
- Final presentation deck
- Demo video

---

## 9. Key Differentiators

1. **100% Automated Claims:** No paperwork, no waiting
2. **AI-Driven Personalization:** Premiums tailored to individual risk
3. **Weekly Micro-Payments:** Affordable for daily wage earners
4. **Instant Payouts:** Money in account within 2 hours
5. **Fraud-Proof:** AI validation prevents abuse
6. **Zero Exclusions:** Pure income protection, no health/accident confusion

---

## 10. Success Metrics

### Phase 1 KPIs

- Workflow automation: 100% (onboarding, monitoring, claims)
- AI integration: Risk profiling + Fraud detection operational
- Premium calculation: Dynamic weekly pricing implemented
- Parametric triggers: 5+ weather/environmental conditions

### Future KPIs (Post-Launch)

- Claim processing time: <2 hours
- Fraud detection accuracy: >95%
- User onboarding time: <5 minutes
- Premium affordability: <2% of weekly earnings
- Payout accuracy: 100% for valid triggers

---

## 11. Repository Structure

├── README.md (this file)
├── workflows/
│ ├── n8n-onboarding-workflow.json
│ ├── n8n-monitoring-workflow.json
│ └── n8n-claims-workflow.json
├── frontend/ (Weeks 3-4)
│ ├── src/
│ ├── public/
│ └── package.json
├── docs/
│ ├── api-documentation.md
│ ├── workflow-diagrams.png
│ └── premium-calculation-logic.md
└── tests/ (Weeks 5-6)

---

## 12. Risks & Mitigation

| Risk                    | Impact              | Mitigation                                |
| ----------------------- | ------------------- | ----------------------------------------- |
| API rate limits         | Service disruption  | Implement caching, use multiple providers |
| False positive triggers | Unnecessary payouts | AI validation + manual review threshold   |
| Fraud attempts          | Financial loss      | Multi-layer AI fraud detection            |
| Low adoption            | Business failure    | User education, referral incentives       |
| Weather data accuracy   | Wrong payouts       | Cross-verify multiple data sources        |

---

## 13. Next Steps (Post Phase 1)

1. **User Testing:** Pilot with 50 delivery partners
2. **Financial Modeling:** Validate premium vs. payout sustainability
3. **Regulatory Compliance:** Consult IRDAI guidelines
4. **Partnership:** Approach Zomato/Swiggy for platform integration
5. **Scaling:** Move from n8n Data Table to PostgreSQL

---

## Contact & Team

**Project Name:** GigShield - AI Insurance for Delivery Partners  
**Phase:** 1 (Ideation & Foundation)  
**Status:** Workflows Implemented, Frontend Pending  
**Repository:** [GitHub Link]  
**Demo:** [Coming in Phase 2]

---

**Last Updated:** March 2024  
**Submission Date:** March 20, 2024
This README covers all Phase 1 deliverables:

✅ Detailed requirements with persona scenarios
✅ Complete workflow explanation
✅ Weekly premium model with calculations
✅ Parametric triggers defined
✅ AI/ML integration strategy
✅ Tech stack justification
✅ Development plan
