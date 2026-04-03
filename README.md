# ML-Based Optimization of BICM Systems for Linear and Nonlinear Channels

**End-to-end optimization of constellation mapping and demapping using NVIDIA Sionna for linear and nonlinear satellite channels.**

This repository contains the paper:

📄 **[Optimization of Performance of BICM via Design of Mapping and Demapping for 32APSK and 64APSK over Linear and Nonlinear Channels using Bitwise Mutual Information](./asms.pdf)**  
Neal Becker, Hughes Network Systems  
Presented at IEEE ASMS/SPSC 2025, Barcelona, Spain

---

## Overview

This work applies modern machine learning techniques to optimize **bit-interleaved coded modulation (BICM)** systems at the physical layer, with a focus on realistic satellite communication channels.

The approach uses **NVIDIA Sionna** as a core simulation and ML framework to perform **end-to-end optimization** of:

- Constellation mapping (geometry + bit labeling)
- Receiver demapping (LLR generation)
- Transmit-side predistortion (for nonlinear channels)

Optimization is performed using **binary cross-entropy (BCE)**, which is equivalent to maximizing **bitwise mutual information (BMI)**.

---

## Key Contributions

### End-to-End ML Optimization (Sionna-Based)

- Uses **NVIDIA Sionna** to build differentiable communication system models
- Applies backpropagation through the full PHY chain (mapper → channel → demapper)
- Demonstrates practical training strategies (e.g., initialization from DVBS2X constellations) to avoid local minima

---

### Linear Channel Results (AWGN)

- Optimization of 32APSK and 64APSK constellations
- Achieved:
  - ~0.25 dB gain in capacity for 32APSK
  - ~0.2 dB gain for 64APSK
- Improvements validated using BLER simulation

---

### Nonlinear Satellite Channel (HPA + ISI)

- Realistic channel model including:
  - AM/AM and AM/PM distortion (TWTA model)
  - ISI due to pulse shaping + nonlinearity

- Evaluated multiple architectures:

**Receiver-side approaches**
- Conventional APP demapper (baseline)
- Bivariate Gaussian demapper
- CNN-based demapper (captures memory / ISI)

**Transmitter-side approaches**
- Iterative predistortion
- Joint mapper + predistortion optimization

---

### Performance Gains

- Joint mapper + demapper optimization:
  - ~0.5 dB improvement over advanced baselines

- ISI mitigation (CNN or predistortion):
  - **~3 dB gain in required Es/N0 at target BLER**

- Demonstrates equivalence of:
  - Receiver-based learning (CNN demapper)
  - Transmitter-based compensation (predistortion)

---

### System-Level Insights

- Enables operation at lower output backoff (OBO)
- Tradeoff: increased out-of-band spectral regrowth
- Highlights importance of **joint optimization across RF impairments and baseband processing**

---

## Relevance

This work directly aligns with modern ML-driven PHY development, including:

- **NVIDIA Sionna-based system design**
- 5G / 6G and NTN (non-terrestrial networks)
- Satellite communications with nonlinear hardware constraints
- Joint optimization of waveform, receiver, and hardware impairments

---

## Contents

- [asms.pdf](./asms.pdf) - Full paper

---

## Author

Neal Becker

---

## Notes

This paper was presented at IEEE ASMS/SPSC 2025, Barcelona, Spain, and reflects ongoing work in applying machine learning to practical communication system design using tools such as NVIDIA Sionna.
