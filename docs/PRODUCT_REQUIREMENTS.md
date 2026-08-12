# Product Requirements — Offshore Wind Reserve Scenario Simulation Tool

## 1. Product summary

The product is a scenario simulation tool for long-term planning managers who need to compare investment options quickly and defensibly. It helps users evaluate emerging technologies, request research across multiple scenarios, approve or reject further engineering research, and prepare technical recommendations for superiors.

The tool exists to accelerate engineering cycles by turning scenario inputs into empirical evidence that supports faster investment decisions.

## 2. Problem statement

Long-term planning managers need to make informed investment decisions faster as energy systems, fuel availability, and competing technologies change. They need a way to compare scenarios, inspect their operating consequences, and judge whether a reserve concept can sustain power generation under stressed conditions.

This product addresses that need by simulating long-duration seafloor wind energy reserves and presenting evidence that is simple, clear, traceable, and trustworthy.

## 3. Product objective

The product must provide empirical evidence for million-dollar investment decisions. The evidence must support:

- reliability (mapped to the canonical scenario-metric set implemented in `src/owr/metrics.py` and `src/owr/robustness.py`)
- energy adequacy (same metric set and implementation family)
- fuel security (same metric set and implementation family)
- operational performance (same metric set and implementation family)
- estimated capital cost
- cost per equivalent full cycle
- scenario robustness score

The simulation is a case study, not a full commercial product. A key objective is sustained power generation for at least a week when electrical demand remains elevated and oil- and gas-fired generation face fuel shortages, while still managing costs and optimizing system performance.

## 4. User and decision workflow

Primary user: a long-term planning manager.

Primary workflow:

1. Compare multiple scenarios quickly.
2. Review empirical results for each scenario.
3. Decide whether to approve further engineering research.
4. Prepare a recommendation for leadership.

The tool must shorten the time from scenario definition to decision-ready evidence.

## 5. Source-of-truth scope

This document is the source of truth for product requirements.

## 6. Functional requirements

### 6.1 Scenario comparison

- The product must support multiple scenarios.
- Each scenario must be comparable on the same metric set.
- The comparison output must be readable without specialized engineering interpretation.

### 6.2 Winter coverage

- The product must load data from all five winters between 2021 and 2026.
- The required winters are 21/22, 22/23, 23/24, 24/25, and 25/26.
- Each winter begins on December 1 at 00:00 and ends just before 00:00 on March 1.
- The five-winter requirement is a product target and depends on the ETL/data-source gap being closed in the repository.

### 6.3 Stress-event detection

- The product must detect stress events from daily load series before simulation and robustness evaluation.
- A stress event begins when daily load remains at or above the configured severity percentile for the minimum qualifying number of consecutive days.
- The detected event boundaries must be mapped onto the hourly simulation timeline and used to construct the authoritative event-relative hourly operating schedule.
- Stress-event detection must remain distinct from the hourly operating-state engine.

### 6.4 Scenario robustness thresholds

The scenario robustness score must evaluate the four canonical metrics using these thresholds:

- CMDR: acceptable `>= 20%`, warning `5% to 19%`, failure `<= 0%`
- SWE: acceptable `>= 3.0%`, warning `0.5% to 2.9%`, failure `< 0.5%`
- FOP: acceptable `>= 5.0%`, warning `2.0% to 4.9%`, failure `< 2.0%`
- RCM: acceptable `<= 5.0%` absolute, warning `> 5.0% and <= 10.0%` absolute, failure `> 10.0%` absolute

The thresholds above are the evaluation rule for the scenario robustness score and must be treated as a first-class product requirement.

### 6.5 Decision metrics

The product must present these metrics for each scenario:

- reliability
- energy adequacy
- fuel security
- operational performance
- estimated capital cost
- cost per equivalent full cycle
- scenario robustness score

The first four terms are user-facing labels for the canonical metric family already represented in the codebase; the PRD does not introduce new metric definitions here.

### 6.6 Dispatch strategy

- The product must calculate the applicable daily budget using the current simulation day plus the following six days of available forecast energy, and recalculate it as the simulation advances.
- The authoritative event-relative hourly schedule must determine what each hour is permitted to do.
- The product must allocate each day’s applicable discharge budget across eligible hours identified by the authoritative event-relative hourly schedule, including scheduled ramp-up, peak, and ramp-down periods.
- Peak-window hours must prioritize peak reduction.
- Ramp-up and ramp-down hours must prioritize ramp smoothing.
- Dispatch must obey the hard budget constraint, the per-hour power limit, and state-of-charge constraints.
- Dispatch must not independently re-derive event state, recharge state, peak/ramp classification, or other hourly operating roles from load data when those classifications are already provided by the authoritative schedule.
- Allocation must be positional and schedule-driven, not re-shaped by load inside the dispatch block.

