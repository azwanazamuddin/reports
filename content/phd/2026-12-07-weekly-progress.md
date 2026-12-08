---
title: "Weekly progress: 2 to 8 December"
type: report
status: draft
created: 2026-12-07
updated: 2026-12-08
tags: [phd, weekly, learning, game-theory, isttt, paper-b, collaboration]
---

Azwan
- Done
  - A new side project with lab members: household evacuation under partial information, modelled as a POMDP
    - The question: when an evacuation starts, household members are often apart and not all can leave alone, so a driver collects them and replans on the way with only partial information. A POMDP first; reinforcement learning later.
    - Started a literature collection (Kaelbling, Littman and Cassandra 1998 as the foundation), a POMDP reading deck from Kochenderfer et al. (2022), *Algorithms for Decision Making*, the first paper notes and a first sorted reading list.
  - Learning, for the game theory study camp (12-14 Dec)
    - Tadelis ch. 4-6 finished: Nash equilibrium, mixed strategies, the stag hunt threshold and the tipping point.
    - Young, "Learning and evolution in games: an overview" (Durlauf and Blume, 2010), and the Sandholm handbook chapter: the first four parts, including the geometry of the simplex.
    - Finding: the camp readings need far more mathematics than I expected, and much of it is new to me rather than a refresher: differential equations on the simplex and their stability, Markov chains and stationary distributions, the tree formula, potential functions, convex geometry.
    - So I made short decks that show the idea of each mathematical tool (not full reviews, since there are too many): about twenty one-idea decks and three stop decks on Markov chains, stationary distributions and flows on a line. Every deck starts with the basics it needs.
    - A reading system after Keshav and Ganjali (2026), "How to Read a Paper Using AI": every statement the AI makes about a paper carries a quote and its page, so that I can check it.
  - ISTTT 2027 (extended abstract due 15 January)
    - Set up a research loop (problem, novelty check, directions, derivations, experiments, decisions), so the work moves through derivations and numerical checks rather than more reading.
    - Problem statement drafted; Introduction and literature review started.
    - Part of the expected result turned out to be already known in the literature, so it becomes a cited remark and the novelty check moved to the front.
  - Review of a lab member's latent class dynamic discrete choice model
    - Checked each step of the likelihood, the posterior class probabilities, both gradients and the value-function gradient recursion, against the code.
    - Findings: the likelihood and gradients are correct and the code matches the note; one assumption should be stated explicitly.
    - A recap deck on latent class models, to read McCarthy et al. (2025) beside the code.
  - Lab sharing session (3 Dec): [how I use AI in my research](/phd/2026-12-03-ai-workflow-sharing).
- Doing
  - Finishing the camp learning, beyond my own part, so that I can take part in every discussion.
  - Drafting my camp slides.
  - A first draft of the ISTTT extended abstract, the Introduction and literature review first; then guidance on how to build the model and experiments part, since this is my first paper of this kind.
  - Part B paper: waiting for the supervisor review of the remaining sections. I can present it at a seminar or a separate meeting to review it together, or write a version framed as a computational framework instead of theorems. A full review of the remaining sections and every proof is planned right after the camp.
- To Do
  - Game theory study camp, 12-14 December.
  - ISTTT: design and break down the proofs and numerical experiments; confirm the novelty positioning.
  - Evacuation project: agree roles and next steps with the team.
- Error
  - Game theory: I often planned to finish one handbook chapter quickly, but kept asking why each assumption and choice was made, and fell back to the full book and its mathematical motivation. Not all of it is needed for the camp, but I hope it will be useful later. My hour estimates were about half the real time; the plan is now paced from my measured speed.
