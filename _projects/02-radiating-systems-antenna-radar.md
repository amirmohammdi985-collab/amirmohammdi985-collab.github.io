---
layout: page
title: "Radiating Systems: Antenna and Radar"
description: >-
  This project investigates the theoretical foundations
  and practical applications of electromagnetic radiation
  in antenna and radar systems. Starting from Maxwell's
  equations, electromagnetic potentials, and retarded
  potentials, it develops the radiation fields and their
  far-zone behavior. It examines center-fed linear antennas,
  half-wavelength dipoles, and loop antennas through their
  radiation patterns, radiated power, and radiation
  resistance, alongside antenna efficiency, gain, and
  bandwidth. The radar analysis develops the radar range
  equation and incorporates thermal noise, receiver noise
  figure, signal-to-noise ratio, and statistical detection
  theory. Numerical Python implementations using Simpson's
  rule are included to evaluate radiation integrals and
  antenna radiation resistance.
importance: 2
category: work
---

**Course:** Electromagnetism II  
**Institution:** Sharif University of Technology, Department of Physics  
**Authors:** Mohammadreza Dehbashi Nejad and Amirreza Mohammadi  
**Project Type:** Course Project

## Abstract

Radiating electromagnetic systems provide the physical foundation for wireless communication, electromagnetic sensing, and radar technology. This project investigates the theoretical principles governing electromagnetic radiation and explores their applications in antenna design and radar detection.

The first part develops the radiation mechanism from Maxwell's equations using electromagnetic scalar and vector potentials, gauge invariance, the Lorenz condition, and retarded potentials. It examines the near-, intermediate-, and far-field regions of an antenna, emphasizing the transverse nature of radiation fields and their asymptotic \(1/r\) dependence in the far zone.

The theoretical framework is then applied to center-fed linear antennas and loop antennas. Their current distributions, radiation patterns, angular power distributions, total radiated power, and radiation resistance are investigated. Particular attention is given to the half-wavelength dipole, whose radiation resistance is approximately \(73\,\Omega\), as well as to the distinct radiation characteristics of electrically small and large loop antennas. Antenna efficiency, gain, and bandwidth are also discussed as important measures of antenna performance.

The second part examines radar systems and the electromagnetic principles underlying target detection and ranging. Starting from the radar range equation, the analysis incorporates target radar cross section, antenna gain, effective aperture, and minimum detectable signal. The effects of receiver thermal noise and noise figure are subsequently introduced, leading to a statistical treatment of threshold detection, probability of detection, and probability of false alarm.

Finally, numerical Python implementations based on Simpson's integration rule are developed to evaluate radiation integrals and calculate the radiation resistance of linear and loop antennas. The numerical result for the half-wavelength dipole provides an estimate of approximately \(72.98\,\Omega\), consistent with the theoretical value of \(73\,\Omega\).

## Theoretical Foundations of Electromagnetic Radiation

The project begins with the relationship between time-dependent charge and current distributions and the generation of electromagnetic radiation.

Starting from Maxwell's equations, the electromagnetic fields are expressed in terms of scalar and vector potentials. The Lorenz gauge condition is employed to obtain inhomogeneous wave equations for the potentials, whose solutions are expressed through retarded potentials.

For time-harmonic sources, the resulting fields are analyzed in different spatial regions around the radiating source:

- **Near Field:** The region dominated by the local electromagnetic field structure.
- **Intermediate Field:** The transition region between near-field behavior and asymptotic radiation.
- **Far Field:** The radiation zone, where the fields become transverse outgoing spherical waves with an amplitude proportional to \(1/r\).

This formulation establishes the theoretical basis for analyzing antenna radiation patterns and power distributions.

## Antenna Theory and Radiation Analysis

The antenna analysis covers both the physical characteristics of radiating structures and their mathematical description through electromagnetic field theory.

**1. Antenna Architectures and Performance**

The report introduces the history, definition, and principal architectures of antennas, including wire, aperture, microstrip, array, reflector, and lens antennas.

It also examines three important performance parameters:

- Antenna efficiency and its dependence on reflection, conduction, and dielectric losses.
- Antenna gain and its relationship to radiation intensity and directional properties.
- Antenna bandwidth and the range of frequencies over which acceptable performance is maintained.

**2. Center-Fed Linear Antennas**

A thin, center-fed linear antenna is studied through its sinusoidal current distribution and the corresponding far-field electromagnetic potentials.

