---
layout: post
title: "Policy Optimization: A Roadmap (TRPO → PPO → CPO)"
series: "Policy Optimization"
part: 0
tags: [rl, policy-gradient]
---

This series works through the trust-region family of policy-optimization methods, one idea at a time.
The thread connecting them is a single question: **how far can we safely move a policy using data
collected by the old one?**

1. **TRPO**: bound the true improvement by a surrogate minus a KL penalty, then turn that into a
   KL-constrained step solved with a natural-gradient / conjugate-gradient update.
2. **PPO**: get most of TRPO's stability with a first-order method, via a clipped probability ratio.
3. **CPO**: keep the trust region, and add constraints on expected *costs*, the starting point for
   safe RL as a constrained MDP.

## Notation

A discounted MDP \\((\mathcal S, \mathcal A, P, r, \gamma)\\) with stochastic policy \\(\pi(a\mid s)\\).
The objective is

$$
\eta(\pi) = \mathbb E_{\tau \sim \pi}\Big[\sum_{t\ge 0} \gamma^t r(s_t, a_t)\Big],
$$

with value \\(V_\pi\\), action-value \\(Q_\pi\\), and advantage \\(A_\pi(s,a) = Q_\pi(s,a) - V_\pi(s)\\).
The discounted state visitation is \\(\rho_\pi(s) = \sum_t \gamma^t \Pr(s_t = s \mid \pi)\\).

Each post links to the next at the bottom.
