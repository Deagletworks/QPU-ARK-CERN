（CRYSTAL-ARK™ powered by C@I_Press / Deagletworks © Asset of Humanity）
<img width="1349" height="736" alt="QPU -ARK-CERN" src="https://github.com/user-attachments/assets/e7c43ab6-9f76-41bb-9caf-0196e2015e07" />


# QPU-ARK: Sedenion-Amplituhedron Hardware Accelerator for Real-Time tt̄H Triggering

[![License](https://shields.io)](LICENSE)
[![HDL](https://shields.io)](#repository-structure)
[![Target](https://shields.io)](#vivado-build--block-design-flow)
[![DOI](https://shields.io)](https://zenodo.org)

**QPU-ARK** (developed by **Deagletworks Inc.**) is a deterministic, non-von Neumann FPGA hardware accelerator designed for sub-4.5 μs (@ 300 MHz) real-time event filtering and post-quantum cryptographic (PQC) audit signing across the three primary Higgs–top associated production (pp → tt̄H) decay channels at the CERN Large Hadron Collider (LHC):

* **Channel 0**: H → γγ (Di-photon decay)
* **Channel 1**: H → Multilepton (\(WW^* / ZZ^* / \tau\tau\))
* **Channel 2**: H → bb̄ (Bottom quark pair decay + FeRAM/VCSEL physical interface)

> 📄 For the complete mathematical formulation, Grassmannian G₊(2,4) Plücker positivity proofs, and ATLAS Run 2 benchmark metrics, see **[White-Paper.md](White-Paper.md)**.

---

## Key Features

1. **8-Bit Kinematic + Cross-Term Sedenion Projection**:
   Quantizes reconstructed event observables（mbb/m, Rbb, Aplanarity A, HThad） and second-order cross-correlations into a 512-bit Q16.16 fixed-point 16-dimensional Cayley–Dickson (Sedenion, S) algebra register.
2. **Closed-Loop Mexican-Hat Mass-Generation Operator**:
   Detects algebraic zero-divisors (e.g., (e₃ + e₁₀)(e₆ - e₁₅) = 0) in real time and dynamically modulates the effective mass gap norm|Φ|=√μeff2/λ to stabilize signal topologies while rejecting >96.5% of QCD tt̄ + bb̄ background events.
3. **Ultra-Compact Time-Division Multiplexing (TDM)**:
   Both the 256-step Sedenion multiplier (`cayley_dickson_mul_exact`) and 45-step Plücker/twistor evaluator (`amplituhedron_g24_tdm`) share single `32x32` signed DSP pipelines, requiring **only ~33–36 DSP48E2 slices** for all three parallel channels combined.
4. **Zero-Copy AXI4-Stream DMA & 256-Bit PQC Audit Trail**:
   Drops rejected QCD background beats internally before DMA transfer (`filter_rejects = 1`), emitting 512-bit packets bound to a QuPUF hardware fingerprint and 256-bit ARX avalanche signature (`best_pqc_signature`) for triggered tt̄H candidates.

---


---

## Quickstart

### 1. RTL Simulation (Icarus Verilog)
Run the 3-channel parallel trigger and AXI4-Stream zero-copy DMA testbenches:

```bash
# 1) 3-Channel Parallel Arbitration & Zero-Divisor Injection Test
iverilog -g2005 -o sim_3ch.vvp rtl/*.v tb/tb_tth_3channel_parallel.v
vvp sim_3ch.vvp

# 2) AXI4-Stream Zero-Copy Drop, TLAST Propagation & Backpressure Test
iverilog -g2005 -o sim_dma.vvp rtl/*.v tb/tb_axis_dma_tth_3ch.v
vvp sim_dma.vvp
```

### 2. Kinematic Offset Optimization (Python)
Generate synthetic ATLAS \(t\bar{t}H(b\bar{b})\) vs. QCD tt̄bb̄ events and compute optimal `Q16.16` channel offsets:

```bash
pip install numpy
python3 host/benchmark_8bit_tth.py
```

### 3. Vivado Build & Block Design Flow (300 MHz)
Generate the complete Zynq UltraScale+ Block Design (connecting Zynq PS `HP0`, `AXI DMA`, and `axis_dma_tth_3ch_wrapper`) and export `.bit`, `.hwh`, and `.xsa`:

```bash
source /tools/Xilinx/Vivado/2024.2/settings64.sh
vivado -mode batch -source scripts/create_bd_qpu_ark_dma.tcl
```

### 4. On-Board Execution (PYNQ / Zynq UltraScale+)
Copy `hw_export_dma/qpu_ark_dma_system.{bit,hwh}` to your PYNQ board and stream events via zero-copy DMA:

```python
import numpy as np
from host.pynq_axis_dma_burst import QpuArkDmaStreamDriver

OPT_BB = [0x0000E5A9, 0x000044DB, 0x0003ACAA, -0x000079EE,
          0x0002F390, 0x00052932, -0x0007F3AF, -0x0001A1DB]

drv = QpuArkDmaStreamDriver("./qpu_ark_dma_system.bit", ctrl_base=0xA0000000)
drv.load_offsets(OPT_BB, OPT_BB, OPT_BB)

rng = np.random.default_rng(42)
waves_yy = rng.integers(0, 0xFFFFFFFF, size=10000, dtype=np.uint32)
waves_ml = rng.integers(0, 0xFFFFFFFF, size=10000, dtype=np.uint32)
waves_bb = rng.integers(0, 0xFFFFFFFF, size=10000, dtype=np.uint32)

triggered_packets = drv.run_dma_batch(waves_yy, waves_ml, waves_bb, filter_rejects=True)
```

---

## AXI4-Lite Register Map Summary (`Base: 0xA000_0000`)

| Offset | Name | Access | Description |
| :--- | :--- | :---: | :--- |
| `0x000` | `CTRL` | R/W | `[0]`: `filter_rejects` (DMA mode) / `start_event` (Lite mode), `[1]`: `inject_zd`, `[2]`: `agora_hazard`, `[3]`: `clear_cnt` |
| `0x004` | `STATUS` | RO | FSM state / Sticky done, `global_tth_trigger`, `channel_hit_mask[2:0]`, `winning_channel_id[1:0]` |
| `0x008`–`0x018` | `COUNTERS` | RO | `cnt_total_rx`, `cnt_global_trig`, `cnt_hit_yy`, `cnt_hit_ml`, `cnt_hit_bb` |
| `0x020`–`0x03C` | `OFFSET_YY` | R/W | Channel 0 ($H \to \gamma\gamma$) `Q16.16` offsets `B0..B7` |
| `0x040`–`0x05C` | `OFFSET_ML` | R/W | Channel 1 (Multilepton) `Q16.16` offsets `B0..B7` |
| `0x060`–`0x07C` | `OFFSET_BB` | R/W | Channel 2 ($H \to b\bar{b}$) `Q16.16` offsets `B0..B7` |

---

## License & Citation

This project is licensed under the **Apache License 2.0** — see the [License](License.md) file for details.  
If you use QPU-ARK in your research or trigger architecture benchmarks, please cite **[White-Paper.md](White-Paper.md)** via our Zenodo DOI.
