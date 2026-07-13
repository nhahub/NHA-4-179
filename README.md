# Aviation Performance & Analytics Pipeline (Data Ghosts - Aviation)

An enterprise-grade data engineering and analytics pipeline designed to process live and historical aviation datasets. This project focuses on calculating critical operational and financial aviation KPIs with a strict architecture that ensures temporal consistency and prevents **data leakage** by isolating live and historical past records from look-ahead predictive features.

---

## 📌 Project Overview

The **Data Ghosts - Aviation** pipeline ingests large-scale aviation logs and financial transactions to deliver real-time and historical insights across network operations. By adhering to rigorous data integrity standards, the pipeline eliminates data leakage hazards, providing a solid analytical foundation for strategic planning, fleet routing, and revenue optimization.

---

## 📊 Key Metrics & Measures

The platform processes and evaluates performance:

* **Fleet On-Time Performance (OTP):** A critical industry metric tracking the percentage of arrivals and departures occurring within 15 minutes of the scheduled time.
* **Network-Wide Load Factor:** Evaluates capacity utilization across the entire fleet network by measuring the ratio of Passenger-Kilometers Performed (PKP) to Available Seat-Kilometers (ASK).
* **Flight Delay Analytics:** Granular tracking of delay distribution profiles, categorizing disruptions by cause (e.g., air traffic control, maintenance, weather, turn-around times).
* **Live & Historical Flight Tracking:** Pure retrospective and current operational tracking that filters out future unverified flight logs to guarantee time-series modeling consistency.

---

**DATASET:**
Check out the [dataset](https://drive.google.com/drive/folders/1dWceh5gLnEK3gaGOvBO-wt9YWxQWDzUJ?usp=drive_link).
