# Senary – 2026 SynBio Protein Design Challenge

## Team Information

**Team Name:** Senary

**Competition:** 2026 Protein Design in SynBio Challenges

**Track:** High-Brightness and High-Thermostability GFP Design

# Project Overview

This project aims to design novel Green Fluorescent Protein (GFP) variants with both high fluorescence brightness and strong thermal stability.

According to the competition rules, the final score is determined by the product of:

* Relative fluorescence brightness
* Thermal stability retention after heat treatment

Therefore, our objective is to achieve balanced optimization rather than maximizing a single property.

# Design Strategy

The design workflow integrates:

* GFP sequence-function analysis
* Structure-aware protein engineering
* Brightness-oriented mutation selection
* Thermostability-oriented optimization
* Literature-guided mutation filtering

The design was based on the provided GFP family reference proteins and published GFP engineering studies.

Reference proteins:

* sfGFP
* avGFP
* amacGFP
* cgreGFP
* ppluGFP
* StayGold
* mBaoJin
* TGP

# Workflow

Reference GFP Collection

↓

Brightness Data Analysis

↓

Mutation Candidate Discovery

↓

Thermostability Engineering

↓

Structure-Aware Screening

↓

Candidate Validation

↓

Final Sequence Selection

# Final Submission

The final submission contains six GFP candidate sequences.

|Seq\_ID|Variant Name|Design Goal|
|-|-|-|
|1|GFP-Senary-01|Balanced|
|2|GFP-Senary-02|Thermal Stability|
|3|GFP-Senary-03|Brightness|
|4|GFP-Senary-04|Balanced|
|5|GFP-Senary-05|TGP-Inspired|
|6|GFP-Senary-06|Exploratory|

The corresponding sequences are provided in:

submission\_Senary.csv

# Environment

No model training was performed in the final submission repository.

The repository serves as a reproducible record of the design process and final candidate sequences.

Recommended environment:

* Python 3.10+
* pandas (optional)
* numpy (optional)

# Reproducibility

The design rationale is fully described in:

methodology\_Senary.pdf

The final sequences are provided in:

submission\_Senary.csv

# Repository Contents

README.md

submission\_Senary.csv

methodology\_Senary.pdf

# Notes

Before official submission, all candidate sequences should be checked against the official Exclusion\_List.csv provided by the competition organizers to ensure compliance with submission requirements.

# Team Senary

2026 SynBio Protein Design Challenge

