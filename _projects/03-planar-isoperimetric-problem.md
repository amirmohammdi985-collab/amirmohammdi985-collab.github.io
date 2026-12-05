---
layout: page
title: "Existence of a Solution to the Planar Isoperimetric Problem"
description: >-
  This project establishes the existence of an area-maximizing
  planar Jordan curve with prescribed positive length through
  two complementary compactness arguments. The first applies
  the Arzela-Ascoli theorem directly to normalized arc-length
  parametrizations, using convexification, a one-sided area
  estimate, and a scaling argument to recover the perimeter
  constraint. The second develops compactness through support
  functions and the Hausdorff metric, derives the Blaschke
  selection theorem, and establishes continuity of area and
  an extended perimeter functional, including at degenerate
  convex limits. An optional appendix proves the classical
  isoperimetric inequality and characterizes the circle as
  its equality case.
importance: 3
category: work
---

**Field:** Differential Geometry and Geometric Analysis  
**Institution:** Sharif University of Technology  
**Author:** Amirreza Mohammadi  
**Project Type:** Mathematical Study

## Abstract

The planar isoperimetric problem asks whether, among all rectifiable Jordan curves of a prescribed positive length, there exists one that encloses the largest possible area. This project investigates the existence of such a maximizer through two complementary approaches based on compactness and the Arzela-Ascoli theorem. The existence question is treated independently of the subsequent characterization of the maximizing curve as a circle.

The first approach develops a direct compactness argument in the space of parametrized curves. A convexification argument reduces the optimization problem to convex bodies of fixed perimeter. A maximizing sequence is translated into a common bounded region and represented by normalized arc-length parametrizations. Uniform boundedness and equicontinuity then allow the application of the Arzela-Ascoli theorem, yielding a uniformly convergent subsequence. Since the limiting curve need not be simple and its length need not equal the prescribed perimeter, the argument uses its convex hull, a one-sided area estimate, and a scaling contradiction to establish the existence of an admissible maximizer.

The second approach develops compactness through the support-function representation of convex sets. It establishes the correspondence between Hausdorff convergence of compact convex sets and uniform convergence of their support functions. The Arzela-Ascoli theorem is then used to derive the Blaschke selection theorem. Continuity of area and perimeter under Hausdorff convergence, including convergence to degenerate convex sets, is established and applied to a maximizing sequence to prove attainment.

Together, these approaches demonstrate two distinct ways of obtaining geometric compactness: directly through parametrized curves and indirectly through functional representations of convex bodies. An optional appendix further establishes the classical isoperimetric inequality and identifies the circle as its unique equality case.

## Mathematical Problem and Objective

Let \\(L>0\\) be prescribed. The objective is to establish the existence of a rectifiable Jordan curve \\(\Gamma^*\\) satisfying

$$
\operatorname{length}(\Gamma^*)=L
$$

and

$$
\operatorname{area}(R_{\Gamma^*})
=
\sup_{\operatorname{length}(\Gamma)=L}
\operatorname{area}(R_\Gamma),
$$

where \\(R_\Gamma\\) denotes the region enclosed by \\(\Gamma\\).

The central difficulty is not simply finding an upper bound for the enclosed area, but proving that the supremum is actually attained by a curve belonging to the admissible class.

A key preliminary result is that the optimization problem can be reduced to convex bodies. Taking the convex hull of an admissible curve does not decrease its enclosed area, while its perimeter does not exceed the original curve length. Rescaling then restores the prescribed perimeter without decreasing the area.

This reduction provides the common starting point for both compactness approaches.

## Approach I — Direct Compactness via Arzela-Ascoli

**A compactness argument using parametrized curves**

The first proof applies the Arzela-Ascoli theorem directly to normalized arc-length parametrizations, without relying on the Blaschke selection theorem or full continuity of area and perimeter under Hausdorff convergence.

The main steps are:

**1. Convexification and Perimeter Control**

The original optimization problem is reduced to convex bodies using the convex hull construction. Cauchy's perimeter formula, expressed in terms of directional widths, provides the key estimate that the perimeter of the convex hull of a closed Lipschitz curve does not exceed the length of the curve.

**2. Construction of a Maximizing Sequence**

A sequence of convex bodies with prescribed perimeter is selected so that their enclosed areas converge to the supremum. By translating each body appropriately, the entire sequence is placed inside a common bounded disk.

**3. Application of Arzela-Ascoli**

The boundaries are parametrized by normalized arc length. The resulting family of maps is uniformly bounded and equicontinuous, allowing the extraction of a uniformly convergent subsequence.

**4. Analysis of the Limiting Curve**

The uniform limit is a closed Lipschitz curve, but it is not assumed to be a Jordan curve or to retain the original length. Instead, its convex hull is used to construct a limiting convex body whose area is at least the supremum of the original maximizing sequence.

**5. Recovery of the Perimeter Constraint**

