# Faithful Generators Must Reveal Their Training Records

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/faithful-generators-must-reveal-their-training-records.html) | [DOI](https://doi.org/10.5281/zenodo.25755420)

How much must a synthetic data generator reveal about its training records if its output is as good as fresh data?

A generator trained on n records releases m synthetic records whose joint law is within a small total variation error of m fresh draws. For β-Hölder densities in dimension D with β ≤ 1, the smallest average membership inference advantage is min{m, m^(1/2+D/(4β))}/n, up to a factor log m. So for D ≥ 2β, faithful synthetic records protect the average person hardly better than releasing real ones. Without assumptions on the distribution, an exactly faithful generator can only copy training records. For Gaussian means in dimension d the best advantage is min{m, √(md)}/n up to √(log n), and the smallest mutual information is known exactly.

Keywords: synthetic data privacy, membership inference, memorization, generative models, data copying, minimax lower bounds

The [first release](main_old_2026-12-27.pdf) of December 27, 2026 remains available ([DOI](https://doi.org/10.5281/zenodo.25680217)).
