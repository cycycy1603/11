# README — COMP5511 Assignment 1

**Student:** CHEN Yue (25058134G)  
**Language / Environment:** Python 3.10
## Contents
- [Environment & Installation](#environment--installation)  
- [Repository / File Layout](#repository--file-layout)  
- [How to run (quick examples)](#how-to-run-quick-examples)  
- [Common CLI / config options](#common-cli--config-options)  
- [Task-by-task methodology and execution flow](#task-by-task-methodology-and-execution-flow)  
  - [A — Classical VRP](#a--classical-vrp)  
  - [B — Stochastic Demand VRP](#b--stochastic-demand-vrp)  
  - [C — Large-Scale VRP (K-means + GA)](#c--large-scale-vrp-k-means--ga)  
  - [D — Multi-objective VRP (NSGA-II & weighted-sum)](#d--multi-objective-vrp-nsga-ii--weighted-sum)  
  - [E — Pickup & Delivery VRP](#e--pickup--delivery-vrp)  
- [Outputs & Expected results](#outputs--expected-results)  
- [Runtime notes & tips](#runtime-notes--tips)  
- [Files you may want to edit](#files-you-may-want-to-edit)  
- [Acknowledgements & References](#acknowledgements--references)

---

## Environment & Installation

This project is implemented and tested with **Python 3.10**. The main required packages are:

- `deap` — evolutionary algorithms framework  
- `numpy` — numerical arrays and random sampling  
- `scipy` — (optional) scientific utilities  
- `matplotlib` — plotting routes and convergence curves  
- `scikit-learn` — K-Means clustering for large-scale task  
- `pandas` — (optional) data I/O and tables


