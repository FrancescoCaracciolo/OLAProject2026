# OLA-Project
OLA Project

This repository contains the project for the 2026 edition of the Online Learning Applications course of PoliMi.

Created by
-  Francesco Caracciolo
-  Marco Leonardi

The code is contained inside of the notebooks in [Requirements](https://github.com/FrancescoCaracciolo/OLAProject2026/tree/main/Requirements)

*High-level description of the project:*

Goal of the project:
Design online algorithms to bid on multiple advertising campaigns under budget constraints.
Add a conflict graph to model the additional constraint of non-compatible

Requirement 1: Single campaign and stochastic environment.
- Build a stochastic environment: A distribution over the highest competing bid.
- Build UCB1 agent ignoring the budget constraint.
- Build UCB1 agent that handles the budget constraint.
  
Requirment 2: Multiple campaigns and stochastic environment
- Build a stochastic environment: A joint distribution over the highest competing bids for each campaign.
- Build Combinatorial-UCB agent that handles the budget constraint.
  
  
Requirement 3: Best-of-both-worlds with multiple campaigns
- Build a highly non-stationary environment, including a non-stochastic sequence of highest competing bids for each campaign
- Build a primal-dual agent that handles budget contraint, designing properly the primal regret minimizer, assuming full-feedback
  
Requirement 4: Slightly non-stationary environments with multiple campaigns
- Build a slightly non-stationary environment
- Build Sliding Window UCB agent extending Combinatorial-UCB
- Build Change Detector UCB agent extending Combinatorial-UCB
- Compare performance of both with respect to Primal-Dual method of Requirement 3
