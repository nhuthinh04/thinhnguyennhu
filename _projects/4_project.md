---
layout: page
title: Molecular Dynamics Simulation and AI for DNA Origami
description: Coarse-grained molecular dynamics and learning-based models for the structural prediction and inverse design of DNA origami.
importance: 6
category: AI for Science and Engineering
giscus_comments: false
---

**Status:** Ongoing  
**Affiliation:** AiRA Lab, HUST

### Problem
DNA origami folds a long scaffold strand with hundreds of short staple strands into programmable nanoscale shapes. Predicting the stability, flexibility, and dynamics of a design needs multiscale simulation, which is slow to run for every candidate.

### Approach
- **Design.** Nanostructures are designed in cadnano and converted for simulation with tacoxDNA.
- **Coarse-grained molecular dynamics.** oxDNA simulations capture thermal fluctuations, base-pairing energies, hybridization kinetics, and structural flexibility.
- **Learning-based prediction and inverse design.** I am investigating deep learning and generative models that predict equilibrium conformations, stiffness, and thermal stability from sequence and staple routing, to reduce the simulation cost of nanodesign.
