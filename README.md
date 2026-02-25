# 🏥 COVID-19 Lateral Flow Testing Simulation

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Simmer](https://img.shields.io/badge/Simmer-Discrete_Event-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📌 Project Overview
This project utilizes the **`simmer`** package in R to simulate the operational flow of a COVID-19 Lateral Flow Testing site. The goal was to model the student journey, manage limited resources, and identify system bottlenecks that impact student "Flow Time."



## 🛠️ Simulation Parameters
The model uses real-world statistical distributions to simulate human behavior and processing times:

* **Student Arrivals**: Exponential Distribution (Avg. 2.5 mins between arrivals).
* **Registration**: Uniform Distribution (0.5 to 1.5 mins).
* **Swab & Cleaning**: Normal Distributions (Means of ~2.0 mins).

## 👥 Resources Modeled
To reflect a realistic site layout, the following resources were allocated:
* **1 Registrar**: Handles initial student check-in.
* **4 Test Bays**: Where the swabbing and cleaning take place.
* **1 Test Staff**: Responsible for Kit Pickup, Swab Return, and Test Processing.

---

## 🔍 Key Findings: The Bottleneck
By analyzing the **Flow Time** (the total time a student spends in the system), we discovered a significant bottleneck:

* **Initial Flow Time**: ~5–8 minutes.
* **Final Flow Time**: **~30+ minutes**.

Despite having 4 Test Bays, the **single Test Staff member** became overwhelmed. Because one person was managing three different steps, queues formed rapidly, causing the wait times to skyrocket as the simulation progressed.



## 📊 Visualizations
* **Process Map**: A visual layout of the student journey from Entry to Exit.
* **Flow Time Histogram**: Distribution of total time spent per student.
* **Utilization Charts**: Analysis of resource busy-ness vs. idle time.

## 🚀 How to Run
1. Clone the repository.
2. Ensure the `simmer`, `simmer.plot`, and `data.table` libraries are installed.
3. Source `R Simmer Functions.R`.
4. Run the main script `Covid Lateral Flow.R`.

---
**Developed by [Leela Issak Attota](https://github.com/Leelaissakattaota)**
