# HiMaLAYAS Documentation

<div class="home-hero">
  <img src="images/banner.png" alt="HiMaLAYAS logo" />
  <p>
    <b>Hierarchical Matrix Layout and Annotation Software</b> (<b>HiMaLAYAS</b>) is a framework
    for post hoc enrichment-based annotation and visualization of hierarchically
    clustered matrices. It treats dendrogram-defined clusters as statistical units,
    tests categorical annotations for enrichment, controls multiple testing, and
    renders significant annotations alongside clusters. HiMaLAYAS
    supports biological and non-biological domains.
  </p>
</div>

This documentation walks through installation, workflows, and examples using HiMaLAYAS.

## Try the Web App

Explore your data without installing Python. Data are processed locally in your browser.

[Open the HiMaLAYAS web app](https://himalayas.funcscape.org){ .md-button .md-button--primary }

## Start Here

- [Introduction](0_introduction.md)
- [Installation](1_installation.md)

## Notebook Walkthrough

- Quickstart: [HTML](quickstart.html) | [Binder](https://mybinder.org/v2/gh/himalayas-base/himalayas-docs/v0.0.17?filepath=notebooks/quickstart.ipynb)
- Advanced Quickstart: [HTML](quickstart_advanced.html) | [Binder](https://mybinder.org/v2/gh/himalayas-base/himalayas-docs/v0.0.17?filepath=notebooks/quickstart_advanced.ipynb)

## Core Workflow

1. Load a real-valued matrix into `Matrix`.
2. Load term-to-label annotations into `Annotations`.
3. Run `Analysis.cluster()` and `Analysis.enrich()`.
4. Call `Analysis.finalize(...)` to attach layout, fold enrichment (`fe`), and BH-FDR q-values (`fdr_scope="global"` or `"per_cluster"`).
5. Plot with `Plotter` and summarize clusters.

## Use Cases

- Annotate clustered matrices for biological or non-biological data.
- Zoom into a cluster and rerun enrichment on the subset.

## Citation

For a full description of HiMaLAYAS and its applications, see:

Horecka, I., and Röst, H. (2026)
<br>
_HiMaLAYAS: enrichment-based annotation and visualization of hierarchically clustered matrices_
<br>
_bioRxiv_. [https://www.biorxiv.org/content/10.64898/2026.02.11.705303v3](https://www.biorxiv.org/content/10.64898/2026.02.11.705303v3)
<br>
Submitted to _Bioinformatics Advances_.
