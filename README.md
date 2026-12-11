<p align="center">
  <img src="frontpage.png" alt="All About Human Diseases Cover" width="420" />
</p>

[![Disease entries](https://img.shields.io/badge/Disease%20entries-882-green.svg)](#-manuscript-contents)
[![Appendices](https://img.shields.io/badge/Appendices-6-orange.svg)](#-manuscript-contents)
[![License](https://img.shields.io/badge/License-Copyright%202026-red.svg)](#-author--copyright)

**Author:** Chaman Singh Verma  
**Repository:** [github.com/csv610/human_diseases_book](https://github.com/csv610/human_diseases_book)  
**PDF snapshot:** [human_diseases.pdf](human_diseases.pdf) *(3,547 pages, approximately 72 MB)*

---

## 📖 Overview

***All About Human Diseases: An Organ-Categorized Medical Reference*** is an encyclopedic medical reference containing **882 disease and clinical-condition entries**. The master manuscript lists the entries alphabetically, while the appendices provide organ-system, classification, prevalence, glossary, quick-reference, and source material.

Designed for medical students (MBBS, MD, DO), board exam candidates (USMLE Step 1/2/3, PLAB, MRCP), physicians, and healthcare professionals, this volume unifies Internal Medicine, General Surgery, Pediatrics, Obstetrics & Gynecology, Neurology, Psychiatry, Dermatology, Toxicology, Geriatrics, and Pain Medicine into a single structured volume.

---

## ✨ Key Features & Structure

- **🔤 Alphabetical manuscript order**: Individual disease files are included by name in `human_diseases.tex`, from Abdominal Aortic Aneurysm through Zollinger–Ellison Syndrome.
- **📚 Consistent clinical headings**: Entries generally cover overview, causes, risk factors, symptoms, progression, complications, diagnosis, prevention, treatment, living with the condition, and outlook.
- **📑 Reference appendices**: Six appendices provide organ-system mapping, quick reference, classification, prevalence, glossary, and references.
- **⚙️ Professional LaTeX Typesetting**: Typeset in Computer Modern (`book` class) with dynamic running headers (`fancyhdr`), left-aligned chapter titles (`titlesec`), full hyperlinked Table of Contents, and hyperlinked subject Index (`makeindex`).
- **🎨 High-Resolution Front Cover**: Custom full-page front cover artwork integrated as page 1.

---

## 📊 Manuscript Contents

| Content | Count |
| :--- | ---: |
| Disease and clinical-condition entries | **882** |
| Reference appendices | **6** |
| Total files included by `human_diseases.tex` | **888** |

The source is not divided into organ-system chapters. Each disease entry is an individual chapter-level LaTeX file, included alphabetically in the master file. Organ-system organization is supplied through the appendices rather than through the main inclusion order.

---

## 📂 Repository Structure

```
human_diseases_book/
├── chapters/              # Individual disease entries and six appendices
│   ├── Abdominal_Aortic_Aneurysm.tex
│   ├── Abnormal_Uterine_Bleeding.tex
│   ├── ...
│   └── appendix_references.tex
├── frontpage.png          # High-Resolution Book Cover Artwork
├── human_diseases.tex     # Master LaTeX Source & Configuration File
├── human_diseases.pdf     # Checked-in compiled PDF snapshot
├── .gitignore             # Git Ignore Configuration for LaTeX Build Files
└── README.md              # Project Documentation
```

---

## 🛠️ Local Compilation Instructions

To build the PDF manuscript locally using `pdflatex` and `makeindex`:

### Prerequisites
- TeX Live / MikTeX distribution (`pdflatex`, `makeindex`)
- Required TeX packages: `geometry`, `fancyhdr`, `titlesec`, `hyperref`, `pdfpages`, `makeidx`, `microtype`, `tabularx`, `amsmath`

### Build Commands

```bash
# Clone the repository
git clone git@github.com:csv610/human_diseases_book.git
cd human_diseases_book

# Compile PDF (Pass 1)
pdflatex -interaction=nonstopmode human_diseases.tex

# Generate Index
makeindex human_diseases.idx

# Compile PDF (Pass 2 - Resolve Cross-References & Index)
pdflatex -interaction=nonstopmode human_diseases.tex

# Compile PDF (Pass 3 - Finalize the Table of Contents and References)
pdflatex -interaction=nonstopmode human_diseases.tex
```

---

## 👤 Author & Copyright

**Author:** Chaman Singh Verma  
**Copyright:** © 2026 Chaman Singh Verma. All rights reserved.  

*Medical Disclaimer: This publication is intended solely for educational, academic, and reference purposes. It does not constitute medical advice or substitute for clinical judgment by a licensed healthcare professional.*
