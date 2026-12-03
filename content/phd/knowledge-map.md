---
title: "Knowledge map: from basics to my research"
type: hub
status: draft
created: 2026-12-03
updated: 2026-12-03
tags: [phd, learning, mind-map]
---

> [!note] Living page, 3 December 2026
> How the pieces I am learning connect: the basic maths, six core fields, and the research they serve. Each arrow names the idea that carries over. The study order that goes with it is the [learning plan](/phd/learning-plan).

**The one move behind most of it:** take a hard maximum, add noise or entropy, and get a smooth log-sum. Its gradient is a softmax (the logit). In discrete choice it gives the logit and the value function; in optimal transport, entropic transport and Sinkhorn; in game theory, logit dynamics; in traffic, stochastic user equilibrium and recursive logit.

```mermaid
flowchart LR
  subgraph MATH["Math core"]
    direction TB
    A0["0A calculus, linear algebra,<br/>probability, Gumbel"]
    B0["0B convex analysis<br/>conjugates, duality, KKT"]
    C0["0C proofs, discrete maths<br/>induction, DAGs, trees"]
    D0["0D Markov chains, ODEs<br/>stationary laws, stability"]
    E0["estimation<br/>MLE, asymptotics, SEs"]
    N0["numerical optimisation<br/>Newton, BHHH, BFGS"]
  end
  subgraph CORES["Core fields"]
    direction TB
    DC["Discrete choice<br/>logit, GEV, mixed logit,<br/>latent class, EM"]
    DY["Dynamic choice<br/>Bellman, Rust, DDCM,<br/>recursive logit"]
    EN["Entropy and perturbation<br/>Wilson, perturbed utility,<br/>log-sum"]
    OT["Optimal transport<br/>Kantorovich, Sinkhorn"]
    TE["Traffic equilibrium<br/>Wardrop, Beckmann, SUE, Dial,<br/>dynamic assignment, bottleneck"]
    GT["Game theory<br/>Nash, population games,<br/>logit dynamics, stochastic stability"]
  end
  subgraph RES["My research"]
    direction TB
    PB["Part B paper<br/>constraints in a DDCM"]
    IS["ISTTT 2027<br/>constraints vs preferences<br/>in perturbed utility"]
    MS["MATSim + dynamic traffic<br/>simulation with the DDCM"]
    LC["Latent class paper"]
  end
  A0 -->|"Gumbel-max gives logit"| DC
  E0 -->|"MLE, standard errors"| DC
  N0 -->|"the solver"| DC
  B0 -->|"log-sum = conjugate of entropy"| EN
  B0 -->|"Kantorovich dual"| OT
  B0 -->|"Beckmann KKT = Wardrop"| TE
  C0 -->|"backward induction on a DAG"| DY
  D0 -->|"stationary laws, tree theorem"| GT
  DC -->|"logit + Bellman"| DY
  EN -->|"logit = maximum entropy"| DC
  EN -->|"entropic OT is a logit"| OT
  TE -->|"recursive logit came from route choice"| DY
  TE -->|"Wardrop = Nash of a population game"| GT
  DY -->|"value = log-sum over paths"| PB
  C0 -->|"bijection preserves the sum"| PB
  EN -->|"zeros from the perturbation"| IS
  DY -->|"how the day is split"| IS
  OT -->|"regularised OT"| IS
  DC -->|"latent class, EM"| LC
  TE -->|"dynamic assignment, bottleneck"| MS
  GT -->|"day-to-day as a population game"| MS
  PB -.->|"masks beyond Shannon"| IS
```

## Reading the map

- **Math core:** what every field below leans on. Convex analysis carries the most: the log-sum is the conjugate of entropy, Wardrop's principle is the KKT condition of Beckmann's programme, and the Kantorovich dual is a duality result.
- **Core fields:** discrete choice (logit, GEV, mixed logit, latent class), dynamic choice (Bellman, Rust, recursive logit), entropy and perturbation, optimal transport, traffic equilibrium, and game theory.
- **My research:** the Part B paper (constraints in a dynamic discrete choice model), the ISTTT 2027 question (constraints versus preferences in perturbed utility), MATSim and dynamic traffic, and a latent class paper.