The perimeter of the limiting convex body is bounded above by the prescribed length. If it were strictly smaller, scaling the body to the required perimeter would increase its area, contradicting the definition of the supremum.

Consequently, the limiting convex body attains the maximum with exactly the prescribed perimeter.

<a href="{{ '/assets/pdf/isoperimetric-direct-method.pdf' | relative_url }}">View / Download Approach I — Direct Method (PDF)</a>

## Approach II — Support Functions and the Blaschke Selection Theorem

**A convex-geometric compactness argument**

The second proof develops a different compactness framework by representing compact convex sets through their support functions.

For a nonempty compact convex set \(K\subset\mathbb{R}^d\), its support function is defined by

$$
h_K(v)=\max_{x\in K}\langle x,v\rangle.
$$

This representation translates geometric properties of convex sets into analytical properties of functions.

**1. Support Functions and Hausdorff Distance**

The support-function representation establishes a correspondence between nonempty compact convex sets and continuous, positively homogeneous, subadditive functions.

An important result identifies the Hausdorff distance between two compact convex sets with the uniform distance between their support functions restricted to the unit sphere:

$$
d_H(C,D)
=
\|h_C-h_D\|_{\infty}.
$$

Thus, convergence of convex sets in the Hausdorff metric becomes uniform convergence in a function space.

**2. Derivation of the Blaschke Selection Theorem**

For convex sets contained in a common bounded ball, their support functions form a uniformly bounded and equicontinuous family.

Applying the Arzela-Ascoli theorem yields a uniformly convergent subsequence. The limiting function retains positive homogeneity and subadditivity and therefore determines a nonempty compact convex set.

This establishes the Blaschke selection theorem through the support-function representation.

**3. Continuity of Area and Perimeter**

The proof establishes continuity of area under Hausdorff convergence, including cases in which the limiting convex set is degenerate, such as a point or a line segment.

Perimeter is also extended continuously to the space of nonempty compact convex sets through its integral representation in terms of directional widths. In particular, the following estimate is established:

$$
|P(C)-P(D)|
\leq 2\pi d_H(C,D).
$$

For degenerate limits, this extension assigns zero perimeter to a point and twice the segment length to a line segment; these values refer to the continuous extension rather than the ordinary boundary length of the degenerate set.

**4. Application to the Isoperimetric Problem**

After translating a maximizing sequence into a common bounded region, the Blaschke selection theorem provides a Hausdorff-convergent subsequence.

Continuity of area and perimeter then guarantees that the limiting convex set preserves both the maximal area and the prescribed perimeter. Since its area is positive, the limiting set has nonempty interior and is therefore an admissible convex body.

Its boundary consequently provides a maximizing Jordan curve.

<a href="{{ '/assets/pdf/isoperimetric-support-functions.pdf' | relative_url }}">View / Download Approach II — Support Functions (PDF)</a>

## Optional Appendix — Classical Isoperimetric Inequality

The second report also includes an optional appendix that addresses the characterization of the maximizer, a question logically separate from the compactness-based existence proof.

It establishes the classical planar isoperimetric inequality:

$$
\operatorname{area}(R_\Gamma)
\leq \frac{L^2}{4\pi},
$$

with equality if and only if \\(\Gamma\\) is a circle.

The proof uses Green's area formula for rectifiable Jordan curves, the Cauchy-Schwarz inequality, and the periodic mean-zero Wirtinger inequality.

The equality conditions in these inequalities are then used to show that the maximizing curve must be circular, with radius

$$
r=\frac{L}{2\pi}.
$$

Importantly, this appendix provides an independent proof of the sharp inequality and is not used in the main compactness-based existence argument.

## Topics Covered

- Planar isoperimetric problem and existence of maximizers
- Rectifiable Jordan curves and convex bodies
- Convex hulls, directional widths, and Cauchy's perimeter formula
- Arzela-Ascoli theorem and uniform convergence
- Arc-length parametrizations and equicontinuity
- Convexification, semicontinuity, and scaling arguments
- Support functions and their geometric representation
- Hausdorff metric and uniform convergence of support functions
- Blaschke selection theorem
- Continuity of area and perimeter under Hausdorff convergence
- Degenerate convex limits and extended perimeter
- Green's area formula and Wirtinger inequality
- Classical isoperimetric inequality and equality characterization

## Full Reports

The project consists of two complementary mathematical studies, each developing a different compactness-based proof of the existence theorem.

**Approach I — Direct Method**

A proof based on normalized arc-length parametrizations, the Arzela-Ascoli theorem, convexification, and a perimeter-recovery argument.

<a href="{{ '/assets/pdf/isoperimetric-direct-method.pdf' | relative_url }}">View / Download Approach I — Direct Method (PDF)</a>

**Approach II — Support Functions**

A proof based on support-function representations, Hausdorff convergence, the Blaschke selection theorem, and continuity of geometric functionals.

<a href="{{ '/assets/pdf/isoperimetric-support-functions.pdf' | relative_url }}">View / Download Approach II — Support Functions (PDF)</a>
