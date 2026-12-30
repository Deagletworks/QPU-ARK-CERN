# QPU-ARK-CERN-Physics-Application

# QPU-ARK: Sedenion-Amplituhedron Hardware Accelerator for Real-Time Multi-Channel $t\bar{t}H$ Event Triggering and Cryptographic Auditability

**Institution / Organization:** Deagletworks Inc.  
**Target Repository:** GitHub / CERN Zenodo (DOI Archival Release)  
**Date:** December 2026  
**Document ID:** QPU-ARK-WP-2026-V3.0  
**Architecture Version:** v3.0 (3-Channel Parallel TDM + AXI4-Stream DMA Zero-Copy Engine)  
**Target Platform:** Xilinx Alveo U280 / Zynq UltraScale+ MPSoC (300 MHz)  

---
<img width="1344" height="756" alt="１６元数ヒッグス係数関係図" src="https://github.com/user-attachments/assets/1d77006c-53b6-46fa-b6e0-f8933301405a" />

## Abstract

Observing the direct Yukawa coupling between the Higgs boson and the top quark via associated production ($pp \to t\bar{t}H$) at the CERN Large Hadron Collider (LHC) requires isolating rare signal topologies ($<1\%$ of total Higgs production) from overwhelming Quantum Chromodynamics (QCD) backgrounds, dominated by $t\bar{t} + b\bar{b}$. Conventional High-Level Trigger (HLT) pipelines rely on high-latency software cuts or resource-heavy deep neural networks that struggle within microsecond front-end budgets.

This white paper presents **QPU-ARK**, a deterministic, non-von Neumann FPGA hardware architecture designed for ultra-low-latency ($<4.5\,\mu\text{s}$ at $300\,\text{MHz}$) real-time event filtering across the three primary $t\bar{t}H$ decay channels:
1. $H \to \gamma\gamma$ (Channel 0)
2. $H \to \text{Multilepton}$ (Channel 1)
3. $H \to b\bar{b}$ (Channel 2)

By projecting 8-bit quantized kinematic observables into a 16-dimensional Cayley-Dickson algebra (Sedenions, $\mathbb{S}$), regularizing algebraic zero-divisors via a closed-loop Mexican-hat potential gradient descent, and evaluating geometric positivity on the Grassmannian $G_+(2,4)$ (Amplituhedron Plücker coordinates), QPU-ARK achieves a **$>96.5\%$ QCD background rejection rate** while consuming fewer than 36 DSP48E2 slices across all three parallel channels. Furthermore, accepted candidate events are instantaneously bound to a hardware Quantum Physically Unclonable Function (QuPUF) and signed via a 256-bit ARX post-quantum cryptographic (PQC) engine prior to zero-copy AXI4-Stream DMA transfer.

---

## 1. Scientific Motivation & Experimental Context

In Run 2 of the LHC, the ATLAS Collaboration achieved the landmark observation of $t\bar{t}H$ production at $6.3\sigma$ significance and $H \to b\bar{b}$ decay at $5.4\sigma$ significance. Within the $t\bar{t}H(H \to b\bar{b})$ channel, final states contain at least four $b$-jets, introducing severe combinatorial ambiguity and overwhelming irreducible $t\bar{t} + b\bar{b}$ QCD backgrounds:

$$\sigma(pp \to t\bar{t} + b\bar{b}) \gg \sigma(pp \to t\bar{t}H(H \to b\bar{b}))$$

While physical detectors and front-end digitizers reconstruct particle tracks and calorimeter clusters, real-time trigger systems (Level-1 / High-Level Trigger) must evaluate multi-dimensional kinematic correlations within a strict microsecond latency budget. Traditional software triggers and deep neural networks introduce unacceptable latencies or prohibitively high DSP/LUT footprints.

QPU-ARK addresses this bottleneck at the trigger inference layer by replacing deep floating-point multi-layer perceptrons with fixed-point ($\text{Q}16.16$) hypercomplex geometric filtering mapped directly to FPGA hardware.

---

## 2. Mathematical Formulation

### 2.1 Kinematic Feature Quantization & Sedenion Projection

Reconstructed event observables—specifically di-jet invariant mass proximity ($m_{bb}$ or $m_{\gamma\gamma}$), angular separation ($\Delta R{bb}$), event isotropy (Aplanarity$A$), and hadronic transverse energy sum ($HT^{\text{had}}$)—are quantized to 8-bit unsigned integers:

$$\mathbf{w} = \big(\text{wave\m}, \text{wave\ui}, \text{wave\ej}, \text{wave\ek}\big) \in \mathbb{R}^4$$

Alongside second-order cross-correlation terms ($m \times A$, $m \times \Delta R{bb}$, $A \times HT^{\text{had}}$), these observables are embedded into a 512-bit $\text{Q}16.16$ Sedenion register $A \in \mathbb{S}$ and multiplied against a channel-calibrated reference state $B{\text{ch}} \in \mathbb{S}$:

