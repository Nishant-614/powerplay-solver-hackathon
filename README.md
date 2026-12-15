# PowerPlay Tournament Scheduler

A C++17 solver for a double round-robin tournament scheduling problem, built for CSEA HackSprint 2026 (June 2026), an intra-branch CSE hackathon at IIT Guwahati, by Nishant and Mohit Kumar.

## Problem

Eight teams each play every other team twice (home and away), giving 56 matches over 56 days. A schedule has to:

- respect venue blackout days
- keep a rest gap of at least 2 days between a team's matches
- keep the number of matches played by each team balanced (max − min ≤ 4 at every point)

Within those rules, the goal is to **maximise net revenue**:

- **Revenue:** broadcaster bids for each pairing (preferred day, weekend, or weekday rate) and bonuses for using alternate home venues
- **Penalties:** travel cost (scaled per week), excess travel distance beyond 4,000 km, long stays away from home, too much or too little rest, crowded 7-day windows, and travel-distance disparity between teams

## Approach

- **State:** an index-based schedule (`std::vector<Match>`, one match per day) with all instance data (teams, venues, travel matrix, bids, blackouts) loaded from JSON into fixed-size arrays for fast lookups.
- **Cost model:** `ScheduleEvaluator::evaluate` computes total revenue minus all soft-constraint penalties and counts hard-constraint violations separately.
- **Search:** simulated annealing starting from a shuffled schedule, with two move types:
  1. swap the matches on two days
  2. toggle a match between the home team's primary and alternate venue
- **Acceptance:** Metropolis rule on (revenue − 25 × violations), with geometric cooling (T₀ = 60,000, α = 0.99998). Only fully feasible schedules are kept as the best answer.
- **Output:** `schedule.json` with the day, home team, away team and venue choice for each match.

## Project structure

```
CMakeLists.txt          build config (C++17, -O3 -march=native)
src/main.cpp            loads the instance, runs the solver, writes schedule.json
src/solver.cpp          simulated annealing solver
include/structures.hpp  Match, HyperParameters, InstanceData
include/evaluator.hpp   JSON loader and objective / constraint evaluator
include/json.hpp        nlohmann/json (third-party)
Data/                   teams.json, parameters.json, travel_matrix.json, broadcaster_bids.json, ...
```

## Build and run

```bash
mkdir build && cd build
cmake ..
make
cd .. && ./build/solver_exe     # reads ./Data, writes ./schedule.json
```

## Authors

Built by Nishant and Mohit Kumar.
