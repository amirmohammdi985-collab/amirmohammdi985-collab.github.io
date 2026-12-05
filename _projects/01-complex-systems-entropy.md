---
layout: page
title: "What Is Entropy in Stochastic Thermodynamics?"
description: >-
  This project investigates the foundations of entropy in
  stochastic thermodynamics through the Shannon-Khinchin
  axioms. It establishes the uniqueness of the classical
  Boltzmann-Gibbs-Shannon entropy under SK1-SK4, then
  examines non-ergodic systems in which the composition
  axiom fails. Within a trace-form framework, it develops
  a generalized two-parameter (c, d) entropy classification
  from the asymptotic scaling of phase-space volume,
  connecting it to power-law and stretched-exponential
  distributions. Applications include ageing random walks,
  growing networks, and black-hole thermodynamics.
importance: 1
category: work
---

**Course:** Complex Systems  
**Institution:** Sharif University of Technology  
**Department:** Department of Physics  
**Author:** Amirreza Mohammadi  
**Project Type:** Individual Academic Project

## Abstract

Entropy is a central concept in statistical mechanics, information theory, and stochastic thermodynamics. However, its classical mathematical formulation is not necessarily adequate for complex systems characterized by non-ergodicity, long memory, and history-dependent dynamics.

This project revisits the foundations of entropy through the Shannon-Khinchin axioms. It examines the uniqueness theorem establishing the Boltzmann-Gibbs-Shannon (BGS) entropy under the four axioms of continuity, maximality, expansibility, and composition. For simple ergodic systems, the Boltzmann, Shannon, and maximum-entropy formulations converge to the same classical functional.

The central question is what happens when the composition axiom (SK4) is no longer satisfied. Focusing on non-ergodic systems that retain the first three axioms, the report develops a generalized trace-form entropy framework characterized by two scaling exponents, \\(c\\) and \\(d\\). These exponents emerge from the asymptotic behavior of the entropy kernel and the scaling properties of the accessible phase-space volume.

The resulting \\((c,d)\\) classification provides a unified framework for several generalized entropy functionals, including Tsallis and Anteneodo-Plastino entropies. It also explains the emergence of power-law and stretched-exponential distributions in complex stochastic processes.

Finally, the framework is examined through examples involving ageing random walks, growing networks, and black-hole thermodynamics, followed by a discussion of its implications for non-equilibrium fluctuation relations, maximum-caliber inference, and information-theoretic descriptions of history-dependent systems.

## Theoretical Framework

The report develops its argument through several interconnected mathematical and physical concepts:

- **Shannon-Khinchin axioms:** The four consistency conditions underlying the classical entropy functional and the uniqueness of the BGS formulation.
- **Ergodicity and non-ergodicity:** The relationship between the composition axiom, statistical independence, and the breakdown of classical entropy descriptions in complex systems.
- **Generalized trace-form entropy:** The construction of entropy functionals satisfying SK1-SK3 while relaxing the composition axiom SK4.
- **Scaling exponents:** The derivation of the two-parameter classification \\((c,d)\\) from the asymptotic scaling behavior of entropy.
- **Phase-space growth:** The relationship between the number of accessible microstates, system size, and the extensivity of generalized entropy.

## Generalized Entropy and the (c, d) Classification

For a trace-form entropy of the form

$$
S_g[p] = \sum_{i=1}^{W} g(p_i)
$$

the report investigates how the asymptotic behavior of the entropy kernel determines the scaling properties of the corresponding entropy.

Two independent scaling relations introduce the exponents \\(c\\) and \\(d\\), which characterize universality classes of complex statistical systems. In particular, the asymptotic behavior can be expressed as

$$
S_g(W) \sim A W^{1-c}(\log W)^d,
\qquad W \to \infty.
$$

The report further establishes how these exponents can be determined from the growth of the accessible phase-space volume \\(W(N)\\), when the thermodynamic extensivity condition is imposed.

This framework provides a systematic connection between the microscopic growth of accessible states and the macroscopic form of entropy.

## Special Cases

The generalized classification encompasses several important entropy functionals:

- **Boltzmann-Gibbs-Shannon entropy:** Recovered for \\(c=1\\) and \\(d=1\\).
- **Tsallis entropy:** Corresponding to \\(c=q\\) and \\(d=0\\), associated with power-law distributions.
- **Anteneodo-Plastino entropy:** Corresponding to \\(c=1\\) and \\(d>0\\), associated with stretched-exponential distributions.

These cases illustrate how distinct entropy formulations can be understood within a common asymptotic classification.

## Applications and Physical Examples

The theoretical framework is explored through three examples from complex stochastic systems:

**1. Ageing Random Walks**

A stochastic process in which the number of consecutive steps in a given direction increases with time. The resulting history dependence produces stretched-exponential phase-space growth and connects the process to the Anteneodo-Plastino entropy class.

**2. Growing Networks with Constant Connectancy**

A network model in which each new node connects to a fixed fraction of existing nodes. The resulting power-law growth of accessible configurations leads to a generalized entropy belonging to the Tsallis class.

**3. Black-Hole Thermodynamics**

The relationship between the scaling of accessible microstates and the geometric properties of a black-hole horizon is examined. The area-dependent growth of states provides an illustrative example of how geometric constraints can lead to generalized entropy beyond the classical volume-extensive framework. The report also discusses the hypothetical status of this interpretation and the distinction from a first-principles derivation of the Bekenstein-Hawking area law.

## Implications for Stochastic Thermodynamics

The generalized entropy framework has several implications for the description of non-equilibrium complex systems:

- **Fluctuation Theorems:** The possible need to reformulate fluctuation relations for non-ergodic and history-dependent processes.
- **Maximum Caliber:** Extending time-dependent maximum-entropy methods to path-dependent observables and non-exponential probability weights.
- **Work and Heat:** Examining the relationship between thermodynamic state functions and generalized entropy in non-ergodic systems.
- **Information Theory:** Generalizing relative entropy and maximum-entropy inference to descriptions involving the \\((c,d)\\) classification.

## Topics Covered

- Shannon-Khinchin axioms and the uniqueness theorem
- Boltzmann-Gibbs-Shannon entropy
- Ergodicity and non-ergodic stochastic systems
- Generalized trace-form entropy functionals
- Two-parameter \\((c,d)\\) scaling classification
- Phase-space volume and thermodynamic extensivity
- Tsallis and Anteneodo-Plastino entropies
- Power-law and stretched-exponential distributions
- Ageing random walks and history-dependent processes
- Growing networks and complex statistical systems
- Black-hole thermodynamics and area-dependent scaling
- Non-equilibrium fluctuation theorems and Maximum Caliber

## Full Report

The complete academic report, including the mathematical derivations, scaling relations, proofs, and physical examples, is available below.

[**View / Download the Full Report (PDF)**](/assets/pdf/complex-systems-entropy.pdf)
