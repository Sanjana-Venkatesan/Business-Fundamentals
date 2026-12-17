# Project Case Studies

This README covers three projects on campus room booking, merchant payments strategy and insurance vendor management. All three were completed as five-person group coursework (Team 08). The outcomes are proposals and analyses, not shipped products or measured results.

| Case | Core question | Recommendation |
| --- | --- | --- |
| [Unified Room Booking](#1-unified-room-booking-iiit-hyderabad) | Why is booking a room on campus so unreliable? | One booking portal with door-side status panels |
| [Paytm Merchant Margins](#2-defending-paytms-merchant-margins) | How can margins be defended as payments hardware commoditises? | A merchant software suite with high switching costs |
| [Insurer Claims Vendors](#3-claims-vendor-strategy-for-a-health-insurer) | How should an insurer pay for speed, not only claims processing? | Multiple TPAs, outcome-based SLAs, stronger exit rights |

---

## 1. Unified Room Booking, IIIT Hyderabad

📄 [View the deck](CCPPresentation.pdf)

**Problem.** Room permissions run through separate channels with no shared view. This leads to unclear availability, unclear approval paths and double bookings. The central insight: this is a coordination problem, not a room shortage.

**Users affected.** The problem affects professors, teaching assistants, student clubs, admin staff and visiting speakers.

**Approach**
- Voice-of-customer statements were grouped into four themes: visibility, process clarity, conflict prevention and accountability.
- Kano analysis separated basic expectations from delighters.
- Conjoint analysis ranked the attributes as follows: conflict handling (34.1%), availability view (27.9%), approval time (25.6%), booking channel (12.4%).
- A House of Quality translated user needs into engineering priorities.

**Solution.** The proposed portal offers institute sign-in, live availability, a single request form, one-click approval and automatic conflict blocking. A QR-enabled door panel shows room status, and no-shows release the room.

**Prioritisation.** Overlap rejection (27.1%) and availability sync speed (25.7%) lead the build. Targets are zero double bookings and updates within 5 seconds (10 seconds maximum).

**Validation plan.** The riskiest assumption is that at least 60% of Block X bookings will move to the portal within four weeks. A Wizard-of-Oz test (QR form, public calendar, manual operation) checks this before any build.

| Week-4 portal share | Decision |
| --- | --- |
| 60% or more | Persevere |
| 30% to under 60% | Iterate and retest |
| Under 30% | Pivot to an approver-side tool |

---

## 2. Defending Paytm’s Merchant Margins

📄 [View the report](Defending%20Merchant%20Margins%20for%20paytm.pdf)

**Problem.** Paytm’s merchant revenue is exposed to cheaper rival hardware, zero-MDR rules and lenders going directly to merchants. Loyalty rests mainly on a device that is easy to replace.

**Goal.** The aim is to raise switching costs over three to five years without taking on new regulatory or balance-sheet risk.

**Options assessed**

| Option | Verdict | Reason |
| --- | --- | --- |
| Multi-rail payment continuity | Rejected | Improves resilience but adds no revenue or lock-in |
| Voice-AI hardware upgrade | Rejected | High capital cost, noisy shop environments, price-sensitive merchants |
| Merchant software suite | **Selected** | Recurring revenue and deeper workflow lock-in with low hardware spend |

**Product bet.** Turn the Soundbox from a payment speaker into a business control centre with a digital ledger, GST-ready reconciliation, inventory tools and AI-driven loyalty campaigns.

**Roadmap**
1. Months 0–12 introduce ledger and billing features with a free trial model.
2. Months 13–24 launch a paid Merchant Suite tier with AI-driven insights.
3. Months 25–36 use workflow data to support partner-lender underwriting.

**Proposed success metrics**
- The paid tier should reach more than 20% of the device base by Year 2.
- Financial services distribution revenue should grow more than 30% year on year.
- Monthly active device churn should remain below 1.5%.

**Trade-offs.** The plan gives up external enterprise AI commercialisation and the higher margins of direct lending.

---

## 3. Claims Vendor Strategy for a Health Insurer

📄 [View the report](BussinessFundamentals_Assignment.docx)

**Problem.** In this case, Suraksha General Insurance pays third-party administrators (TPAs) mainly for processing claims rather than timely outcomes, while remaining accountable to the regulator and policyholders.

**Key evidence**
- Discharge approvals met the three-hour limit 93% of the time against a 98% target.
- The resulting ₹0.35 crore service credit covered only about 22% of the estimated ₹1.6 crore direct cost.
- The vendor with higher fees (SwiftClaim) had the lower estimated five-year total cost: ₹99.16 crore against ₹108.81 crore for CareLink.

**Recommendations**
- Keep underwriting and pricing in-house; use multiple TPAs with an internal control tower.
- Pilot SwiftClaim for 90 days with a 4% price cap, keeping MediAssist as backup.
- Replace the weak remedy with a seven-metric SLA covering speed, accuracy, complaints, service and data.
- Redraft liability and exit clauses before signing.
- Reject the software vendor’s 1.6× price demand and migrate during a one-year extension.

**Trade-offs.** The plan accepts higher TPA fees, 12 more months of software dependence and more governance effort.

---

*The two written reports disclose the use of generative AI for editing and organisation support.*
