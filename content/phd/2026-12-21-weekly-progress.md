---
title: "Weekly progress: 17 to 22 December (half week)"
type: report
status: draft
created: 2026-12-21
updated: 2026-12-22
tags: [phd, weekly, isttt, constraint-ddcm, lab-seminar]
---

Azwan

**A new direction for ISTTT.** This half week I stepped back from the constraints-versus-consideration question and prepared a lab seminar on a new direction: a continuous-time activity-based DDCM, and from there an activity-based bottleneck model. The seminar deck is finished: <a href="/slides/isttt-direction-progress/" data-router-ignore data-no-popover>progress deck: the continuous-time activity-based DDCM and the bottleneck</a> (password).

## Starting point

- I pulled back to look at the wider picture, instead of staying inside our activity-based DDCM (a dynamic discrete choice model of a whole day, after Västberg et al. 2020).
- The work on constraints versus consideration sets is parked, not dropped. It may lead to perturbation models, but it needs more time to learn and its impact is not clear yet.
- I went back to an idea we already tried: Vickrey's scheduling preferences, with early and late penalties around a preferred time.
- This time I start from the idea underneath it, Supernak's (1992) temporal utility. Time is continuously filled by activities, and each activity earns utility at a rate that changes with clock time.
- Starting from temporal utility fixes the order of the next steps: first how time is represented in the model, then where travel times come from.

## Research path

### Step 1: time in the model

- Time in the current activity-based DDCM is a discrete grid of 10 or 15 minutes. The step is chosen for computation, not for behaviour.
- Each step carries a fixed utility term for a switch. When the step gets smaller, the number of chances to switch grows, so the day's value and the predicted number of trips depend on the step.
- Västberg et al. (2020) report no sensitivity test of the step, and I have not found one elsewhere.
- So the first step is a continuous-time activity-based DDCM: switching happens at a rate per hour instead of a constant per step. The model is defined in continuous time, and the grid is kept only to compute it.

### Step 2: where travel times come from

- Temporal utility depends on travel times: when a person leaves one activity depends on how long the trip to the next one takes.
- In our current model, travel times are exogenous, taken from static origin-destination skims.
- When travel times come from the departure-time choices of all travellers, the classical model is the bottleneck model (Vickrey 1969). Some papers link it to activities (Li, Lam and Wong 2014, 2017; Cantelmo and Viti 2019), but with no logit noise and no full day.
- The bigger goal is therefore an activity-based bottleneck model with a stochastic user equilibrium: a fixed point that can be written down and studied. This gives more novelty than coupling our model with MATSim.

## Plan for ISTTT (15 January)

- **Plan A:** if feasibility becomes clear quickly, submit the activity-based stochastic bottleneck model, proposed and tested on toy examples, with no estimation on real data.
- **Fallback:** if that cannot be reached in time, submit the continuous-time activity-based DDCM on its own.
  - The contribution is smaller, but clear if framed well: it removes a step-size convention that every activity-based DDCM shares, and keeps forward-looking logit, the logsum and the backward pass.
  - It is also the first part of Plan A, so the work is not wasted either way.
- Order of the work:
  1. Temporal utility (Supernak 1992).
  2. The activity-based DDCM and its limitations.
  3. The continuous-time activity-based DDCM (the fallback paper ends here).
  4. The activity-based bottleneck model (Plan A ends here).

---

- Done
  - ISTTT 2027 (extended abstract due 15 January)
    - A small test of Allen's (2026) equivalence between constraints and consideration sets in a recursive day model (17 Dec).
    - A fact check of a map of how consideration sets could enter our model (17 Dec).
    - A plan for a stochastic activity-based bottleneck model, with reading notes on scheduling preferences (de Palma and Fosgerau 2011) and on duration-dependent utility (18 Dec).
    - Decision: build the continuous-time activity-based DDCM first, as a standalone argument and the fallback for 15 January; the bottleneck comes after it (19 Dec).
    - Proof notes for the continuous-time model and the bottleneck, written with AI help: the value equation, the switching rate, the likelihood of a day, and why the step matters. They are my own derivations, not reviewed yet, and I still need to learn and check each step (20-22 Dec).
    - Reading notes on de Palma, Ben-Akiva, Lefèvre and Litinas (1983) for the bottleneck (21 Dec).
  - Lab seminar deck on the new direction, finished: <a href="/slides/isttt-direction-progress/" data-router-ignore data-no-popover>progress deck</a> (password) (20-22 Dec)
    - Each paper is presented from the paper first, with pages cited, and our adaptation after it. Slides mark which parts come from a paper and which are ours.
    - New parts: why the step size matters and how it relates to our sub-step rule for travel times, what it means for results and policy, how the masks and closing times of the constraint-DDCM paper carry over, simulating a day forward, and how the likelihood of a day is computed.
    - Short animations: what a differential equation is, solving it step by step on the day graph, and simulating one day and many days.
  - Learning
    - Game theory: a deck and an animation on evolutionarily stable strategies and stability.
- Doing
  - ISTTT: checking the proof notes by hand, starting with the value equation and the likelihood.
- To Do
  - ISTTT, fallback first: write the continuous-time activity-based DDCM down properly (model, derivation, toy checks), then the bottleneck.
    - Comments from the group meeting:
      - Show all the proofs in the papers I build on (for example Arcidiacono et al. 2016 for continuous time, and the bottleneck papers), and how each proof carries over to my work.
      - Contact the group of Västberg and Karlström, at least to discuss the limitations of their model; it may also help the direction.
    - Duration: a model with switching rates has no memory of how long an activity has lasted. I need to decide how duration-dependent utility enters (a duration state, or a semi-Markov form).
  - Constraint-DDCM paper: full review and proofs.
- Errors
  - Some page numbers in the deck were wrong (Arcidiacono et al. 2016 and Västberg et al. 2020). I checked each against the PDF and corrected it.
  - One animation counted the utility collected during the day twice. It is fixed and re-rendered.
  - The previous version of this post stated toy results before the proofs existed. I removed them; results will appear here only after the proofs are checked.