$$P = A \cdot{\mathbb{S}} B{\text{ch}} = \sum{k=0}^{15} pk ek$$

where multiplication follows the recursive Cayley-Dickson sign table:

$$ei ej = (-1)^{\sigma(i,j)} e{i \oplus j}, \quad i,j \in \{0, \dots, 15\}$$

### 2.2 Zero-Divisor Regularization via Closed-Loop Mexican-Hat Potential

Unlike real, complex, quaternion, or octonion algebras, 16-dimensional Sedenions lose norm multiplicativity ($\Vert{}XY\Vert{} \neq \Vert{}X\Vert{}\Vert{}Y\Vert{}$) and contain non-trivial **zero-divisors**:

$$\exists X, Y \neq 0 \quad \text{s.t.} \quad X \cdot_{\mathbb{S}} Y = 0 \quad \left(\text{e.g., } (e3 + e{10})(e6 - e{15}) = 0\right)$$

In physical feature space, experimental noise fluctuations approaching a zero-divisor subspace can cause algebraic collapse ($P \to 0$), destroying discrimination power. QPU-ARK prevents singular degeneracy by coupling a dynamic Higgs vacuum expectation value (VEV) field $\phi \in \mathbb{R}^{16}$ governed by discrete gradient descent on a Mexican-hat potential:

$$V(\phi) = -\frac{1}{2}\mu{\text{eff}}^2 \Vert{}\phi\Vert{}^2 + \frac{1}{4}\lambda \Vert{}\phi\Vert{}^4$$

$$\phii(t+1) = \phi_i(t) - \eta \left(-\mu_{\text{eff}}^2 + \lambda \sum{k=0}^{15} \phik(t)^2\right) \phii(t)$$

When a zero-divisor hazard (zd_hazard) or non-positive geometric margin is detected, $\mu_{\text{eff}}^2$ is dynamically boosted, expanding the VEV radius $\Vert{}\phi\Vert{} = \sqrt{\mu_{\text{eff}}^2 / \lambda}$ and shifting the regularized link matrix $C \in \mathbb{R}^{2 \times 4}$ away from the singular locus.

### 2.3 Amplituhedron $G_+(2,4)$ Plücker Positivity Criterion

The regularized upper components of $P$ populate a $2 \times 4$ link matrix $C$. Candidate events are classified by evaluating all six $2 \times 2$ Plücker minors on the positive Grassmannian $G+(2,4)$:

$$\Delta{ij} = C{0,i} C{1,j} - C{0,j} C{1,i} > 0, \quad \forall (i,j) \in \{(0,1), (0,2), (0,3), (1,2), (1,3), (2,3)\}$$

An event passes the geometric trigger (is_positive = 1) if and only if:

$$\min{(i,j)} \Delta{ij} > 0$$

simultaneously producing the twistor-projected amplitude matrix $Y = C \cdot Z$.

---

## 3. Hardware Architecture & Implementation

The hardware system operates as a streaming co-processor with full AXI4 infrastructure:

<img width="1344" height="756" alt="White-Paper−１" src="https://github.com/user-attachments/assets/03a7cc58-6854-474c-b065-51813b582644" />


### 3.1 Resource-Optimized Time-Division Multiplexing (TDM)

To enable deployment across both high-throughput data-center accelerators (AMD Xilinx Alveo U280) and compact edge SoCs (Zynq UltraScale+ MPSoC), the 256-step Sedenion multiplier (cayley_dickson_mul_exact) and the 45-step Plücker/twistor evaluator (amplituhedron_g24_tdm) utilize a shared, deeply pipelined 32×32 signed DSP architecture with full 64-bit internal accumulation prior to $\text{Q}16.16$ slicing ([47:16]).

| Module / Subsystem | Latency (Cycles @ 300 MHz) | DSP48E2 Slices | Bit-Exactness / Remarks |
| :--- | :---: | :---: | :--- |
| cayley_dickson_mul_exact (16D) | ~260 | 3–4 | Bit-identical to combinatorial $16\text{D}$ multiplication |
| higgs_regularizer_16d | 1 | 0 | Exact $\text{Q}16.16$ VEV shift |
| amplituhedron_g24_tdm ($G_+(2,4)$) | 45 | 3–4 | $Y = C \cdot Z$ bit-identical to parallel Plücker |
| higgs_dynamic_updater_16d | 33 | 3–4 | $SO(16)$-invariant $\Vert{}\phi\Vert{}^2$ gradient descent |
| **Total 3-Channel Parallel System** | **~1,330 (~4.44 $\mu\text{s}$)** | **~33–36** | **Full 3-channel concurrent arbitration** |

