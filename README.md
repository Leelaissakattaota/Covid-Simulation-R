# covid19-pandemic-simulation-R

# 🦠 COVID-19 Pandemic Simulation in R

![R](https://img.shields.io/badge/Language-R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/IDE-RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Epidemiology-02779B?style=for-the-badge)
![Model](https://img.shields.io/badge/Model-SIR%2FSEIR-2E7D32?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## 📌 Project Overview

This project simulates the spread of the COVID-19 pandemic using 
epidemiological models in R. It models how infectious diseases 
spread through a population over time and evaluates the impact 
of interventions like social distancing and vaccination on 
controlling the outbreak.

**Domain:** Epidemiology & Public Health  
**Language:** R  
**Model:** SIR / SEIR Compartmental Model

---

## ❓ Problem Statement

During the COVID-19 pandemic, understanding how the virus spreads 
through a population was critical for policy decisions. This 
project uses mathematical modeling to simulate infection spread, 
recovery rates, and the effect of interventions — helping 
visualize how pandemics evolve under different scenarios.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| R | Core programming language |
| RStudio | Development environment |
| deSolve | Solving differential equations for SIR model |
| ggplot2 | Data visualization & plotting |
| tidyverse | Data manipulation |

---

## 📊 Model Explanation

### SIR Model Components
- **S — Susceptible:** Population at risk of infection
- **I — Infected:** Currently infected individuals
- **R — Recovered:** Recovered & immune individuals

### Key Parameters
- **β (Beta):** Transmission rate
- **γ (Gamma):** Recovery rate
- **R₀:** Basic reproduction number (R₀ = β/γ)

---

## 🚀 Project Workflow

**Step 1 — Define Parameters**
Set population size, initial infected count, transmission rate (β), 
and recovery rate (γ) based on COVID-19 real-world data.

**Step 2 — Build the SIR Model**
Use differential equations to model the rate of change between 
Susceptible, Infected, and Recovered compartments over time.

**Step 3 — Solve Differential Equations**
Use the `deSolve` package to numerically solve the ODE system 
and simulate disease progression over days/weeks.

**Step 4 — Visualize Results**
Plot S, I, R curves over time using `ggplot2` to visualize 
pandemic peak, duration, and flattening of the curve.

**Step 5 — Scenario Analysis**
Simulate different intervention scenarios such as:
- No intervention (baseline)
- Social distancing (reduced β)
- Vaccination (increased initial R population)

---

## ⚙️ How to Run

**Install required packages:**
```r
install.packages("deSolve")
install.packages("ggplot2")
install.packages("tidyverse")
```

**Run the simulation:**
```r
setwd("path/to/covid19-pandemic-simulation-R")
source("Covid_Simulation.R")
```

---

## 📈 Key Insights

- Simulated how reducing β by 30% (social distancing) 
  flattens the infection curve significantly
- Demonstrated the importance of R₀ in determining 
  pandemic severity
- Showed how early interventions dramatically reduce 
  peak infection numbers

---

## 🎓 Skills Demonstrated

- Epidemiological modelling using SIR/SEIR frameworks
- Solving Ordinary Differential Equations (ODEs) in R
- Data visualization with ggplot2
- Scenario-based simulation & analysis
- Public health data interpretation

---

## 🤝 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Leela%20A-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leela-a)
[![Gmail](https://img.shields.io/badge/Gmail-attotaleelaissak@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:attotaleelaissak@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Leelaissakattaota-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Leelaissakattaota)
