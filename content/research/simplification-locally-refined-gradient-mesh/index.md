---
title: "Simplification of locally refined gradient meshes"
group: "publication"
date: 2026-02-06
cover: "thumbail.png"
authors: ["Eva Kato", "Tim Ophelders", "Alex Telea", "Jiří Kosinka"]
venue: "Graphical Models, 2026"
note:
links:
  - name: "Paper (PDF)"
    url: "https://evakato.com/simplification_of_locally_refined_gradient_meshes.pdf"
  - name: "ScienceDirect"
    url: "https://doi.org/10.1016/j.gmod.2026.101322"
  - name: "Code"
    url: "https://github.com/evakato/gradmesh-simplification"
---

Gradient meshes are powerful vector graphic primitives known for their complex color propagation, but their fixed rectangular topology poses limitations. They are modeled by bicubic surfaces and rely on _global refinement_, which can introduce unnecessary detail and complicate the artist’s workflow. We propose a method for simplifying traditional gradient meshes through _local coarsening_---iteratively merging adjacent faces and eliminating redundant data, all while preserving visual quality.

We offer artists control over the simplification process by introducing an error threshold, allowing them to balance the level of simplification with visual fidelity.
![epsilon comp](./epsiloncomp.png)

To evaluate visual quality, we use established image distance metrics in our error function: 1-SSIM and FLIP.
![ssim vs. flip](./results-apple.png)

We also propose several heuristics for simplification algorithms, each having some trade-off between simplification quality and speed.
![edge comp](./edgecompflipduck.png)
