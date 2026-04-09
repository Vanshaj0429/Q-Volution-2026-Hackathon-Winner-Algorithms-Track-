<div align="center">

# Quantum Harmonic Oscillator
### Solving ODEs with a Quantum Algorithm

**Q-volution Hackathon 2026 · Girls in Quantum · Track C: Classiq**

[![Algorithm](https://img.shields.io/badge/Algorithm-Tao_Xin_et_al._(2020)-blue)](<https://doi.org/10.1103/PhysRevA.101.032307>)
[![Platform](https://img.shields.io/badge/Platform-Classiq_SDK-purple)](https://www.classiq.io/)
[![Qubits](https://img.shields.io/badge/Qubits-4-green)]()
[![Accuracy](https://img.shields.io/badge/Accuracy-10⁻⁷-orange)]()

---

*A 4-qubit quantum ODE solver achieving 10⁻⁷ accuracy, extended with time-stepping*
*for full-period evolution.*

</div>

---

## Team Artemis

| Member | Affiliation |
|:-------|:------------|
| **Vanshaj Bindal** | MSc Physics, Cardiff University |
| **Tushar Pandey** | PhD, Texas A&M University |
| **Tanya Keshari** | MSc Physics, IIT Roorkee |
| **Connor Seckerson** | MSc Student |

---

## At a Glance

| | Case I (QHO) |
|:---|:---|
| **System** | $y'' + y = 0$ | 
| **Matrix $A$ unitary?** | Yes |
| **Qubits** | 4 (1 work + 3 ancilla) |
| **Mean position error** | 6.7 × $10^{-8}$ |
| **Circuit depth** | 346 |
| **Time-stepped *y*(2π)** | 0.999999 (exact: 1.0) |


---

## The Problem

The quantum harmonic oscillator $y'' + y = 0$ with $y(0) = 1$, $y'(0) = 1$ is converted to a first-order system:

$$\frac{d\mathbf{x}}{dt} = M\mathbf{x}, \qquad M = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \qquad \mathbf{x}(t) = e^{Mt}\mathbf{x}(0)$$

$M$ is anti-symmetric with $\|M\| = 1$, placing us in **Case I** of the Tao Xin algorithm: $A = M$ is already unitary, $M^m$ cycles with period 4, and $\mathbf{b} = 0$. The analytical solution $y(t) = \cos t + \sin t$ gives us an exact ground truth.

---

## The Algorithm

The matrix exponential is Taylor-expanded to order $k$: $\;\mathbf{x}(t) \approx \sum_{m=0}^{k} \frac{t^m}{m!} M^m \mathbf{x}(0)$, with truncation error $\sim t^{k+1}/(k+1)!$ (super-exponential convergence).

This non-unitary sum is implemented via the **LCU (Linear Combination of Unitaries)** framework:

1. **Encode** ancilla with amplitudes $\propto \sqrt{C_m}$
2. **Entangle** via controlled-$M^m$ gates on the work qubit
3. **Decode** by inverting the ancilla preparation (`within_apply` in Classiq)
4. **Post-select** on ancilla $= |0\rangle$ → work register collapses to the Taylor sum

Post-processing: remove global phase, resolve sign ambiguity via dot-product check, recover norm from classical Taylor solution.

---

## Implementation

![Classiq Circuit](Q-Volution.jpg)

*4-qubit LCU circuit for k = 7. Yellow: state preparation/unpreparation. Teal: 8 controlled-$M^m$ unitaries. Built with Classiq's `within_apply` construct.*

The Classiq SDK maps directly to the LCU structure — the code reads almost identically to the math. Five non-trivial bugs were resolved during development (documented in notebook Section 4), the most subtle being a sign-flip in time-stepping caused by global phase branch selection.

---

## Results Walkthrough

Full results with plots, tables, and discussion are in `Artemis_QVolution_Submission.ipynb`. Here we highlight the key findings.

### Core Accuracy (Sections 5–6)

20 time points across $t \in [0.05, 1.0]$ at $k = 7$: **all position errors below 10⁻⁷**. Energy $E = \frac{1}{2}(y^2 + y'^2)$ conserved to $|E - 1| \leq 1.8 \times 10^{-7}$.

> **Caveat we document honestly:** energy conservation tests the Taylor norm, not circuit fidelity independently, because our reconstruction uses $\|\mathbf{x}_{\text{Taylor}}\|$.

### Parameter Sweep (Section 7)

2D sweep across $k \in \{3,5,7,9,11,15\}$ × bound $\in \{0, 0.01, 0.05, 0.1\}$. **Key finding:** Taylor order $k$ is the **sole driver** of both accuracy and circuit cost. State preparation bound had zero effect at this scale — every row within a $k$-group was identical.

| $k$ | Depth | Error |
|:----|:------|:------|
| 3 | 75 | $10^{-3}$ |
| 7 | 346 | $10^{-7}$ |
| 15 | 1506 | $10^{-15}$ |

### Error Budget (Section 11)

The quantum circuit adds ~10⁻¹⁴ overhead (machine precision). **The entire error is Taylor truncation** — the circuit is a faithful implementation of the mathematics.

### Time-Stepping (Section 14)*

At large $t$, single-shot Taylor diverges catastrophically: $y(2\pi) = 69.4$ vs exact $1.0$. We exploit $e^{MT} = (e^{M\Delta t})^n$ to compose 13 short quantum steps of $\Delta t = 0.5$:

| | Single-shot | Time-stepped |
|:---|:---|:---|
| $y(2\pi)$ | 69.4 | **0.999999** |
| Error | ~68 | **~10⁻⁶** |

This required a **generalised solver** accepting arbitrary initial conditions and a sign-disambiguation fix discovered during development. Time-stepping is the practical deployment strategy for this algorithm.

### Robustness (Section 15)

Three initial conditions — $(1,1)$, $(1,0)$, $(0,1)$ — all produce ~10⁻⁷ errors. Not overfit.

---

## Honest Limitations

- **Global phase** must be resolved classically using the Taylor direction
- **Energy conservation** tests Taylor norm, not circuit fidelity independently
- **No hardware noise** — all results are state vector simulation
- **Post-selection** decays as $e^{-2t}$; time-stepping mitigates but adds sequential overhead
- **Norm reconstruction** is classical — the circuit provides direction only

---

## Deliverables

### Required

| Deliverable | Section |
|:------------|:--------|
| Quantum program solving $y'' + \omega^2 y = 0$ | 3–5 |
| KE and PE from quantum state amplitudes | 6 |
| Parameter investigation | 7 |
| Circuit resource analysis | 8 |

### Bonus (10 additional analyses)

Phase space (#9) · Post-selection analysis (#10) · Error budget (#11) · Scalability (#12) · Stress test (#13) · **Time-stepping** (#14) · Robustness across 3 ICs (#15) · Generalised solver (#14) · Sign disambiguation fix (#14) · Comprehensive conclusion (#16)

---

## Repository Structure

```
├── Classiq.ipynb                         # Main notebook — 17 sections, ~50 cells
├── Q-Volution.jpg                        # Case I circuit visualisation
├── Paper_Summary.md                   # One-page paper summary
└── README.md                             # This file
```

---

## How to Run

```bash
pip install classiq numpy matplotlib scipy
```

```python
import classiq
classiq.authenticate()
```

Open `Artemis_QVolution_Submission.ipynb` → **Run All**. Runtime: ~15 minutes.

---

## References

1. T. Xin *et al.*, "Quantum algorithm for solving linear differential equations: Theory and experiment," *Phys. Rev. A* **101**, 032307 (2020). [DOI](https://doi.org/10.1103/PhysRevA.101.032307)

2. Classiq Technologies, [SDK Documentation](https://docs.classiq.io/) (2025).

---

<div align="center">

*Built with the [Classiq](https://www.classiq.io/) quantum computing platform*

**Team Artemis · Q-volution 2026 · Girls in Quantum**

</div>
