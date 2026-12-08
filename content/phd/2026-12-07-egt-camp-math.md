---
title: "The basic maths behind the evolutionary game theory study camp"
type: report
status: draft
created: 2026-12-07
updated: 2026-12-08
tags: [learning, game-theory, evolutionary-game-theory, math-basics, slides]
---

**[Open the deck](/slides/camp-math/)** · one step-by-step deck for every basic math tool on this page, in the same order. **[Contents](#contents-jump-straight-to-a-tool)** below links each tool to its first slide.

> [!warning] Prepared with Claude (AI), not written by me alone
> I prepared this page and its deck with the help of Claude (Anthropic's AI assistant), from the camp readings, while I was still studying them myself. I have not yet checked every slide line by line. Every tool is tied to the section that uses it, so you can check it against the book. Corrections are welcome. Use it freely.

## What this is

The study camp (12-14 December 2026) reads Sandholm's chapter "Population Games and Deterministic Evolutionary Dynamics" in the *Handbook of Game Theory with Economic Applications*, vol. 4 (2015), ch. 13, pp. 703-778, §13.1-13.7 and §13.10.1-13.10.2, eight entries from Durlauf and Blume (eds.), *Game Theory* (The New Palgrave, 2010), and Tadelis, *Game Theory: An Introduction* (2013), ch. 1-6 at home. The readings use quite a lot of basic maths without stopping to explain it: vectors on a simplex, projections, differential equations, Markov chains, a little optimisation.

This page lists **every basic math tool the camp uses**, day by day, and says **what each tool is for** in the reading. The deck then explains each tool from zero, step by step, on an example from the readings, with the formal statement after the picture.

## What the deck covers, in plain words

The camp is about evolutionary game theory: how habits and strategies spread through a large population of people who each copy others, switch to what pays, or make occasional mistakes. The readings use many maths tools without explaining them. The deck explains each one, assuming only school algebra (fractions, simple equations, reading a graph).

| part | the question it answers | the maths it builds |
|---|---|---|
| **1. Before the camp** (home reading) | How does a player pick the best move against others, and why must a stable outcome, an equilibrium, exist? | picking the largest number, averages, tables of numbers, slopes, fixed points |
| **2. Day 1** (Sat 12 Dec) | What changes when a whole population plays instead of two people, and how do we draw who wants to switch? | shares that add up to one, payoffs as arrows, right angles, shadows (projections) |
| **3. Day 2** (Sun 13 Dec) | How do many small, random switches add up to smooth motion of the population, and where does it end? | random clocks, inflow and outflow, differential equations, choice rules, hills and walls |
| **4. Day 3** (Mon 14 Dec) | Which outcomes resist newcomers, what do learners end up doing, and what do rare mistakes do over a very long time? | tangent lines, signs of matrices, regret, counting, random chains, limits |

A running example goes through all four parts: Sandholm's coordination game C2, where people earn only when they match, and matching on strategy 2 pays double.

## Contents: jump straight to a tool

Each link opens the deck at the tool's first slide. Every tool starts from zero, so you can begin anywhere.

**[Part 1 · Before the camp: the home reading (Tadelis ch. 1-6)](https://azwanazamuddin.github.io/reports/slides/camp-math/#/part-home)**

| tool | in plain words |
|---|---|
| [Choosing the best: max and argmax](https://azwanazamuddin.github.io/reports/slides/camp-math/#/argmax) | the best payoff, and the choice that gets it |
| [Expected value](https://azwanazamuddin.github.io/reports/slides/camp-math/#/expected-value) | an average where likely outcomes count more |
| [Vectors and matrices](https://azwanazamuddin.github.io/reports/slides/camp-math/#/matrices) | a game's payoffs as a table, and one-line products |
| [Mixed equilibrium by indifference](https://azwanazamuddin.github.io/reports/slides/camp-math/#/indifference) | why someone who mixes must find both options equally good |
| [Derivative and first-order condition](https://azwanazamuddin.github.io/reports/slides/camp-math/#/derivative) | slopes, and the top of a hill where the slope is zero |
| [Fixed points: Brouwer and Kakutani](https://azwanazamuddin.github.io/reports/slides/camp-math/#/fixed-points) | why an equilibrium must exist |

**[Part 2 · Day 1, Sat 12 Dec: from two players to a population](https://azwanazamuddin.github.io/reports/slides/camp-math/#/part-day1)**

| tool | in plain words |
|---|---|
| [Words of the map](https://azwanazamuddin.github.io/reports/slides/camp-math/#/words) | the vocabulary used in every talk, one line each |
| [Evolutionarily stable strategies (ESS)](https://azwanazamuddin.github.io/reports/slides/camp-math/#/ess) | can a few newcomers with another habit take over? |
| [The simplex](https://azwanazamuddin.github.io/reports/slides/camp-math/#/simplex) | a population as shares that add up to one |
| [Random matching: F(x) = Ax](https://azwanazamuddin.github.io/reports/slides/camp-math/#/matching) | what each strategy earns when you meet a random person |
| [Kakutani for population games](https://azwanazamuddin.github.io/reports/slides/camp-math/#/kakutani) | why every population game has an equilibrium |
| [The running example C2](https://azwanazamuddin.github.io/reports/slides/camp-math/#/c2) | the coordination game used all through the deck |
| [Inner products and right angles](https://azwanazamuddin.github.io/reports/slides/camp-math/#/inner-product) | when two arrows point the same way, and when at 90° |
| [Moves and the one direction no move takes](https://azwanazamuddin.github.io/reports/slides/camp-math/#/moves) | switching players always adds up to zero; "everyone up together" is never a move |
| [Payoffs as arrows](https://azwanazamuddin.github.io/reports/slides/camp-math/#/gaps) | at each state the payoffs form one arrow |
| [The average never moves anyone](https://azwanazamuddin.github.io/reports/slides/camp-math/#/average) | only payoff differences make people switch |
| [Projection: drop the part along the vector of ones](https://azwanazamuddin.github.io/reports/slides/camp-math/#/projection) | keeping only the part of the payoffs that matters, Φ F = F − average |
| [The geometry of population games](https://azwanazamuddin.github.io/reports/slides/camp-math/#/geometry) | payoffs drawn as arrows; Nash where no allowed move pays |
| [Three strategies: the triangle](https://azwanazamuddin.github.io/reports/slides/camp-math/#/triangle) | the state space as a triangle in 3-D, read flat; Nash inside, on the sides and at the corners |
| [Optional: the projection as a matrix Φ](https://azwanazamuddin.github.io/reports/slides/camp-math/#/matrix-form) | the same projection written as I − (1/n)11ᵀ, and why it works for any number of strategies |

**[Part 3 · Day 2, Sun 13 Dec: how a population moves](https://azwanazamuddin.github.io/reports/slides/camp-math/#/part-day2)**

| tool | in plain words |
|---|---|
| [Random clocks (Poisson)](https://azwanazamuddin.github.io/reports/slides/camp-math/#/clocks) | people get chances to switch at random moments |
| [Inflow minus outflow](https://azwanazamuddin.github.io/reports/slides/camp-math/#/mean-dynamic) | a share changes by those who join minus those who leave |
| [Law of large numbers](https://azwanazamuddin.github.io/reports/slides/camp-math/#/lln) | with many people, the randomness averages out |
| [Differential equations](https://azwanazamuddin.github.io/reports/slides/camp-math/#/ode) | a rule "at this state, move at this speed" |
| [Lipschitz continuity](https://azwanazamuddin.github.io/reports/slides/camp-math/#/lipschitz) | when such a rule gives one path, not many |
| [Positive correlation](https://azwanazamuddin.github.io/reports/slides/camp-math/#/positive-correlation) | does the crowd move toward better payoffs? |
| [Exponential, log and the logit rule](https://azwanazamuddin.github.io/reports/slides/camp-math/#/logit) | choosing better options more often, never surely |
| [Best response dynamic](https://azwanazamuddin.github.io/reports/slides/camp-math/#/best-response-dynamic) | moving straight toward the best choice |
| [The positive part](https://azwanazamuddin.github.io/reports/slides/camp-math/#/positive-part) | switch only toward something better |
| [Gradient and Jacobian](https://azwanazamuddin.github.io/reports/slides/camp-math/#/gradient) | slopes with several inputs; potential games |
| [Karush–Kuhn–Tucker (KKT) conditions](https://azwanazamuddin.github.io/reports/slides/camp-math/#/kkt) | the top of a hill when there are walls |
| [Lyapunov functions](https://azwanazamuddin.github.io/reports/slides/camp-math/#/lyapunov) | proving the crowd settles without solving anything |
| [Linearisation and eigenvalues](https://azwanazamuddin.github.io/reports/slides/camp-math/#/eigenvalues) | is a resting point stable after a small push? |

**[Part 4 · Day 3, Mon 14 Dec: stability, learning and noise](https://azwanazamuddin.github.io/reports/slides/camp-math/#/part-day3)**

| tool | in plain words |
|---|---|
| [Taylor approximation](https://azwanazamuddin.github.io/reports/slides/camp-math/#/taylor) | replace a curve by its tangent line, near a point |
| [Negative semidefinite matrices](https://azwanazamuddin.github.io/reports/slides/camp-math/#/quadratic-form) | games where crowding a strategy makes it worse |
| [The monotonicity inequality](https://azwanazamuddin.github.io/reports/slides/camp-math/#/monotonicity) | the same idea without derivatives |
| [Regret and regret matching](https://azwanazamuddin.github.io/reports/slides/camp-math/#/regret) | "how much better would I have done with that action?" |
| [Correlated equilibrium](https://azwanazamuddin.github.io/reports/slides/camp-math/#/correlated) | following a shared signal, written as inequalities |
| [Counting beliefs (Dirichlet)](https://azwanazamuddin.github.io/reports/slides/camp-math/#/dirichlet) | forecasting an opponent by counting what they did |
| [Markov chains](https://azwanazamuddin.github.io/reports/slides/camp-math/#/markov) | random moves that depend only on where you are now |
| [The stationary distribution](https://azwanazamuddin.github.io/reports/slides/camp-math/#/stationary) | the long-run share of time in each state |
| [Birth-death chains](https://azwanazamuddin.github.io/reports/slides/camp-math/#/birth-death) | a crowd that changes one person at a time |
| [Resistance and trees](https://azwanazamuddin.github.io/reports/slides/camp-math/#/trees) | which habit is hardest to leave by mistakes |
| [Limits as noise vanishes](https://azwanazamuddin.github.io/reports/slides/camp-math/#/limits) | which state wins as mistakes become rare |
| [Waiting times](https://azwanazamuddin.github.io/reports/slides/camp-math/#/waiting-times) | how long a habit lasts before noise tips it |

After the camp: [where to go next](https://azwanazamuddin.github.io/reports/slides/camp-math/#/next), the books for each topic.

## How to use it, and the sources

Before a block, find its rows below, open the deck at those tools, and read them before the reading itself. Each tool has a "from zero" or "step by step" slide with numbers, revealed click by click, then a summary slide with a picture; its **Formal** part lists the book's formulas one per line, each followed by what it says in words. 3 to 8 minutes per tool. The deck is meant to be enough on its own: you should not need any book open to follow it.

**Sources in the tables.** "Sandholm §13.x" is the Handbook chapter. "Durlauf-Blume, *title*" ("DB" in the last column) is the New Palgrave entry. "Tadelis ch. x" is the home reading. "Sandholm (2010) §x" in the last column is the full book: only a backup if you want more depth, not part of the camp readings.

**Books for "learn more"** (optional, only to go deeper):

| short name | book | free? |
|---|---|---|
| MML | Deisenroth, Faisal and Ong, *Mathematics for Machine Learning*, Cambridge UP (2020) | yes, [mml-book.com](https://mml-book.com) |
| Boyd | Boyd and Vandenberghe, *Convex Optimization*, Cambridge UP (2004) | yes, on the authors' page |
| MCS | Lehman, Leighton and Meyer, *Mathematics for Computer Science* (2015) | yes, on MIT OpenCourseWare |
| LPW | Levin, Peres and Wilmer, *Markov Chains and Mixing Times*, 2nd ed., AMS (2017) | yes, on the authors' page |
| Sandholm (2010) | Sandholm, *Population Games and Evolutionary Dynamics*, MIT Press (2010): the full book behind the Handbook chapter. **Not a camp reading**, a backup for going deeper; its chapter appendices teach the maths (2.A projections, 3.A calculus, 4.A differential equations, 8.A matrices, 10.C and 11.A Markov chains, 12.A trees) | no |
| Tadelis | Tadelis, *Game Theory: An Introduction*, Princeton UP (2013) | no |

## Before day 1: the home reading (Tadelis ch. 1-6)

| math tool | what it is for | used in | learn more |
|---|---|---|---|
| Functions and the argmax | A best response is the strategy that maximises payoff against what others do: "argmax" names the maximiser, not the maximum. | Tadelis ch. 4-5; every block | Tadelis ch. 4; Tadelis §19.3; Sandholm (2010) §2.1.3 |
| Expected value as a weighted average | The payoff of a mixed strategy, or of a lottery, is an average of payoffs weighted by probabilities. | Tadelis ch. 2 and 6; Durlauf-Blume, *Mixed Strategy Equilibrium* | MML §6.4 |
| Vectors and matrices: $x^\top A y$ | Writing a two-player game's expected payoff in one line; the same product gives population payoffs $F(x) = Ax$ on day 1. | Tadelis ch. 6; Sandholm §13.2.2 | MML §2.2 |
| Solving for a mixed equilibrium by indifference | In a mixed equilibrium each player mixes so that the other is indifferent: one linear equation per player. | Tadelis ch. 6 | Tadelis §6.2 |
| Derivative and first-order condition | Best responses in games with continuous choices (quantities, prices) come from setting a derivative to zero. | Tadelis ch. 5 | MML §5.1; Tadelis §19.3 |
| Fixed points: Brouwer and Kakutani | Nash equilibrium exists because the best-response map has a fixed point; Kakutani's theorem is the version for maps with several best responses. | Tadelis ch. 6.4; Sandholm §13.2.1 | Tadelis §6.4 |

## Day 1, Saturday 12 December: from Nash equilibrium to populations

| block | math tool | what it is for | used in | learn more |
|---|---|---|---|---|
| Why learning and evolution? | The words of the map: Markov process, differential equation, stationary distribution | The overview sorts the field into deterministic (differential equations) and stochastic (Markov processes, long-run distributions) models; the words are defined once. | Durlauf-Blume, *Learning and Evolution in Games: An Overview* | LPW §1.1 |
| Why learning and evolution? | The evolutionarily stable strategy (ESS) inequalities | An evolutionarily stable strategy is defined by two inequalities between payoffs: do better against itself, or else do better against the mutant. | Durlauf-Blume, *Game Theory and Biology* | DB, *ESS*; Sandholm (2010) §3.3.3, §8.3 |
| Population games | The simplex and population states | A population state is a vector of shares that add up to one; the set of states is a segment, a triangle, or its higher-dimensional version. | Sandholm §13.2.1 | Sandholm (2010) §2.1.1 |
| Population games | Random matching: $F(x) = Ax$ | Matching with a random opponent turns a two-player matrix game into payoffs for a population. | Sandholm §13.2.2, Ex. 13.1 | MML §2.2.1; Sandholm (2010) §2.2.1 |
| Population games | Correspondences and Kakutani's theorem | A best response can be a whole set; existence of Nash equilibrium in population games uses Kakutani. | Sandholm §13.2.1, Theorem 13.1 | Tadelis §6.4; Sandholm (2010) §2.1.3 |
| Population games | Only payoff differences move people; average plus gap | Adding the same bonus to every strategy changes nothing, so payoffs split into an average and gaps. | Sandholm §13.2.3 | MML §3.2; Sandholm (2010) §2.3.3 |
| Population games | The vector of ones; why shifts never feel the average | "The same amount to every strategy" is the vector of ones; any shift of players adds up to zero and so ignores it. | Sandholm §13.2.3 | MML §3.4; Sandholm (2010) §2.3.2 |
| Population games | Inner product and orthogonal projection | The projected payoff $\Phi F$ keeps only the payoff differences: the incentives drawn in Fig. 13.1-13.2. | Sandholm §13.2.3 | MML §3.2, §3.4, §3.8; Sandholm (2010) §2.3.3, §2.A.3 |
| Population games | Tangent and normal cones | A state is Nash exactly when the payoff vector points out of the simplex (Theorem 13.2). | Sandholm §13.2.3 | Boyd ch. 2; Sandholm (2010) §2.3.5-2.3.6 |

## Day 2, Sunday 13 December: revision protocols and evolutionary dynamics

| block | math tool | what it is for | used in | learn more |
|---|---|---|---|---|
| From revision protocols to mean dynamics | Rates and Poisson clocks | Agents revise at random times; the waiting time between revisions is exponential, and rates add up. | Sandholm §13.3.1, §13.3.3 | Sandholm (2010) §4.1.2, §10.A |
| From revision protocols to mean dynamics | Inflow minus outflow | The mean dynamic is "agents switching in minus agents switching out"; the replicator dynamic falls out of an imitation rule. | Sandholm §13.3.3 | Sandholm (2010) §4.2.1, §5.4 |
| From revision protocols to mean dynamics | Law of large numbers and deterministic approximation | With many agents, the random path of shares stays close to the solution of the mean dynamic. | Sandholm §13.3.4; Durlauf-Blume, *Deterministic Evolutionary Dynamics* | MCS §19.4; Sandholm (2010) §10.2 |
| From revision protocols to mean dynamics | Differential equations on a line: rest points and stability | With two strategies the dynamic is one equation $\dot x = V(x)$; the sign of $V$ tells which way the share moves and which rest points attract. | Sandholm §13.3-13.5 | Sandholm (2010) §4.A.1 |
| From revision protocols to mean dynamics | Lipschitz continuity | The condition that makes the solution of a differential equation exist and be unique, and why the best response dynamic needs special care. | Sandholm §13.3.3, §13.4.1 | Sandholm (2010) §4.A.2, §6.A |
| From revision protocols to mean dynamics | Positive correlation: inner product of motion and payoffs | A dynamic respects incentives if the direction of motion and the payoffs point the same way: inner product positive. | Sandholm §13.4.2 | MML §3.4; Sandholm (2010) §5.2 |
| Families of evolutionary dynamics | Exponential, log and the logit choice rule | The logit rule chooses each strategy with probability proportional to $\exp(\text{payoff}/\eta)$; small $\eta$ approaches the best response. | Sandholm §13.5.2, Ex. 13.12 | Boyd §3.1.5; Sandholm (2010) §6.2.3 |
| Families of evolutionary dynamics | The argmax correspondence and differential inclusions | The best response dynamic moves toward a best response, which may be a set: the motion is a set of directions. | Sandholm §13.5.2 | Tadelis §6.4; Sandholm (2010) §6.1, §6.A |
| Families of evolutionary dynamics | The positive part $[\,\cdot\,]_+$ | Excess payoff (Brown–von Neumann–Nash, BNN) and pairwise comparison (Smith) dynamics switch only toward strategies that do better: negative gaps are cut to zero. | Sandholm §13.5.3 | DB, *Deterministic Evolutionary Dynamics*; Sandholm (2010) §5.5-5.6 |
| Potential games | Gradient, Jacobian and the symmetry test | A potential game has payoffs that are the gradient of one function; the test is that the Jacobian is symmetric. | Sandholm §13.6.1-13.6.3 | MML §5.2-5.3; Sandholm (2010) §3.1-3.2, §3.A |
| Potential games | Maximising on the simplex: Karush–Kuhn–Tucker (KKT) conditions and complementary slackness | Nash equilibria of a potential game are the points that satisfy the KKT conditions of maximising the potential. | Sandholm §13.6.4 | MML §7.2; Boyd §5.5; Sandholm (2010) §3.1.4 |
| Potential games | Lyapunov functions | A function that rises along every solution proves convergence without solving the equation; in potential games the potential does this job. | Sandholm §13.6.5 | Sandholm (2010) §7.1.1, §7.B |
| Potential games | Linearisation and eigenvalues | Near a rest point the dynamic behaves like its linear approximation; its eigenvalues decide local stability. | Sandholm §13.6.6, §13.7.5 | MML §4.2; Sandholm (2010) §8.A.2, §8.B |

## Day 3, Monday 14 December: stability, learning and noise

| block | math tool | what it is for | used in | learn more |
|---|---|---|---|---|
| ESS and contractive games | First-order Taylor approximation | ESS conditions near a state compare payoffs to first order in the size of the invasion. | Sandholm §13.7.1; Durlauf-Blume, *Learning and Evolution in Games: ESS* | MML §5.8; Sandholm (2010) §3.A.6, §8.3.3 |
| ESS and contractive games | Negative (semi)definite matrices and the 2×2 test | Contractive games are those whose Jacobian is negative semidefinite on the simplex's directions. | Sandholm §13.7.2-13.7.3 | MML §3.2.3; Sandholm (2010) §3.3.1-3.3.2, §8.A.4 |
| ESS and contractive games | The monotonicity inequality $(y - x)^\top (F(y) - F(x)) \le 0$ | The same property stated without derivatives: moving toward a state lowers that state's relative payoff. | Sandholm §13.7.2, §13.7.4 | Sandholm (2010) §3.3.1 |
| Heuristic and belief learning | Regret and regret matching | Regret is what you would have gained by always playing another action; regret matching plays each action in proportion to its positive regret. | Durlauf-Blume, *Adaptive Heuristics*; Sandholm §13.10.2 | Hart and Mas-Colell (2000) |
| Heuristic and belief learning | Correlated equilibrium as linear inequalities | A correlated equilibrium is a distribution over action profiles that satisfies a list of linear inequalities: a linear programme. | Durlauf-Blume, *Adaptive Heuristics* | Boyd §4.3; MML §7.3.1 |
| Heuristic and belief learning | Empirical frequencies and the Dirichlet belief | Fictitious play forecasts the opponent by past frequencies; this is Bayesian updating with a Dirichlet prior. | Durlauf-Blume, *Belief Learning* | MML §6.6.1 |
| Noise and the long run | Markov chains and the transition matrix | Finite populations with noise move between states at random; a transition matrix moves a distribution one step. | Durlauf-Blume, *Stochastic Adaptive Dynamics*; Sandholm §13.10.1 | LPW §1.1; MCS ch. 20; Sandholm (2010) §10.C |
| Noise and the long run | The stationary distribution $\pi P = \pi$ | The long-run share of time spent in each state, whatever the starting point. | Durlauf-Blume, *Stochastic Adaptive Dynamics* | LPW §1.5; Sandholm (2010) §11.1.2, §11.A |
| Noise and the long run | Birth-death chains and detailed balance | With two strategies the state moves one agent at a time, and the stationary distribution has a closed form. | Durlauf-Blume, *Stochastic Adaptive Dynamics*; Sandholm §13.10.1 | LPW §1.6, §2.5; Sandholm (2010) §11.2.1, §11.1.3 |
| Noise and the long run | Resistance and the tree formula | As noise vanishes, the stationary distribution concentrates on the states that are cheapest to reach, counted by trees. | Durlauf-Blume, *Stochastic Adaptive Dynamics* | MCS §11.10; Sandholm (2010) §12.5.2, §12.A |
| Noise and the long run | Limits and orders of noise: $\varepsilon \to 0$, $\varepsilon^r$ | "Stochastically stable" is a statement about a limit: which states keep positive probability as the noise $\varepsilon$ goes to zero. | Durlauf-Blume, *Stochastic Adaptive Dynamics*; Sandholm §13.10.1 | Sandholm (2010) §12.1 |
| Noise and the long run | Absorbing chains and waiting times | How long a population stays in one convention before noise moves it to another. | Sandholm §13.10.1 | LPW §2.1; Sandholm (2010) §11.3, §11.A.3 |

## Notes

- **Examples come from the readings** (Sandholm's coordination game $F^{C2}$, Hawk-Dove, Rock-Paper-Scissors, the stag hunt). Where an example is mine, the deck says "ours".
- **Notation follows Sandholm**: $x$ is a population state, $F(x)$ the payoff vector, $X$ the simplex. In Sandholm's figures strategy 1 is on the vertical axis; the deck keeps that.
- **What is not here**: the proofs. The deck explains what each tool says and how the reading uses it, not how to prove it.
