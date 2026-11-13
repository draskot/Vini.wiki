# Welcome to the VINI 6.0 Wiki

**VINI** is an open-source, multi-tier virtual drug-screening and cancer modeling orchestrator designed for high-performance computing (HPC) clusters, combining small-molecule docking, protein docking, and quantum mechanics with metabolic pathway analysis.

**Primary Installation & Quick Start Guide:**  
For current VINI 6.0 system requirements and installation steps, please see the main **[README.md](https://github.com)** on the repository home page.

## Core Architecture & HPC Workflow (VINI 6.0)
* **Workload Management:** Asynchronous multi-node **SLURM** batch generation optimized for CPU and GPU partitions.
* **Quantum & Docking Engines:** Integrates AutoDock Vina, Rosetta, MOPAC, AlphaFold, Open Babel, UCSF Chimera, and RDKit.
* **Pathway Analysis:** Evaluates single-agent and multi-drug combinations across cancer pathways using eigenvalue calculations.

## Genomic & Cell-Line Data Integration (VINI 6.0 — CCLE)
Due to intermittent availability and access issues with COSMIC, **VINI 6.0 has migrated to the Cancer Cell Line Encyclopedia (CCLE)** for cell-line expression and mutation profiling. Current data retrieval and receptor mapping are handled directly by:
* **`get_cell_line_expressions.py`** — Retrieves and processes gene expression profiles from CCLE.
* **`get_cell_line_mutations.py`** — Retrieves and processes somatic mutation data from CCLE.

## Legacy Documentation & Auxiliary Utilities
The Wiki subpages below document older COSMIC workflows (now superseded by the CCLE scripts above) as well as auxiliary utilities:

* **Deprecated COSMIC Workflows (Legacy):** [[Cell line expression and mutations]], [[Cosmic TOKEN]], [[Downloading cell line expression and mutation from Cosmic]], [[Gene expression script]], [[Gene mutation script]]
* **Sequence & GUI Utilities:** [[Find Longest Open Reading Frame in RNA sequence]], [[Razvoj Vini grafičkog sučelja]] *(GUI development notes in Croatian)*

## Reference
Tomić, D., et al. (2018). Evaluation of the efficacy of cancer drugs by using the second largest eigenvalue of metabolic cancer pathways. *Journal of Computer Science & Systems Biology*, 11(3), 240–248. [https://doi.org](https://doi.org)