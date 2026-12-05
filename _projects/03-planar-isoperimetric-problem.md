---
layout: page
title: "Existence of a Solution to the Planar Isoperimetric Problem"
description: >-
  This project investigates the existence of an
  area-maximizing planar Jordan curve with prescribed
  length through two complementary compactness
  approaches. The first develops a direct method using
  normalized arc-length parametrizations, the
  Arzela-Ascoli theorem, convexification, and rescaling.
  The second establishes compactness through support
  functions and the Hausdorff metric, deriving the
  Blaschke selection theorem and proving the continuity
  of area and perimeter under Hausdorff convergence.
importance: 3
category: work
---

**Field:** Differential Geometry and Geometric Analysis  
**Author:** Amirreza Mohammadi  
**Project Type:** Mathematical Study

## Abstract

This project studies the existence problem in planar isoperimetry: among all rectifiable Jordan curves with a prescribed positive length, does there exist a curve whose enclosed area attains the supremum? The objective is to establish attainment independently of the later characterization of the optimizer as a circle.

The work presents two complementary compactness arguments. The first applies the Arzelà–Ascoli theorem directly to normalized arc-length parametrizations of a maximizing sequence. Convexification, a one-sided area estimate, and a scaling argument then recover the prescribed perimeter without assuming that the uniform limit is itself a Jordan curve or that its length is preserved.

The second approach develops compactness through support functions. It identifies Hausdorff convergence of compact convex sets with uniform convergence of their support functions, derives the Blaschke selection theorem from Arzelà–Ascoli, and establishes continuity of area and perimeter, including at degenerate convex limits. These results allow a maximizing sequence to converge to an admissible maximizer.

## Approach I — Direct Compactness via Arzelà–Ascoli

This proof works directly with parametrized curves rather than support functions.

Key ideas:

- Reduce the original problem to convex bodies by taking convex hulls and rescaling.
- Translate the convex bodies into a common bounded region.
- Parametrize their boundaries by normalized arc length, obtaining a uniformly bounded and equicontinuous family.
- Apply Arzelà–Ascoli to obtain a uniformly convergent subsequence.
- Use the convex hull of the limiting curve to obtain the required one-sided area estimate.
- Use the perimeter bound and a scaling contradiction to recover the exact prescribed perimeter.

<a href="{{ '/assets/pdf/isoperimetric-direct-method.pdf' | relative_url }}">View / Download Approach I — Direct Method (PDF)</a>

## Approach II — Support Functions and the Blaschke Selection Theorem

This proof develops the compactness theory of convex sets through their support functions.

Key ideas:

- Represent each nonempty compact convex set by its support function.
- Relate Hausdorff distance to the uniform distance between support functions.
- Apply Arzelà–Ascoli to bounded, equicontinuous families of support functions.
- Derive the Blaschke selection theorem.
- Prove continuity of area and perimeter under Hausdorff convergence, including degenerate limits.
- Apply these continuity results to a maximizing sequence with fixed perimeter.

The report also contains an optional appendix identifying the circle as the equality case of the classical isoperimetric inequality. This appendix is logically separate from the main compactness-based existence proof.

<a href="{{ '/assets/pdf/isoperimetric-support-functions.pdf' | relative_url }}">View / Download Approach II — Support Functions (PDF)</a>
