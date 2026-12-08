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
  - 0.5 project (evacuation POMDP) started with lab members: household evacuation under partial information
    - The question: when an evacuation starts, household members are often apart and not all can leave alone, so a driver collects them and replans on the way with only partial information. A POMDP first; reinforcement learning later.
    - Started a literature collection (Kaelbling, Littman and Cassandra 1998 as the foundation), a POMDP reading deck from Kochenderfer et al. (2022), *Algorithms for Decision Making*, the first paper notes and a first sorted reading list.
  - Learning, for the game theory study camp (12-14 Dec)
    - Tadelis ch. 4-6 finished: Nash equilibrium, mixed strategies, the stag hunt threshold and the tipping point.
    - Young, "Learning and evolution in games: an overview" (Durlauf and Blume, 2010), and the Sandholm handbook chapter: the first four parts, including the geometry of the simplex.
    - Finding: the camp readings need far more mathematics than I expected, and much of it is new to me rather than a refresher: differential equations on the simplex and their stability, Markov chains and stationary distributions, the tree formula, potential functions, convex geometry.
    - So I made decks that show the idea of each mathematical tool: about twenty one-idea decks and three on Markov chains, stationary distributions and flows on a line. They are not short (about a hundred slides in all), so they are too much to read in full; I hope they help camp participants to skim them and then check the details in the proper references.
  - ISTTT 2027 (extended abstract due 15 January)
    - Problem statement drafted; Introduction and literature review started; novelty check under way.
    - The idea, the overall progress and my questions for Sensei: <a href="/phd/2026-12-08-isttt-progress" data-router-ignore data-no-popover>ISTTT 2027 progress report</a> (password).
  - Collaboration with UBC: review of a latent class dynamic discrete choice model
    - The code was shared on Friday (4 Dec), and I started the review on Monday.
    - What I checked: every file and notebook, with tests on small versions of the model (small enough to list every possible week, so each equation can be checked exactly) and a small Monte Carlo study (simulate, then estimate, 100 times).
    - The code is correct: the utility, value function, choice probabilities, likelihood, gradients and simulation. The tests caught all ten errors I planted to make sure they could.
    - The problem is the optimiser: with two classes the likelihood is not concave. From the true values every run reaches the best fit, but from other starting values many runs end with one class empty, and the optimiser still reports success. So one run is not enough; we need several starting values (as McCarthy et al. 2025 do), and perhaps the EM algorithm for better starting values.
    - The Monday starting state assumes nobody worked the day before the survey week. When that is wrong, the habit effect comes out too low. This is the initial conditions problem, to discuss together.
    - When the classes are similar, one week of data is not enough to tell people apart. So how different we expect the working styles to be should be settled before the specification.
    - I will send the feedback to Shafie today (8 Dec).
  - Lab sharing session (3 Dec): [how I use AI in my research](/phd/2026-12-03-ai-workflow-sharing).
- Doing
  - Finishing the camp learning, beyond my own part, so that I can take part in every discussion.
  - Drafting my camp slides.
  - A first draft of the ISTTT extended abstract, the Introduction and literature review first. For the model and experiments part I would like Sensei's guidance, since this is my first paper of this kind: could we schedule a meeting for it?
  - Part B paper: waiting for the supervisor review of the remaining sections. I can present it at a seminar or a separate meeting to review it together, or write a version framed as a computational framework instead of theorems.
- To Do
  - Game theory study camp, 12-14 December.
  - ISTTT: design and break down the proofs and numerical experiments; confirm the novelty positioning.
  - 0.5 project (evacuation POMDP): agree roles and next steps with the team.
- Error
  - Game theory: I often planned to finish one handbook chapter quickly, but kept asking why each assumption and choice was made, and fell back to the full book and its mathematical motivation. Not all of it is needed for the camp, but I hope it will be useful later. My hour estimates were about half the real time; the plan is now paced from my measured speed.
