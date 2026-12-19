## Matthieu Hautsch — Energy Systems

- MS Civil & Environmental Engineering (Atmosphere/Energy) at Stanford University
- Research Assistant in S. Glenzer's group at SLAC, working on inertial fusion
- Engineering Degree at Ecole Polytechnique

## Interests
Fusion energy · grid modeling and planning · optimization

## Selected projects

### ⚡ [France 2030 Power System Optimization](https://github.com/mat0209/ENERGY291-optimal-grid-France) — Stanford ENERGY 291
MILP capacity expansion model (Julia/JuMP, HiGHS) co-optimizing investment and hourly dispatch of wind, solar, storage and transmission across 12 French regions, to replace ~10 GW of retiring nuclear.
- 10 representative days (k-medoids) with inter-day storage state-of-charge linking
- Cost-optimal mix: **12.6 GW wind + 32 GWh storage (~€3B/yr), no new transmission**
- 36 demand/cost sensitivity runs and a fossil-free scenario (cost ×2.4)

### 🌊 [Wave Energy in the California & O'ahu Grids](https://github.com/mat0209/Wave-energy-to-grid-CA) — Stanford CEE 276D
Capacity expansion in PyPSA-USA.
- With renewable targets, adding wave energy cut system cost by 5–17% in California and 39–57% on O'ahu

### 🏎️ [EV Optimal Racing Line & Race Strategy](https://github.com/Rwin2/EV-optimal-line-racing) — Stanford AA 222
Optimization framework in Python for an electric race car: sequential convex programming with a hand-coded Simplex LP solver, time–energy Pareto front, battery sizing and race strategy.
- My part: energy model, Pareto analysis, battery sizing, closed-form race strategy (KKT) validated numerically
- Pace management cuts the required battery from **37 to 25 kWh (−32%)**

### 🏟️ [Stadium Evacuation as a Network Flow](https://github.com/lucasmbll/stadium_evacuation_optim_with_flow) — Ecole Polytechnique PSC MAP
Min-cost flow on a time-expanded network for a 20,500-seat stadium, calibrated with on-site measurements.
- Validated against the observed evacuation: **5:45 modeled vs 6:35 observed**

### 🏠 [Airbnb Price Prediction](https://github.com/Ethancohenn/cs229-airbnb-pricing-gnn) — Stanford CS 229
ML pipeline benchmarking regressors and graph neural networks, with neighborhood-level validation to prevent spatial data leakage.

### ⚡ [Where DC Fast Chargers Are Viable](https://github.com/annasylla/mse226_project_ev_sitting) — Stanford MS&E 226
Dataset of 7,285 California census tracts from public sources; XGBoost classifier (holdout ROC AUC 0.76).