The angular distribution of radiated power is derived as a function of the electrical length \(kl\). The analysis includes the short-dipole limit, radiation patterns, integration of the Poynting vector over a spherical surface, and calculation of total radiated power.

The half-wavelength dipole is treated as a particularly important case. Its radiation resistance is obtained theoretically as approximately

\[
R_r \simeq 73\,\Omega,
\]

which makes it suitable for matching with commonly used \(50\,\Omega\) and \(75\,\Omega\) transmission lines.

**3. Loop Antennas**

Circular loop antennas are investigated through their current distributions and radiation-zone vector potentials. The analysis employs Bessel functions, particularly the first-order Bessel function \(J_1\), to obtain the angular distribution of radiated power.

The distinction between electrically small and electrically large loops is examined, including their radiation patterns, total radiated power, and radiation resistance.

The emergence of multiple radiation lobes as the loop circumference increases is also discussed.

## Radar Systems and Detection Theory

The second major part of the project applies electromagnetic radiation theory to radar systems.

The radar operating principle is introduced through the transmission of electromagnetic waves, reflection from a target, and reception of the returned signal. Target ranging is connected to signal round-trip time, while the Doppler frequency shift is discussed as a means of distinguishing moving targets from stationary background reflections.

**1. Radar Range Equation**

The radar range equation is developed by considering transmitted power, antenna gain, target radar cross section, and receiving antenna effective aperture.

The relationship between received power and minimum detectable signal is used to determine the maximum detection range. The limitations of the basic radar equation are then examined, particularly the effects of receiver noise, target fluctuations, system losses, and propagation conditions.

**2. Receiver Noise and Signal-to-Noise Ratio**

The analysis introduces Johnson thermal noise and its dependence on receiver bandwidth and absolute temperature:

\[
P_n = kTB.
\]

The receiver noise figure is subsequently used to characterize the degradation of the signal-to-noise ratio through a practical receiving system.

These quantities are incorporated into the radar range equation to obtain a more realistic description of detection performance.

**3. Statistical Detection Theory**

Radar detection is formulated as a threshold-based statistical problem.

The report derives the probability of false alarm for a noise-only receiver output using the Rayleigh distribution and examines the probability of detection when a target echo is present together with Gaussian noise.

The relationship between probability of detection, probability of false alarm, and the required signal-to-noise ratio is also investigated through a closed-form approximation.

This provides a probabilistic description of radar performance rather than relying exclusively on a deterministic maximum-range estimate.

## Numerical Implementation

To complement the analytical calculations, numerical Python routines are developed for evaluating radiation integrals.

The implementations employ Simpson's rule to calculate the angular integrals appearing in the expressions for total radiated power and radiation resistance.

Two antenna configurations are considered:

- **Linear Antenna:** Numerical integration of the angular radiation distribution and calculation of radiation resistance, including the half-wavelength dipole.
- **Loop Antenna:** Numerical evaluation of the radiation integral involving the squared magnitude of the Bessel function \(J_1\), followed by calculation of radiation resistance.

For the half-wavelength linear dipole, the numerical implementation yields

\[
R_r \approx 72.97697\,\Omega,
\]

in close agreement with the analytical result.

These calculations illustrate the role of numerical integration in evaluating electromagnetic radiation problems whose angular integrals are not always conveniently expressible in elementary closed forms.

## Topics Covered

- Maxwell's equations and electromagnetic radiation
- Electromagnetic scalar and vector potentials
- Gauge invariance and the Lorenz condition
- Retarded potentials and time-harmonic current distributions
- Near-, intermediate-, and far-field approximations
- Transverse radiation fields and spherical wave propagation
- Antenna architectures, efficiency, gain, and bandwidth
- Center-fed linear antennas and half-wavelength dipoles
- Angular radiation patterns and the Poynting vector
- Loop antennas and Bessel-function representations
- Total radiated power and radiation resistance
- Radar operation, ranging, and Doppler frequency shift
- Radar cross section and the radar range equation
- Johnson thermal noise and receiver noise figure
- Signal-to-noise ratio and threshold detection
- Probability of detection and probability of false alarm
- Numerical integration using Python and Simpson's rule

## Full Report

The complete academic report, including the theoretical derivations, antenna radiation calculations, radar detection analysis, and numerical Python implementations, is available below.

<a href="{{ 'assets/pdf/electromagnetism-radiating-systems.pdf' | relative_url }}">View / Download the Full Report (PDF)</a>
