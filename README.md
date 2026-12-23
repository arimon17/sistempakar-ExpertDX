# ExpertDX — Expert System for Computer & Laptop Failure Diagnosis

A Python-based expert system that helps users diagnose possible computer and laptop hardware failures based on observed symptoms, complete with confidence levels and recommended repair steps.

Built as a final project for the Expert Systems course, Informatics Department.

---

## Overview

ExpertDX stores the knowledge of an experienced technician into a structured knowledge base, then uses it to analyze symptoms reported by the user and produce a diagnosis along with its certainty value. The system supports six common hardware failure types, derived from 22 symptoms and 24 IF-THEN rules.

---

## Features

- Symptom-based diagnosis across 6 hardware failure categories
- Forward Chaining inference engine
- Certainty Factor for quantifying diagnosis confidence
- Full transparency: active rules, inference path, and CF calculation details shown to the user
- Multi-diagnosis output — the system does not force a single answer when symptoms are ambiguous
- Repair steps and estimated cost per diagnosis
- Automatic consultation history per session
- Responsive UI with dark and light mode support

---

## Supported Diagnoses

| Code | Diagnosis |
|------|-----------|
| D01  | RAM Failure |
| D02  | Hard Disk / SSD Failure |
| D03  | CPU Overheating |
| D04  | Power Supply / Battery Failure |
| D05  | VGA / GPU Failure |
| D06  | Operating System Corruption |

---

## Tech Stack

- Language: Python 3.10+
- Framework: Streamlit
- Knowledge Base: JSON
- Inference Method: Forward Chaining
- Uncertainty Handling: Certainty Factor
- Deployment: local Streamlit runtime; no public deployment is available yet
- Version Control: Git + GitHub

---

## Project Structure

```
project_sistempakar/
├── app.py                  # Main Streamlit interface
├── knowledge_base.py       # Knowledge base loader and validator
├── inference_engine.py     # Forward Chaining implementation
├── certainty_factor.py     # Certainty Factor calculation
├── requirements.txt        # Python dependencies
└── data/
    ├── gejala.json         # 22 symptoms (G01–G22)
    ├── kerusakan.json      # 6 diagnoses with solutions and cost estimates
    └── rules.json          # 24 IF-THEN rules with expert CF values
```

---

## How It Works

1. The user selects symptoms from a categorized checklist (G01–G22).
2. The Forward Chaining engine matches the selected symptoms against all 24 rules.
3. A rule is fired if all symptoms in its IF condition are present in the user's input.
4. For each fired rule, a combined CF is calculated: CF = CF_expert x CF_user.
5. When multiple rules point to the same diagnosis, parallel CF is applied: CF = CF1 + CF2 x (1 - CF1).
6. Results are sorted by CF value (highest first) and displayed with repair recommendations.

---

## Getting Started

### Prerequisites

- Python 3.10 or higher
- pip

### Installation

Clone the repository:

```
git clone https://github.com/arimon17/sistempakar-ExpertDX.git
cd sistempakar-ExpertDX
```

Install dependencies:

```
pip install -r requirements.txt
```

Run the application:

```
python -m streamlit run app.py
```

Open your browser and go to:

```
http://localhost:8501
```

---

## Live Demo

No public live demo is available yet. Run the application locally using the instructions above.

---

## Knowledge Base Summary

| Component | Count |
|-----------|-------|
| Symptoms | 22 |
| Diagnoses | 6 |
| IF-THEN Rules | 24 |
| CF Expert Range | 0.6 – 0.9 |

---

## Testing

The system was tested with 8 scenarios using black-box testing:

- S1 through S6: one specific diagnosis per failure category
- S7: ambiguous symptoms producing multiple diagnoses simultaneously
- S8: negative test — input that matches no rule, verifying graceful handling

All 8 scenarios produced results matching expectations (100% accuracy).

---

## Team

| Name | Student ID | Role |
|------|------------|------|
| Yosua Arimon Lende | 24141101021 | Team Leader |
| Fanesha Cicilia Dethan | 24141101009 | Member |
| Azaria Harun Zogara | 24141101001 | Member |

Informatics Department — Expert Systems Course

---

## License

This project was developed for academic purposes.
