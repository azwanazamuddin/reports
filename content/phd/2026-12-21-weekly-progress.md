---
title: "Weekly progress: 17 to 21 December (half week)"
type: report
status: draft
created: 2026-12-21
updated: 2026-12-21
tags: [phd, weekly, isttt, constraint-ddcm, lab-seminar]
---

Azwan

**A new direction for ISTTT.** This half week I stepped back from the constraints-versus-consideration question and prepared a lab seminar on a new direction: a continuous-time activity-based DDCM, and from there an activity-based bottleneck model. The overview of that talk is also the plan.

- Starting point
  - I tried to pull back and look at the wider picture, instead of staying inside our activity-based DDCM (a dynamic discrete choice model of a whole day, after Västberg et al. 2020).
  - The work on constraints versus consideration sets remains open. It may lead to perturbation models or other extensions, but it needs more time to learn, and I am not yet sure how large its impact would be, so it is parked for now, not dropped.
  - I went back to an idea we already tried: Vickrey's scheduling preferences, with early and late penalties around a preferred time.
  - This time I start from the idea underneath it, Supernak's (1992) temporal utility: time is continuously filled by activities, and each activity earns utility at a rate that changes with clock time and duration.
  - Starting from temporal utility makes the order of the next steps clearer: first how time is represented in the model, then where travel times come from.
- Research path
  - How can temporal utility live in our model? Time in the current activity-based DDCM is a discrete grid of 10 or 15 minutes. The step is chosen for computation, not behaviour, and the logsum and per-step terms are likely sensitive to it. Västberg et al. (2020) report no sensitivity test of the step, and I have not found one elsewhere.
  - So the first step is a continuous-time activity-based DDCM: the model is defined in continuous time, and the grid is kept only to compute it.
  - Temporal utility depends on travel times: the time at which a person leaves one activity depends on how long the trip to the next one takes. In our current model, travel times are exogenous, taken from static origin-destination skims.
  - When travel times result from the departure-time choices of all travellers, the classical model is the bottleneck model (Vickrey 1969). Some papers link it to activities (Li, Lam and Wong 2014, 2017; Cantelmo and Viti 2019), with no logit noise and no full day.
  - More than "integrate MATSim": the first plan was MATSim as the source of travel times, but MATSim has its own problems and plain coupling gives little novelty.
  - The bigger goal: an activity-based bottleneck (congestion) model with a stochastic user equilibrium, a fixed point that can be written down and studied.
- Plan for ISTTT (15 January)
  - Plan A: if feasibility becomes clear quickly, submit the activity-based stochastic bottleneck model, proposed and tested on toy examples, with no estimation on real data.
  - Fallback: if that cannot be reached in time, submit the continuous-time activity-based DDCM on its own. The contribution is smaller, but clear if framed well: it removes a step-size convention every activity-based DDCM shares, and keeps forward-looking logit, the logsum and the backward pass. It is also the first part of Plan A, so the work is not wasted either way.
- Outline of the talk
  1. Temporal utility (Supernak 1992)
  2. The activity-based DDCM and its limitations
  3. The continuous-time activity-based DDCM (the fallback paper ends here)
  4. The activity-based bottleneck model (Plan A ends here)

- Done
  - ISTTT 2027 (extended abstract due 15 January)
    - A small test of Allen's (2026) equivalence between constraints and consideration sets in a recursive day model: it holds for whole days, but not for the first decision of the day on its own, because of selection (17 Dec).
    - A fact check of a map of how consideration sets could enter our model (17 Dec).
    - A plan for a stochastic activity-based bottleneck model; reading notes on scheduling preferences (de Palma and Fosgerau 2011) and on duration-dependent utility; a check of which constraints in the constraint-DDCM paper are hard (impossible) and which are soft (costly) (18 Dec).
    - A toy logit bottleneck with one trip: fixed-point iteration converges when the logit scale is 2 euro, but oscillates at 1 euro, although the equilibrium is known to be unique (de Palma et al. 1983). So a better solver is needed before the bottleneck examples (18 Dec).
    - Decision: build the continuous-time activity-based DDCM first, as a standalone argument and the fallback for 15 January; the bottleneck comes after it (19 Dec).
  - Lab seminar deck on the new direction (20-21 Dec)
    - Each paper is presented from the paper first, with pages cited, and our adaptation after it.
    - Toy findings while building it (my own derivations, not yet reviewed):
      - With a switch constant charged once per time step, the value of a toy day grows without limit as the step shrinks (6.26, 8.18, 13.52, 26.30 and 47.91 for steps of 60, 15, 5, 2 and 1 minutes). With a switching rate per hour it converges (7.54, 8.18, 8.39, 8.46, 8.49; limit 8.51).
      - In the same toy, the chance of switching at least once in an hour is 0.21, 0.69 and 0.95 with a constant (steps of 60, 15 and 6 minutes), but 0.21, 0.28 and 0.30 with a rate (limit 0.31).
      - Per-switch constants estimated on a 10-minute grid therefore hold only for that grid.
      - On a grid, a closing time is recorded late: a shop that closes at 5.5 h closes at 6 h on a one-hour grid.
  - Learning
    - Game theory: a deck and an animation on evolutionarily stable strategies and stability.
- Doing
  - The lab seminar deck: final checks.
- To Do
  - ISTTT, fallback first: write the continuous-time activity-based DDCM down properly (model, derivation, toy checks), then the bottleneck.
    - Comments from the group meeting:
      - Show all the proofs in the papers I build on (for example Arcidiacono et al. 2016 for continuous time, and the bottleneck papers), and how each proof can be carried over to my work: the continuous-time activity-based DDCM and the bottleneck model.
      - Contact the group of Västberg and Karlström, at least to discuss the limitations of their model; it may also help the direction.
  - Constraint-DDCM paper: full review and proofs.
