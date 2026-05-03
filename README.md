# Vendor SLA Payment Automation

> Converted a $6M/year manual Excel-based payment process into a fully automated real-time dashboard.

![Stack](https://img.shields.io/badge/Spotfire-Dashboard-633806?style=flat-square&labelColor=FAEEDA)
![Stack](https://img.shields.io/badge/SQL-Automation-0C447C?style=flat-square&labelColor=E6F1FB)
![Stack](https://img.shields.io/badge/ETL-Pipeline-085041?style=flat-square&labelColor=E1F5EE)

---

## 📌 Overview

This project transformed the vendor SLA payment process for United Airlines domestic operations — a $6M/year workflow that previously required 1–2 months of manual Excel work per cycle — into a fully automated, real-time Spotfire dashboard with SLA-level payment accuracy.

**Role:** Sole analyst and developer  
**Domain:** Vendor operations · SLA compliance · Payment processing  
**Scale:** $6M/year · Monthly payment cycles

---

## 🎯 Business Problem

| Before | After |
|---|---|
| 1–2 months manual processing per cycle | Automated monthly refresh |
| Excel-based, error-prone | Real-time Spotfire dashboard |
| No SLA-level payment visibility | SLA-accurate payment tracking |
| Directors waited weeks for data | Instant access to payment status |

---

## ⚙️ Tech Stack

| Component | Technology |
|---|---|
| Dashboard | Spotfire |
| Data pipeline | SQL · ETL |
| Scheduling | Parameterized query automation |
| Data sources | Multi-system ops data |

---

## 🏗️ How It Works

1. **Data ingestion** — Automated SQL pipelines pull vendor billing data from multiple ops systems on a scheduled cadence
2. **SLA matching** — Logic layer matches each vendor charge against contractual SLA terms
3. **Payment calculation** — Automated computation of payment amounts based on SLA compliance scores
4. **Dashboard refresh** — Spotfire dashboard auto-refreshes with current payment status, exceptions, and variance flags
5. **Exception alerting** — Out-of-SLA items surfaced automatically for Director review

---

## 📈 Outcomes

- **Cycle time:** 1–2 months → automated monthly
- **Accuracy:** First-ever real-time SLA-level payment accuracy
- **Manual effort:** Eliminated entirely for standard cycles
- **Financial scale:** $6M/year process under automated control

---

## 🔒 Note

Built and deployed within United Airlines' internal operations environment. Source code and data are confidential.

---

## 👤 Author

**Apoorv Chauhan**  
📧 apoorvchauhan381@gmail.com · 💼 [LinkedIn](https://linkedin.com/in/apoorv-chauhan-8a8865198)
