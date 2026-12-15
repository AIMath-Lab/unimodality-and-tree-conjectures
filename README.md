# Unimodality and tree conjectures for the principal specializations of chromatic symmetric functions

**Authors:** Ali Abdoli Masinan, Farid Aliniaeifard, Ayda Ataiy, and Mohammad Reza Rahmani

## Paper

- [Read or download the paper (PDF)](UnimodalityAndTreeConjectures.pdf)
- [LaTeX source](UnimodalityAndTreeConjectures.tex)

## Abstract

Let $X_G(k;q)=X_G(q,q^2,\ldots,q^k)$ enumerate proper colorings of a graph $G$ with colors in $[k]$, weighted by their color sum. We conjecture that $X_G(n;q)$ is unimodal for every simple graph on $n$ vertices, with particular emphasis on trees. We prove that, for each $n$, unimodality holds for every $n$-vertex graph once the number of colors is sufficiently large. We also study the moments of the color-sum distribution and report computational verification of the Loehr–Warrington conjecture for trees with up to 26 vertices and the unimodality conjecture for trees with up to 25 vertices. We express all centered moments for arbitrary graphs using rational functions; for trees, these functions are generating polynomials for unions of spanning subtrees. In particular, second moments with varying numbers of colors recover the distance polynomial of a tree. A root-of-unity evaluation of $X_T(n;q)$ recovers the number of leaves. These results provide structural evidence for the tree conjecture of Loehr and Warrington. We also propose a hypothesis that, among trees of a fixed order, the variance of the coefficient list of $X_T(n;q)$ determines the tree, and computationally verify it for trees with up to 24 vertices.

## Authors and affiliations

- **Ali Abdoli Masinan** — Department of Mathematical Sciences, Sharif University of Technology, Tehran, Iran.
- **Farid Aliniaeifard** — Research Center for Mathematics and Interdisciplinary Sciences, Shandong University; Frontiers Science Center for Nonlinear Expectations, Ministry of Education, Qingdao, Shandong 266237, China.
- **Ayda Ataiy** — Department of Mathematical Sciences, Sharif University of Technology, Tehran, Iran.
- **Mohammad Reza Rahmani** — Department of Mathematical Sciences, Sharif University of Technology, Tehran, Iran.

## Subject classification and keywords

**2020 Mathematics Subject Classification:** Primary 05C15; Secondary 05C05, 05E05, 05A15.

**Keywords:** Chromatic symmetric function; principal specialization; unimodality; tree; color-sum moment.

## Building the PDF

The LaTeX source includes its bibliography and can be compiled with a standard LaTeX installation containing the required packages. Run pdflatex twice to resolve references:

~~~sh
pdflatex UnimodalityAndTreeConjectures.tex
pdflatex UnimodalityAndTreeConjectures.tex
~~~
