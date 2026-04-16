# CNN Three-Way Decision Herb Recognition Thesis

LaTeX source and final PDF for the undergraduate thesis:

- Title: `基于成本敏感三支决策的中药材图像分类系统研究`
- Author: `梁栋`
- Student ID: `225702223`
- Advisor: `张旭光 教授`

## Dataset Source / 实验材料来源

The experiments in this thesis are based on the public dataset:

- `NB-TCM-CHM` (Ningbo Traditional Chinese Medicine Chinese Herb Medicine)
- DOI: `10.17632/2kjmzjyrmd.3`
- Contributors: `Dingcheng Tian`, `Cui Zhou`, `Yu Wang`, `Ruyi Zhang`, `Yudong Yao`

The thesis uses locally cleaned and reorganized subsets derived from this dataset:

- `Dataset_1_Cleaned-有背景`
- `Dataset_2_Cleaned-无背景`

Raw dataset images are not included in this repository.

## Repository Layout

- `cuzthesis_tcm.tex`: main thesis entry point
- `src/common/tcm_initialization.tex`: cover metadata
- `src/tcm_thesis/`: thesis chapters, abstract, acknowledgement, appendix
- `bibliography/references.bib`: bibliography database
- `figures/tcm/`: thesis figures exported from completed experiments
- `cuzthesis_tcm.pdf`: final compiled thesis PDF

## Build

Recommended toolchain: `XeLaTeX + BibTeX`

```bash
xelatex cuzthesis_tcm.tex
bibtex cuzthesis_tcm
xelatex cuzthesis_tcm.tex
xelatex cuzthesis_tcm.tex
```

## Output

The final deliverable PDF is:

- `cuzthesis_tcm.pdf`

This repository is intended to open directly to a thesis-ready PDF and the matching source tree.