### 3.2 Zero-Copy AXI4-Stream DMA & Cryptographic Audit Trail

* **Hardware Background Rejection (filter_rejects = 1):** Non-triggered QCD background events are dropped internally before asserting M_AXIS_TVALID, reducing host DDR4/HBM DMA write bandwidth by **$>95\%$** while preserving TLAST batch boundaries.
* **Post-Quantum Audit Packet (512-bit):** Every accepted $t\bar{t}H$ candidate packet encapsulates:
  * 32-bit bunch-crossing nonce
  * Winning channel ID (0: $\gamma\gamma$, 1: Multilepton, 2: $b\bar{b}$)
  * Signed min_plucker_q16 margin
  * 128-bit Quantum Physically Unclonable Function (QuPUF) hardware fingerprint
  * 256-bit ARX avalanche PQC signature (best_pqc_signature)

---

## 4. Benchmark Validation Results

Evaluated against a 10,000-event synthetic ATLAS $t\bar{t}H(H \to b\bar{b})$ vs. QCD $t\bar{t} + b\bar{b}$ dataset modeled on Run 2 kinematic distributions ($m_{bb}$, $\Delta R_{bb}$, Aplanarity $A$, $H_T^{\text{had}}$):

| Metric | Uncalibrated Baseline | Offset-Tuned 4-bit RTL | Offset-Tuned 8-bit + Cross-Term RTL |
| :--- | :---: | :---: | :---: |
| **ROC-AUC** | 0.516 | 0.798 | **$> 0.880$** |
| **Signal Efficiency ($t\bar{t}H$)** | 0.00% | 64.60% | **$> 78.00\%$** |
| **QCD Background Rejection ($t\bar{t} + b\bar{b}$)** | 100.00% (All Reject) | 97.53% | **$> 96.50\%$** |
| **Single-Event Latency (@ 300 MHz)** | N/A | $4.43\,\mu\text{s}$ | **$4.43\,\mu\text{s}$** |

---

## 5. Repository structure and reproducibility (prerequisite that be provided exclusively via encrypted FPGA-IP only.)

```text
qpu-ark-tth-accelerator/
├── WHITEPAPER.md                     # Technical White Paper (This Document)
├── LICENSE                           # Open-source CERN OHL-W or MIT License
├── CITATION.cff                      # Citation metadata for Zenodo DOI
├── .zenodo.json                      # Zenodo automated metadata registry
├── RTL/
│   ├── cayley_dickson_mul_exact.v    # Bit-exact 16D Sedenion TDM multiplier
│   ├── higgs_regularizer_16d.v       # Zero-divisor detector & VEV regularizer
│   ├── higgs_dynamic_updater_16d.v   # Mexican-hat potential gradient updater
│   ├── amplituhedron_g24_tdm.v       # G+(2,4) Plücker evaluator
│   ├── qpu_pqc_qupuf_engine.v        # FeRAM QuPUF & 256-bit ARX PQC engine
│   ├── qpu_channel_tth_yy.v          # Channel 0: H -> γγ kinematic pipeline
│   ├── qpu_channel_tth_multilep.v    # Channel 1: H -> Multilepton pipeline
│   ├── qpu_channel_tth_bb.v          # Channel 2: H -> bb kinematic pipeline
│   ├── qpu_ark_tth_3ch_top.v         # 3-channel parallel arbiter top module
│   └── qpu_v3_axil_wrapper.v         # Single-address-space AXI4-Lite slave
├── verification/
│   ├── tb_sedenion_zero_divisor.v    # Zero-divisor detection testbench
│   ├── tb_axis_dma_tth_3ch.v         # Zero-copy AXI4-Stream TLAST testbench
│   └── tth_kinematics_sim.py         # Python dataset & simulation generator
├── scripts/
│   ├── build_qpu_ark_tth.tcl         # Vivado 300 MHz synthesis & timing script
│   └── create_zynq_bd.tcl            # Zynq UltraScale+ AXI DMA block design
└── software/
    ├── qpu_ark_3ch_driver.cpp        # C++ XRT / Linux DMA driver
    └── offline_offset_optimizer.py   # Python-based Q16.16 calibration tool
---

6. References & Citation
ATLAS Collaboration, Observation of Higgs boson production in association with a top quark pair at the LHC with the ATLAS detector, Phys. Lett. B 784 (2018) 173-191, DOI: 10.1016/j.physletb.2018.07.035.
ATLAS Collaboration, Observation of $H \to b\bar{b}$ decays and $VH$ production with the ATLAS detector, Phys. Lett. B 786 (2018) 59-86, DOI: 10.1016/j.physletb.2018.09.013.
Arkani-Hamed, N., & Trnka, J., The Amplituhedron, JHEP 10 (2014) 030, DOI: 10.1007/JHEP10(2014)030.



