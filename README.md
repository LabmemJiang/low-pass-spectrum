# Random columns of low-pass Fourier frames

**Kenan Jiang and Chengjian Xu** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/low-pass-spectrum)

Fix a consecutive band of rows in a discrete Fourier matrix and sample the columns. The limiting spectral distribution is described by a Bernoulli compression on the integer line. The paper determines the support and both endpoint masses, and gives a strictly positive fourth-moment difference from the MANOVA law.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
