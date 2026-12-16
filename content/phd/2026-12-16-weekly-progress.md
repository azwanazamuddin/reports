---
title: "Weekly progress: 9 to 16 December"
type: report
status: draft
created: 2026-12-16
updated: 2026-12-16
tags: [phd, weekly, isttt, paper-b, learning, game-theory]
---

Azwan

**For today's seminar.** Rather than a progress report, I would like to continue yesterday's discussion with Sensei (15 Dec) with the lab, and use your comments to narrow the direction of the ISTTT paper.

- ISTTT 2027 progress report (live since 13 Dec): <a href="/phd/2026-12-08-isttt-progress" data-router-ignore data-no-popover>ISTTT 2027 progress report</a> (password)
  - The question: a recursive choice model can give an alternative zero probability because the person *cannot* choose it (a constraint) or because the person *will not* (a sparse consideration set). On one dataset the two look the same (Allen 2026), but they mean different things for policy: relaxing a constraint removes only the constraint zeros.
  - The approach: the same choice can be written in several ways, as one decision or as a first choice between groups followed by a choice within the group. Under logit every way gives the same probabilities (Fosgerau et al. 2013; Tran and Mai 2024). The report uses how each kind of zero responds to such a change.
  - A small worked example with four paths: under logit nothing changes; under sparsemax (a perturbation that gives exact zeros) a path that is zero as one decision becomes positive when the choice is split into two steps, while a blocked path stays zero in every version. The report shows every number step by step, a review of Allen (2026), the plan and my questions.
  - **The direction is being revised after the meeting with Sensei on 15 Dec.** Today I would like to discuss the points from that meeting with the lab.
- Part B paper, as context for today's discussion: <a href="/phd/2026-12-16-part-b-paper" data-router-ignore data-no-popover>Part B paper, working draft</a> (password; still under review with Sensei, abstract not written yet).
- Questions for today's discussion (the direction is not settled yet, so I would like your views rather than present results)
  - Context: the Part B model uses logit. In logit, the order in which a day is planned, and how far ahead a person looks, only shift probabilities a little. In a model that can give an option exactly zero probability (a sparse model), both can make an option appear or disappear completely.
  - Auld and Mohammadian (2012, p. 1387): activity-based models "assume some fixed planning order", and these "planning order assumptions are unrealistic". Under logit this does no harm, because the order does not change the result; in a sparse model the order chosen by the modeller becomes part of the result.
  - The car-sharing case (Sensei's example): car sharing in the evening could make people start taking the bus in the morning. In a sparse model this happens only if the morning is planned first and the person values the future enough (a discount factor above some threshold); under logit the morning bus rises a little in every case.
  - Questions:
    1. If a fixed planning order is unrealistic, what should a model do: make the order irrelevant (as logit does), or model different orders for different people?
    2. For the car-sharing case, which explanation is more plausible behaviourally: the order in which people plan their day, or how far ahead they look (the discount factor)?
    3. Could this be the reason, in the first place, why constraint heterogeneity matters? If a person never takes the bus, it may be a constraint, or it may come from how the person plans the day or looks ahead. On the data the two can look the same, but they respond differently to a policy such as car sharing, so only a model that represents each person's own constraints could tell them apart.
    4. Where would the value of this direction be: choice-model theory, travel behaviour, or policy evaluation (for example of car sharing)? I have not found yet where it is worth it.
    5. Do you know data, in Japan or elsewhere, that record when an activity or a mode was planned?

- Done
  - ISTTT 2027 (extended abstract due 15 January)
    - Novelty check (11 Dec).
    - Literature broken down into six streams; welfare when the perturbation is not Shannon entropy; citation check of Allen (2026) (14 Dec).
    - Background, novelty check, problem statement, a direction note, derivation notes, a proposal draft and the progress report, in my notes (15 Dec).
    - Meeting with Sensei (15 Dec).
    - Novelty check of "the planning order does not matter only under Shannon entropy"; a small car-sharing example; a fact check of 14 claims against the full texts (15-16 Dec).
  - Learning, game theory study camp (12-14 December)
    - Deck for lessons 20-21 extended, with a new figure on imitation in two steps and two short animations.
    - A page on stability for the camp discussion.
- Doing
  - ISTTT: discussing the direction with the lab today, after the meeting with Sensei on 15 Dec.
  - My camp talk (Young, pp. 325-332).
  - Part B paper: full review and proofs.
- To Do
  - ISTTT: settle the direction and the objective from today's discussion, then continue the derivation.
  - Deck for lesson 23 (evolutionarily stable strategies and stability).
