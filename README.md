# 🚕 Ride-Hailing Dispatch Optimization — NYC Taxi

> **Course:** Prescriptive Analytics  
> **Team:** Kai Yang, Bilwa Khaparde, Linh Tran, Sangita Poudel, Rifa Safeer Shah

---

## 📌 Project Overview

Ride-hailing platforms like Uber and Lyft face a deceptively complex challenge behind the scenes: **which cab should be assigned to which passenger, right now?** Simply sending the nearest cab is not always the right answer — factors like passenger group size, fuel costs, local regulations, and traffic all affect whether an assignment is feasible and profitable.

This project builds a **mathematical optimization model** that emulates intelligent dispatch decisions for NYC taxis. Given a snapshot of available cabs and incoming ride requests, the model determines the best possible cab-to-passenger assignments — maximizing profit while minimizing wait times and respecting real-world legal and operational constraints.

---

## 🎯 Objectives

| Priority | Goal |
|---|---|
| Primary (weight: 15) | **Maximize total profit** across all dispatch assignments |
| Secondary (weight: 5) | **Minimize passenger wait times** (ETA) |

The weighted approach lets the model prioritize profitability while still rewarding efficient dispatch — reflecting a realistic business trade-off.

---

## 🗂️ Repository Structure

```
ride-hailing-optimization/
│
├── data/
│   └── README_data.md          # Data source info (raw data not included due to size)
│
├── code/
│   └── prescriptive_analytics.ipynb   # Full model code and analysis
│
├── slides/
│   └── slides.pdf              # Presentation slides
│
├── report/
│   └── project_report.pdf      # Full written report
│
└── README.md
```

---

## 📊 Data

### Sources
- **NYC Open Data** — 2016 Yellow & Green Taxi Trip Records (publicly available)
- **Google Maps Distance Matrix API** — Real-time driving distance and ETA between locations

### How the Data Was Used

Since no dataset directly captures "available drivers" and "waiting passengers" at the same moment, the team **simulated a real dispatch scenario** using historical trip records:

| Role | Filter Applied |
|---|---|
| **Passenger demand** (ride requests) | Trips that *started* between **8:00–8:05 PM** on Jan 1, 2016 |
| **Driver supply** (available cabs) | Trips that *ended* between **7:55–8:00 PM** on Jan 1, 2016 — i.e., cabs that just dropped off a passenger and are now free |

### Key Fields Used

- Pickup & drop-off latitude/longitude
- Passenger count
- Fare amount
- Cab type (Yellow vs. Green) and seating capacity
- Trip distance and duration

### Engineered Features

- **ETA** — Actual driving time from cab's current location to passenger, retrieved via Google Maps API
- **Pickup cost** — Fuel cost to drive from cab's current position to the passenger's pickup point
- **Ride cost** — Fuel cost for the trip itself (pickup → drop-off)
- **Net profit** = `fare − pickup_cost − ride_cost`
  - Fuel price assumed at **$3.65/gallon** (mid-grade)
  - MPG varied by cab type

---

## 🛠️ Tools & Technologies

| Tool / Library | Purpose |
|---|---|
| **Python** | Core programming language |
| **Pandas & NumPy** | Data cleaning and manipulation |
| **GurobiPy** | Mathematical optimization solver (LP/IP) |
| **Google Maps API** | Real-world ETA and driving distance |
| **Folium** | Interactive map visualization of assignments |

---

## 🧮 How the Model Works

This is a **binary integer programming** problem — for every possible cab-passenger pair, the model decides whether to assign them (1) or not (0), subject to constraints.

### Decision Variable
- `X(c, g) = 1` if cab `c` is assigned to guest `g`; `0` otherwise

### Constraints Enforced

| Constraint | What It Means |
|---|---|
| **Capacity** | A cab can only serve a group if it has enough seats |
| **One ride per cab** | Each cab handles at most one pickup per dispatch cycle |
| **Full coverage** | Every passenger request must be assigned to exactly one cab |
| **Green cab zone restriction** | Green taxis cannot pick up passengers in lower/central Manhattan (south of E 96th St / W 110th St), per NYC TLC regulations |

### Objective (Weighted Multi-Objective)
The model combines both goals into a single weighted objective:

```
Maximize: 15 × (Total Profit) − 5 × (Total Wait Time)
```

Gurobi solves this to find the globally optimal set of assignments.

---

## 📈 Key Results & Insights

### Optimized Assignments (Sample)

| Guest | Assigned Cab |
|---|---|
| Guest 32 | Cab 218 |
| Guest 19 | Cab 289 |
| Guest 254 | Cab 240 |
| Guest 179 | Cab 132 |
| Guest 56 | Cab 8 |
| Guest 30 | Cab 260 |

Every passenger was matched to exactly one cab, with full constraint compliance confirmed visually on an interactive map.

### Insight: Why the Closest Cab Isn't Always the Right Cab

A standout example from the results illustrates the model's intelligence:

**Guest 179 needed a ride — and Cab 14 was closer. So why was Cab 132 chosen?**

| Factor | Cab 14 | Cab 132 |
|---|---|---|
| ETA | 469 seconds ✅ | 778 seconds |
| Profit | $6.80 ✅ | $6.52 |
| Seating capacity | 4 seats ❌ | 5 seats ✅ |
| Guest 179 group size | Requires 5 seats | Requires 5 seats |

Cab 14 was faster *and* more profitable — but it only seats 4 passengers. Because Guest 179's group had 5 people, Cab 14 was **infeasible**. The model correctly skipped it and selected Cab 132, the only viable option. This is exactly the kind of nuanced, constraint-aware decision-making that separates a smart dispatch system from a simple "nearest cab" approach.

### What Makes This Model Realistic

- **Traffic-aware ETAs** via Google Maps (not straight-line estimates)
- **Policy compliance** with NYC TLC green cab zone restrictions
- **Cost-aware profit calculation** subtracting fuel costs from fare revenue
- **Smart trade-offs** balancing speed, capacity, legality, and profit simultaneously

---

## 🔮 Future Directions

- **Real-time dynamic dispatch** — Update assignments as new requests come in live
- **Ride pooling** — Allow cabs to serve multiple passengers in one trip
- **Demand forecasting** — Predict high-demand zones and proactively reposition cabs
- **Reinforcement learning** — Improve decisions over time using system feedback
- **Live traffic integration** — Adjust ETAs for rush hour, accidents, and road conditions

### Cross-Industry Applications

The same optimization framework can be adapted for:
- **Logistics & delivery** (e.g., assigning drivers to delivery routes)
- **Emergency response** (e.g., dispatching ambulances with minimal response time)
- **Field service scheduling** (e.g., routing technicians by location and skill)
- **Event staffing** (e.g., assigning staff by availability and proximity)

---

## ▶️ How to Run

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install pandas numpy gurobipy folium
   ```
3. Set up a valid **Gurobi license** (academic licenses available free at [gurobi.com](https://www.gurobi.com))
4. Add your **Google Maps API key** to the notebook where indicated
5. Open and run `code/prescriptive_analytics.ipynb` top to bottom

> **Note:** The raw NYC taxi dataset is not included in this repo due to file size. It can be downloaded from [NYC Open Data](https://opendata.cityofnewyork.us/).
