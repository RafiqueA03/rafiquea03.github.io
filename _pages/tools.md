---
layout: page
permalink: /tools/
title: tools
description: Interactive tools, demos and code released with my papers.
nav: true
nav_order: 4
---

<style>
  .tool-card h3 { font-size: 1.25rem; font-weight: 600; margin-bottom: 0.25rem; }
  .tool-meta { color: var(--global-text-color-light); font-size: 0.9rem; margin-bottom: 0.6rem; }
  .tool-links { margin: 0.6rem 0 0; }
  .tool-btn {
    display: inline-block; margin: 0 0.4rem 0.4rem 0; padding: 0.3rem 0.85rem;
    border: 1px solid var(--global-theme-color); border-radius: 4px;
    color: var(--global-theme-color) !important; font-size: 0.85rem; text-decoration: none !important;
  }
  .tool-btn:hover { background: var(--global-theme-color); color: var(--global-bg-color) !important; }
</style>

## Interactive tools

<div class="card tool-card mt-3 p-3">
  <h3>Colour Spinner</h3>
  <div class="tool-meta">Web app · CHI 2026 · ICVS 2026</div>
  <p class="mb-0">Explore how six languages name the same colours, powered by the Spin Colour Forest model.</p>
  <p class="tool-links">
    <a class="tool-btn" href="https://colornaming.net/spinner/">Launch tool</a>
    <a class="tool-btn" href="https://doi.org/10.1145/3772318.3791626">Paper</a>
    <a class="tool-btn" href="https://github.com/RafiqueA03/SCF">Code</a>
    <a class="tool-btn" href="{{ '/projects/2_colour_spinner/' | relative_url }}">Project</a>
  </p>
</div>

<div class="card tool-card mt-3 p-3">
  <h3>Cross-Camera Colour Constancy Demo</h3>
  <div class="tool-meta">Interactive visualisation · ICIP 2025</div>
  <p class="mb-0">Explore the results of sensor distance learning for colour constancy that transfers across cameras.</p>
  <p class="tool-links">
    <a class="tool-btn" href="https://icip25crosscameracolorconstancy.netlify.app/">Launch demo</a>
    <a class="tool-btn" href="https://ieeexplore.ieee.org/document/11084287">Paper</a>
    <a class="tool-btn" href="https://github.com/RafiqueA03/SENSOR-DISTANCE-LEARNING-FOR-CROSS-CAMERA-COLOR-CONSTANCY">Repository</a>
    <a class="tool-btn" href="{{ '/projects/3_colour_constancy/' | relative_url }}">Project</a>
  </p>
</div>

<br>

## Code & data

<div class="card tool-card mt-3 p-3">
  <h3>words-to-hues</h3>
  <div class="tool-meta">Python · LLM interpretability · EACL 2027</div>
  <p class="mb-0">Hidden-state extraction (NDIF / nnsight), RSA and hue-circle reconstruction for Llama-3.1 and Qwen-2.5, with human reference data for British English, Spanish and French.</p>
  <p class="tool-links">
    <a class="tool-btn" href="https://github.com/RafiqueA03/words-to-hues">Code</a>
    <a class="tool-btn" href="{{ '/words-to-hues/' | relative_url }}">Project</a>
  </p>
</div>

<div class="card tool-card mt-3 p-3">
  <h3>SCF: Spin Colour Forest</h3>
  <div class="tool-meta">Python · colour-naming models · CHI 2026</div>
  <p class="mb-0">The model behind Colour Spinner. It runs the full pipeline: multilingual model evaluation, baselines, Munsell analyses, cross-language translation metrics and focal colours.</p>
  <p class="tool-links">
    <a class="tool-btn" href="https://github.com/RafiqueA03/SCF">Code</a>
    <a class="tool-btn" href="https://doi.org/10.1145/3772318.3791626">Paper</a>
  </p>
</div>

<br>

## Contributions

<div class="card tool-card mt-3 p-3">
  <h3>Colour Naming Experiment: Sindhi translation</h3>
  <div class="tool-meta">Online experiment · multilingual data collection</div>
  <p class="mb-0">I translated the lab's online colour-naming experiment into Sindhi, my native language, and helped recruit native speakers.</p>
  <p class="tool-links">
    <a class="tool-btn" href="https://colornaming.net/">Take part</a>
  </p>
</div>
