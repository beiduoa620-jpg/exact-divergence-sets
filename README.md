# Exact Divergence Sets of Fourier Series

**Xudong Lai and [Siyu Liu](https://orcid.org/0009-0008-3992-4653)**  
Preliminary Research Manuscript · Not peer reviewed · v1.0.0 · 22 December 2026

[Read the paper](paper/main.pdf) · [Download the PDF](https://github.com/beiduoa620-jpg/exact-divergence-sets/releases/download/v1.0.0/exact-divergence-sets-v1.0.0.pdf) · [Release and LaTeX sources](https://github.com/beiduoa620-jpg/exact-divergence-sets/releases/tag/v1.0.0) · [Zenodo archive](https://zenodo.org/records/25534223)

**Review status.** ChatGPT generated most of the text. Human checking and understanding cover most of Part I. The remaining material awaits human review. See the [AI disclosure](AI_USAGE.md).

## Abstract

For an integrable function $f$ on the circle, let $D$ and $K$ denote the divergence and unboundedness sets of its symmetric Fourier partial sums. We characterize $(D,K)$ for continuous real functions by weighted lengths on adjacent arcs and for the disc algebra by an arc density condition.

In both classes and in every $L^p$ with $1<p\le\infty$, the possible sets $K$ are precisely the null $G_\delta$ sets. Ul'yanov asked whether every such set $E$ admits a continuous real function with $D=K=E$. The answer is negative even for bounded functions. Indeed, if $f\in L^\infty$ and $K$ is dense in an open arc, every nonempty open subarc contains a nonempty perfect subset of $D\setminus K$. For every null $G_\delta$ set $E$, however, there is a real $f\in\bigcap_{1\le p<\infty}L^p$ with $D=K=E$.

The class of divergence sets increases strictly from the disc algebra to continuous real functions and then to bounded real functions. We exhibit both strict inclusions using functions with uniformly bounded partial sums.

**MSC 2020:** 42A20 (primary); 30B30, 42A50 (secondary).

## Build the PDF

With TeX Live, including pdfLaTeX, BibTeX and `latexmk`, run the following from the repository root or the extracted source directory:

```sh
cd paper
latexmk -norc -pdf -pdflatex='pdflatex -no-shell-escape %O %S' main.tex
```

The main file is [main.tex](paper/main.tex), and the bibliography is [references.bib](paper/references.bib). To verify the downloaded PDF and LaTeX archive, save both alongside the release's `SHA256SUMS` and run `shasum -a 256 -c SHA256SUMS`.

## Citation

Xudong Lai and Siyu Liu. *Exact Divergence Sets of Fourier Series*. Preprint, version 1.0.0. Zenodo, 2026. [https://doi.org/10.5281/zenodo.25534223](https://doi.org/10.5281/zenodo.25534223).

[Citation metadata](CITATION.cff) · [License: CC BY 4.0](RIGHTS.md)
