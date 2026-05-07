# RiboC2F: Coarse-to-Fine Cascaded Flow Matching for Protein-Conditioned RNA Co-Design

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**RiboC2F** is a protein-conditioned framework for joint RNA **sequence–structure co-design**, formulated as a coarse-to-fine cascaded flow-matching process. The coarse stage solves the protein-driven *pose* sub-problem (placing the RNA on the receptor), and the fine stage solves the intrinsic *fold* sub-problem (assigning local geometry and nucleotide identities). Classifier guidance is applied at the fine stage to suppress steric clashes.

> **Anonymous submission.** This repository is released for double-blind review. All identifying information has been stripped.

---

## Highlights

- **Two-stage factorization**: pose (coarse) and fold (fine) are solved sequentially with separate latent representations.
- **Protein-conditioned**: cross-attention to a frozen protein representation drives the docking stage.
- **Joint sequence–structure**: nucleotide identities and backbone geometry are co-designed in the fine stage.
- **Classifier guidance**: gradient-based guidance against an auxiliary clash predictor at sampling time.

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Data

Datasets and processed snapshots should be placed under `./data/`. Please follow the curation procedure described in the paper appendix; we do not redistribute raw PDB files.

---

## Usage

### Training

- **Pre-training** (default parameters; 4 GPUs)
```bash
accelerate launch --num_processes=4 --gpu_ids=0,1,2,3 train_pretraining.py
```

- **Ligand-binding training** (default parameters; 2 GPUs)
```bash
accelerate launch --num_processes=2 --gpu_ids=0,1 train.py
```

> Adjust dataset paths / batch sizes / checkpoints in the config files under `config/`.

---

## Repository Structure (high-level)

- `train_pretraining.py` — geometric pretraining on RNA structures
- `train.py` — protein-conditioned cascaded training
- `infer.py` — sampling
- `config/` — training and evaluation configs
- `src/` — model, data, and utility modules
- `data/` — dataset folder (place processed snapshots here)

---

## Acknowledgements

We build upon the following open-source projects:

- [protein-frame-flow](https://github.com/microsoft/protein-frame-flow)
- [rna-backbone-design](https://github.com/rish-16/rna-backbone-design)
- [se3_diffusion](https://github.com/jasonkyuyim/se3_diffusion)
- [MMDiff](https://github.com/Profluent-Internships/MMDiff)
- [geometric-rna-design](https://github.com/chaitjo/geometric-rna-design)

---

## License

This project is released under the MIT License (see `LICENSE`).