### 6.7 State-of-charge engine

- The product must update state of charge with a one-way efficiency model.
- The SOC engine must enforce the configured protected reserve floor during charge and discharge state transitions.
- Dispatch must use the SOC engine's available energy constraints rather than independently implementing a second reserve-floor calculation.
- State-of-charge accounting must remain distinct from stress-event detection, schedule construction, budget calculation, and dispatch allocation.

### 6.8 Empirical evidence

- Results must be traceable to the underlying scenario inputs and code version.
- Outputs must be easy to read and clear enough for non-implementation stakeholders.
- The system must support defensible reasoning under adversarial expert review.
- The product shall define a concrete comparison artifact for multi-scenario review before that workflow is treated as complete.

### 6.9 Operating target

- The simulator must assess whether a reserve can sustain generation during elevated demand and fuel shortages for at least a week.
- The product must describe the result as a planning and comparison exercise, not as a claim of a fully deployed operational system.
- The one-week target is a bounded case-study objective, not a deployment guarantee.

## 7. Behavioral source material

The requirements below are grounded in the current engine code and the architecture plans.

### 7.1 Event-relative operating behavior

- Days and hours must be classified relative to the detected stress event.
- The system must construct a single authoritative event-relative hourly operating schedule from the detected event window.
- The schedule must identify non-event, preparation/recharge, active-event off-peak, and active-event peak/ramp operating periods.
- Active-event peak/ramp hours must identify the appropriate dispatch objective, such as peak reduction or ramp smoothing.
- The schedule is authoritative for hourly operating classification. Downstream budget, dispatch, simulation, and metrics logic must consume the schedule rather than independently re-derive those classifications.

### 7.2 Recharge and budget behavior

- The daily budget must be recalculated each simulation day using the current day and the following six days of available forecast energy.
- The rolling forecast horizon provides the information used to determine the current day's applicable energy/recharge budget; it does not independently determine the operating state of each hour.
- The authoritative event-relative hourly schedule determines which hours are eligible for recharge, grid delivery, peak reduction, ramp smoothing, or other operating behavior.
- Pre-event preparation and active-event off-peak hours may provide recharge opportunities when permitted by the authoritative schedule and physical constraints.
- Active-event peak/ramp hours route available wind toward the grid rather than storage when required by the schedule.
- Budgeting must use a recharge opportunity concept, not a headroom-clamped accepted-charge value.
- The full-tank zero-budget defect must not recur.

### 7.3 State model requirements

- The authoritative hourly schedule, rolling daily budget, and mutable physical simulation state are distinct concepts and must not be conflated.
- The simulation must preserve a single authoritative execution plan.
- Derived state should not be stored twice when it can be computed from one source of truth.
- Mutable simulation state must be kept explicit and narrow.
- API lifecycle state and simulation domain state should remain distinguishable; this is the intended target state, not the current code shape.

## 8. UX and trust requirements

The product output must:

- build user trust
- remain simple and clear
- be easy to read
- be traceable
- withstand adversarial expert examination

The presentation should make the evidence legible enough for a planning manager to use in a recommendation package.

## 9. Clean-code guidance as requirements

The implementation should satisfy these maintainability requirements:

- single-responsibility modules
- focused, intention-revealing names
- limited duplication
- immutable value objects where practical
- explicit ownership of state
- small, readable functions where possible

These are supporting requirements for maintainability and auditability, not separate product features.

## 10. Boundary requirements

- The engine core must remain understandable as a decision-support system.
- API, CLI, ETL, simulator, and metrics concerns must remain separable.
- The product should continue to expose scenario comparison in a way that supports rapid investment analysis.
- The current comparison surface is single-scenario oriented; a multi-scenario comparison artifact must be defined as part of the product, not assumed to already exist.

## 11. Non-goals

- Building a full production energy-market product
- Replacing engineering judgment
- Providing an unconstrained research platform
- Treating the simulation as proof of deployment readiness

## 12. Acceptance criteria

A successful product will:

1. Produce decision-ready scenario comparisons for a long-term planning manager.
2. Present the required reliability, adequacy, security, performance, cost, cycle, and robustness evidence, using the canonical metric set already implemented in the repository.
3. Keep outputs clear, traceable, and defensible.
4. Preserve the repository’s current source-of-truth hierarchy while treating `src/owr/` as the temporary planning frame.
5. Support the week-long stressed-generation case study without overstating scope.
6. Load and compare the five required winter seasons using the stated December-to-March boundaries, once the data-source gap is closed.
