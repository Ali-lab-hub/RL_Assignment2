# Assignment 2: MDPs and Dynamic Programming for Warehouse Robot Navigation

**Course:** GOOP 3210, Reinforcement Learning for Big Data  
**Instructor:** Aigul B. Mimenbayeva  
**Student:** Galimzhanov Ali, BDA-2407, ID 241958

## Overview
A robot picks up a package and delivers it in a slippery warehouse with obstacles and hazards.
The problem is formulated as a finite Markov Decision Process and solved with dynamic programming.

- Transition model p(s', r | s, a)
- Iterative policy evaluation, checked against the exact linear solution
- Policy iteration and value iteration
- Discount factor experiments and Monte Carlo verification
- Validation on FrozenLake-v1 8x8

## Configuration
| Grid | Obstacles | Hazards | Slip | Gamma | Hazard reward |
|---|---|---|---|---|---|
| 8 x 8 | 8 | 2 | 0.3 | 0.9 | -20 |

## Main results
| Result | Value |
|---|---|
| V*(start) | 0.043 |
| Warehouse success rate | 99.4% |
| Monte Carlo mean return (95% CI) | 0.027 [-0.092, 0.146] |
| FrozenLake success rate | 85.7% |

## Files
- `Assignment2_RL_Warehouse.ipynb`: code, outputs and plots
- `Assignment2_RL_report.pdf`: report with configuration, tables and conclusions



## AI use
Claude (Anthropic) was used to generate the code, plots, draft report text and this README.
