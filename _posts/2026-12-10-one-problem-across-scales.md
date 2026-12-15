---
layout: post
title: One problem across scales
date: 2026-12-10 09:00:00+0700
description: Why I study Kresling origami, DNA origami, and (eventually) proteins as the same kind of problem, and how I plan to learn them in order.
tags: research energy-landscape inverse-design
categories: research
giscus_comments: false
related_posts: false
toc:
  sidebar: left
---

This is the first note on this blog, and it is a long one. I plan to use the blog for informal posts: things I am learning, how a research project actually went, and some personal reflections. I start with the thread that connects my work, because the About page only has room for a summary.

## Three projects, one question

On paper my projects look unrelated: Kresling origami, composite laminates, and DNA origami. In practice I keep asking the same thing:

> Design → Structure → Energy landscape → Dynamics → Function

and, in the direction I care about most, its reverse:

> Desired function → Inverse design → Structure

A bistable Kresling cell has two stable configurations because its elastic energy has two local minima. A DNA origami device, or a protein, has several conformational states because its free-energy landscape has several basins. The physics and the scale differ, but in both cases **a structure moves on an energy landscape**, and design means shaping that landscape.

I find this framing useful because it tells me what carries over from one scale to the next, and what is genuinely new.

## Scale 1: Kresling origami (macro)

A Kresling cell couples axial compression with rotation of its top polygon, so its elastic energy $U(u, \varphi)$ depends on two coordinates: the axial displacement $u$ and the rotation $\varphi$. The stable configurations are the local minima of this energy, where $\partial U/\partial u = \partial U/\partial \varphi = 0$ and the second derivatives are positive.

How many minima there are is a design choice, not a property of every Kresling cell. The number depends on the geometry (the initial twist angle $\theta_0$, the number of polygon sides $n$, the radius $r$) and on the stiffness of the creases. A cell can be monostable or bistable. For example, a cell with $n = 8$ and $\theta_0 = 60^\circ$ has a single stable state, while a hexagonal cell ($n = 6$, $\theta_0 = 30^\circ$, $r = 30$ mm) has two stable states: fully deployed, and a compact state at about 29% of the deployed height with a twist of about $55^\circ$.

The presence of several minima, and the barrier between them, explains much of what makes the structure interesting: snap-through, reconfiguration, and rich nonlinear response under forcing.

My work here has two sides.

**Dynamics.** Under harmonic excitation, a multistable cell can stay in one state, jump between states, or respond chaotically. With a spring-and-damper model, a cell-mapping method, and the shooting method, we map these regimes with bifurcation diagrams, phase portraits, and basins of attraction. Several attractors can coexist for the same forcing, and some transient motions look periodic for hundreds of periods before they settle.

**Inverse design.** Given a target energy curve, which design parameters reproduce it? In my B.Sc. thesis a physics-informed neural network takes the axial displacement $u$ and predicts the rotation $\varphi$. The loss combines a target-energy term with a physics term that penalizes the equilibrium condition $\partial U / \partial \varphi$, so the design parameters can be identified from the curve.

One lesson from this work shaped everything after it: **inverse design problems are usually not one-to-one.** Different geometries can produce almost the same energy curve, and a standard network returns only one of them. This is why I now treat inverse design as a search for a set of designs, not a single answer, and I will write about that once the related work is published.

## Scale 2: DNA origami (nano)

The distance from Kresling to DNA origami is smaller than it looks. Compare the two pipelines:

| Kresling | DNA origami |
| -------- | ----------- |
| geometry → elasticity → multistability | geometry → interactions → conformational states |
| energy landscape → dynamics | free-energy landscape → Brownian dynamics |
| inverse design | inverse design |

Much of the mechanics I already know still applies. The new ingredient is **statistical mechanics**. At the nanoscale thermal fluctuations are not a small correction; they decide which states are populated. The Boltzmann distribution makes this precise:

$$
p(s) \propto e^{-F(s)/k_B T},
$$

where $F(s)$ is the free energy along a chosen coordinate $s$. A state that is a deep minimum of the landscape is common, a shallow one is rare, and the barrier between them sets how often the structure switches.

DNA origami is also surprisingly machine-like. Dietz and co-workers built a [DNA origami rotary ratchet motor](https://portal.fis.tum.de/en/publications/a-dna-origami-rotary-ratchet-motor-2/), which is a good reminder that this field is about dynamics and function, not only static shapes.

For the computation I use coarse-grained molecular dynamics with oxDNA, and I want to understand the whole chain rather than only run simulations:

> geometry → coarse-grained representation → potential energy → thermal dynamics → equilibrium ensemble → free-energy landscape

The project I have in mind is a molecular-scale version of my Kresling work: simulate designs with oxDNA, extract conformations and free-energy landscapes, train a surrogate model on the results, and use it for inverse design. This is a plan, not a result, and I expect the hard part to be getting enough sampling of rare transitions at a reasonable cost.

## Scale 3: proteins (molecular, long-term)

Computational protein design, recognized by the 2024 Nobel Prize in Chemistry, is the natural next question: how can sequence and geometry be designed to produce a desired structure and function?

I deliberately do not want to start by learning a design tool. Running RFdiffusion or ProteinMPNN without understanding what part of the problem each one solves is a fast way to become a software user. The order I plan to follow is:

> amino acids → secondary and tertiary structure → energy and interactions → folding and conformational dynamics → structure–function → inverse design

Only then do structure prediction and generative design models make sense to me as solutions to specific parts of this pipeline. This is also why proteins come after DNA origami: I would rather go deep on one new scale than spread thin over two.

## The machine learning toolkit

Instead of collecting methods (PINNs, VAEs, neural operators, Bayesian optimization, GNNs), I try to organize them into three capabilities that appear at every scale:

1. **Surrogate learning:** structure → response. For Kresling this is geometry → dynamics, for DNA it is design → conformation and free energy, for proteins it is sequence or structure → property.
2. **Geometric learning:** graph and SE(3)-equivariant representations that can describe a lattice, a DNA structure, and a protein with the same machinery. I think this is the best long-term investment of the three.
3. **Generative inverse design:** desired behavior → structure. A conditional VAE is a good place to start, and it helps explain why diffusion models work so well for proteins.

## Keeping it focused

A roadmap this wide can easily become scattered, so I set a few rules for myself:

- The Kresling thesis stays compact: a validated mechanics model, then a surrogate, then inverse design, then a few prototype experiments. Extras like full lattices or active Bayesian discovery are bonuses, not requirements.
- DNA origami before proteins, always.
- Learn the physics first, then the tools.
- Keep reading papers regularly, and keep improving my English.

## What I am unsure about

I do not yet know whether the molecular-scale surrogate approach will work as cleanly as it does for Kresling. Thermal noise, limited sampling, and the cost of simulation are real obstacles, and I may have to change the plan. I will write about it here either way.

If you work on something related, or you think I am missing something, I would be glad to hear from you by email.
