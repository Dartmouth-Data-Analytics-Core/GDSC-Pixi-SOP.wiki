
<div align="center">

# GDSC Pixi SOP Docs

<img src="https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/blob/main/img/cqb_logo.jpg" width="160" height="90" alt="CQB Logo">

</div>

## What is Pixi?

Pixi is a core-platform package and environment manager designed to create fully reproducible software environments and workspaces for scientific and data-driven projects. Pixi uses Conda-style packages (e.g. from conda-forge, bioconda, and PyPI) but defines "workspaces" (environments), dependencies, and tasks declaratively in a single project file (`pixi.toml`). This allows projects/dependencies to be installed and executed consistently across users, machines, and computing environments (local systems, HPC clusters.) Additionally, Pixi is built utilizing the `UV` solver (built in Rust) to increase environment solve times by an order of magnitude compared to Conda or Mamba. 


## Key Characteristics

- **Reproducibility:** Workspaces are locked using a `pixi.lock` file, guaranteeing identical package versions across platforms.

- **Project-Scoped:** Each project defines its own workspace, avoiding conflicts, environment redundancy, or environment drift.

- **Software storage:** Each software is installed once and pulled from a local cache anytime it is installed in another pixi workspace. This reduces the massive storage burden imposed by conda installations.

- **Declarative Configurations:** Dependencies, platforms, and tasks are defined explicitly in `pixi.toml`, which serves as a single source of truth.

- **Cross-Platform:** Supports Linux, macOS, and Windows with consistent behavior, making collaboration simple.

- **Task Execution:** Pixi can define and run standardized project tasks without requiring manual activation steps.

- **Cross-Language and IDE Support:** Pixi supports Python, R, Rust, and other languages with simple implementations to facilitate usage with IDEs such as VSCode and RStudio

## Documentation

- [Quick Start and Installation](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/Quick-Start)

- [Pixi Basics](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/Pixi-Basics)

- [Creating Modular Pixi Workspaces (multi environments)](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/Modular-Pixi-Environments)

- [Using Pixi on an HPC](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/HPC-Through-Pixi)

- [Using Pixi with Python / VSCode](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/VSCode-Through-Pixi)

- [Using Pixi with R / RStudio](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/RStudio-Through-Pixi)




