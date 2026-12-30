{
  "title": "QPU-ARK: Sedenion-Amplituhedron Hardware Accelerator for Real-Time Multi-Channel ttH Event Triggering and Cryptographic Auditability",
  "upload_type": "software",
  "publication_date": "2026-12-30",
  "version": "v3.0.0",
  "language": "eng",
  "description": "<p><strong>QPU-ARK</strong> is a deterministic, non-von Neumann FPGA hardware accelerator developed by Deagletworks Inc. for ultra-low-latency (&lt;4.5 &mu;s at 300 MHz) real-time event filtering across the three primary Higgs–top associated production (pp &rarr; ttH) decay channels at the CERN Large Hadron Collider (LHC): H &rarr; &gamma;&gamma;, H &rarr; Multilepton (WW*/ZZ*/&tau;&tau;), and H &rarr; bb&#772;.</p><p>The architecture projects 8-bit quantized kinematic observables and second-order cross-correlations into a 16-dimensional Cayley–Dickson (Sedenion) algebra register, regularizes algebraic zero-divisors via a closed-loop Mexican-hat mass-generation operator, evaluates Pl&uuml;cker positivity on the positive Grassmannian G<sub>+</sub>(2,4), and binds accepted candidate packets to a QuPUF hardware fingerprint and 256-bit ARX post-quantum cryptographic (PQC) signature prior to zero-copy AXI4-Stream DMA transfer.</p>",
  "creators": [
    {
      "name": "Deagletworks Research & Engineering Team",
      "affiliation": "Deagletworks Inc."
    }
  ],
  "contributors": [
    {
      "name": "Deagletworks Inc.",
      "type": "HostingInstitution"
    }
  ],
  "access_right": "open",
  "license": "Apache-2.0",
  "communities": [
    {
      "identifier": "zenodo"
    }
  ],
  "subjects": [
    {
      "term": "High Energy Physics - Experiment",
      "identifier": "hep-ex",
      "scheme": "url"
    },
    {
      "term": "Hardware Architecture",
      "identifier": "cs.AR",
      "scheme": "url"
    }
  ],
  "keywords": [
    "CERN",
    "LHC",
    "ATLAS",
    "Higgs Boson",
    "Top Quark",
    "ttH",
    "Amplituhedron",
    "Positive Grassmannian",
    "Sedenions",
    "Cayley-Dickson Algebra",
    "Mexican-Hat Mass-Generation Operator",
    "FPGA",
    "Hardware Trigger",
    "AXI4-Stream",
    "Zero-Copy DMA",
    "Post-Quantum Cryptography",
    "QuPUF",
    "QPU-ARK"
  ],
  "related_identifiers": [
    {
      "identifier": "10.1016/j.physletb.2018.07.035",
      "relation": "isSupplementTo",
      "scheme": "doi"
    },
    {
      "identifier": "10.1016/j.physletb.2018.09.013",
      "relation": "isSupplementTo",
      "scheme": "doi"
    },
    {
      "identifier": "10.1007/JHEP10(2014)030",
      "relation": "cites",
      "scheme": "doi"
    }
  ],
  "notes": "Developed by Deagletworks Inc. Complete release package containing Verilog-2005 RTL modules, SystemVerilog/Verilog testbenches, Xilinx Vivado 300 MHz synthesis & Zynq UltraScale+ Block Design Tcl scripts, and PYNQ AXI4-Lite/AXI4-Stream DMA host drivers."
}
