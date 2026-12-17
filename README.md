# OrganTox-LLM

**OrganTox-LLM** is a fine-tuned **Qwen3.5-4B** LoRA model for structured **organ-level chemical toxicity prediction**. Given a molecule's chemical structure (SMILES), RDKit physicochemical descriptors, and PAINS/Brenk structural alerts, it outputs target organ toxicity assessments across five endpoints in machine-readable JSON format.

Built for the **Adaption x HackCulture Adaptive Intelligence Challenge**.

---

## Key Features

- **Multi-Endpoint Organ Toxicity:** Predicts toxicity across five target organ toxicity endpoints in structured JSON format.
- **Leakage-Free Validation:** Uses **Bemis-Murcko scaffold splitting** so the test set evaluates on unseen core molecular scaffolds rather than random splits.
- **Cheminformatics Enrichment:** Pairs canonicalized SMILES with **RDKit** physicochemical descriptors and **PAINS / Brenk** structural alerts.
- **Unified Datasets:** Integrates **TOXRIC** organ toxicity tables (unified on TAID and canonical SMILES, including Cardiotoxicity-10) with **Tox21**.

---

## Model & Training Details

| Component | Details |
| :--- | :--- |
| **Base Model** | `Qwen/Qwen3.5-4B` |
| **Training Run Name** | `adaption_qwen3_5_4b_chem_toxicity_json_evals_75df8119` |
| **Training Method** | LoRA Supervised Fine-Tuning (Adaption Labs AutoScientist) |
| **Dataset** | Unified TOXRIC & Tox21 (`chem_toxicity_json_evals`, 3,000 rows in Adaption run; 19,887 unified compounds) |
| **Splitting Strategy** | Bemis-Murcko scaffold split |
| **Output Format** | Structured JSON across five organ toxicity endpoints |

---

## Links

- **Hugging Face:** `https://huggingface.co/PavanRaju2006/adaption_chem_toxicity_json_evals`
- **Kaggle:** `https://www.kaggle.com/models/pavanrajuc/adaption_chem-063ef1ce-0ec3-4de1-b93e-795aafa12e83`

---

## Repository Structure

```text
Organ_Tox/
├── src/                # Data processing, feature extraction, and evaluation scripts
├── .gitignore
└── README.md
