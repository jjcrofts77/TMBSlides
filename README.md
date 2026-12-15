# Topics in Mathematical Biology (MATH34041): lecture slides

Lecture slides for Part II of the NTU module **Topics in Mathematical Biology**: *Networks in Biology*. Part II covers network science and how it is used to model biological systems, from protein interactions and metabolism to the brain. You learn the mathematics of networks and use Python to analyse them.

- **Start here:** [all lectures](https://jjcrofts77.github.io/TMBSlides/index.html)
- **Seminar notebooks and problem sheets:** [TMB Jupyter book](https://jjcrofts77.github.io/TMB-MATH34041/intro.html)
- **Timetable and assessment details:** [NOW](https://now.ntu.ac.uk/)

## What Part II covers

- **Basic graph theory:** adjacency relations, walks, paths and connectivity
- **Network measures:** degree, distance, clustering and summary statistics
- **Network models:** Erdős–Rényi random graphs and small-world networks
- **Spectral methods:** Perron–Frobenius, the graph Laplacian and spectral partitioning
- **Structure and importance:** modularity, centrality measures and PageRank

## Lectures

| | Lecture | Jupyter book | Practise |
|---|---|---|---|
| 1 | [Introduction: networks in biology](https://jjcrofts77.github.io/TMBSlides/TMBL1.html) | Chapter 0 (Python basics) | PS1 Q3–Q4 |
| 2 | [Network basics](https://jjcrofts77.github.io/TMBSlides/TMBL2.html) | Chapter 1 | PS1 |
| 3 | [Paths, distance and clustering](https://jjcrofts77.github.io/TMBSlides/TMBL3.html) | Chapter 1 | PS3 Q2, Q4–Q7 |
| 4 | [Network models: Erdős–Rényi random graphs](https://jjcrofts77.github.io/TMBSlides/TMBL4.html) | Chapter 2 | PS4 Q1–Q3 |
| 5 | [Small worlds and Perron–Frobenius](https://jjcrofts77.github.io/TMBSlides/TMBL5.html) | Chapters 1–2 | PS2; PS3 Q3 |
| 6 | [The graph Laplacian](https://jjcrofts77.github.io/TMBSlides/TMBL6.html) | – | PS6 Q1–Q2 |
| 7 | [Network modularity](https://jjcrofts77.github.io/TMBSlides/TMBL7.html) | Chapter 3 | PS5 Q4–Q5 |
| 8 | [Centrality measures](https://jjcrofts77.github.io/TMBSlides/TMBL8.html) | Chapter 3 | PS5 Q1–Q3, Q7 |
| 9 | [PageRank](https://jjcrofts77.github.io/TMBSlides/TMBL9.html) | Chapter 3 | PS6 Q3 |

PS = problem sheet. Lectures 6 and 9 also end with a quick check.

## Problem sheets

The problem sheets are in the [Jupyter book](https://jjcrofts77.github.io/TMB-MATH34041/content/ProblemSheets/ProblemSheets.html). Each one opens in Google Colab (use the **Open in Colab** button) and mixes pen-and-paper questions with Python questions.

| Sheet | Topic |
|---|---|
| [1](https://jjcrofts77.github.io/TMB-MATH34041/content/ProblemSheets/ProblemSheet1.html) | Introduction to networks |
| [2](https://jjcrofts77.github.io/TMB-MATH34041/content/ProblemSheets/ProblemSheet2.html) | The mathematics of networks |
| [3](https://jjcrofts77.github.io/TMB-MATH34041/content/ProblemSheets/ProblemSheet3.html) | Basic network measures |
| [4](https://jjcrofts77.github.io/TMB-MATH34041/content/ProblemSheets/ProblemSheet4.html) | Network models |
| [5](https://jjcrofts77.github.io/TMB-MATH34041/content/ProblemSheets/ProblemSheet5.html) | Revealing network structure: centrality and modularity |
| [6](https://jjcrofts77.github.io/TMB-MATH34041/content/ProblemSheets/ProblemSheet6.html) | The graph Laplacian and PageRank |

- **Run the first code cell first.** It loads the three libraries every sheet uses.
- **Some Python questions have a worked solution** you can reveal on the page. Try the question before you look.
- **Some questions use real data,** such as a human brain network, which the code downloads for you.

## Python

No Python experience is assumed. If you have used MATLAB, you will find it familiar.

- **In seminars** you work through the Jupyter book in Google Colab, so there is nothing to install. Start with Chapter 0.
- **In lectures** you only need to *read* short pieces of code. A **"Check it in Python"** box repeats a calculation that has just been done by hand. The hand calculation is the part that matters. The code shows how to check it.
- **Every notebook and code box starts with the same three lines:**

  ```python
  import numpy as np                # numbers, arrays and linear algebra
  import networkx as nx             # building and analysing networks
  import matplotlib.pyplot as plt   # plotting
  ```

## Accessibility

- **The Jupyter book works with screen readers.** Every figure has alt text. Figures you need to analyse, such as a network in a question, also have a full text description that a screen reader reads after the figure (it is not shown on screen). The animation in Chapter 0 has a description too.
- **Light and dark mode:** use the ◐ button at the top of any book page.
- **Colours:** the book's text meets the WCAG AA contrast standard in both modes, and the Chapter 0 animation tells its two oscillators apart by shape as well as colour.

## Using the slides

The slides run in any web browser and work offline: everything they need, including the maths renderer, is in this folder.

| Key | What it does |
|---|---|
| → / ← | next / previous topic |
| ↓ / ↑ | next / previous slide within a topic (when the ↓ arrow is lit) |
| Space | every slide in order |
| Esc or O | overview of every slide in the lecture |
| F | full screen |

- **"Notes §…" badges** in the top-right corner of a slide show where the material is in the Jupyter book.
- **Some slides are optional extras:** history, Python boxes, quick checks and common mistakes. They may be skipped in class. They are worth reading, but the core material does not depend on them.
- **Each lecture ends with a review slide** and a "Practise" line naming the problem-sheet questions and seminar notebook to try.
- **To print or save as PDF:** add `?print-pdf` to the address (e.g. `TMBL1.html?print-pdf`), then use your browser's Print → Save as PDF.

## Assessment

| Element | When | Weight | Covers |
|---|---|---|---|
| E1: exam | January | 50% | Part I: Differential Equations in Biology |
| E2: coursework | – | 50% | Part II: Networks in Biology (these slides) |

See NOW for the full details. Seminars are absolutely vital for high attainment in this course, because that is where you learn Python.
