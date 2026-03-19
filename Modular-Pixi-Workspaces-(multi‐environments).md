## Feature Blocks

Feature blocks are a way to organize dependencies into **logical groups (modules)**. This allows you to build modular, reusable sub-environments in a pixi workspace tailored to different stages of a workflow. Instead of installing dependencies into one large environment, feature blocks let you separate tools by purpose (e.g., QC, alignment, visualization), improving clarity, reproducibility, and maintainability. Pixi uses a three-level structure. 

**environment --> feature(s) --> dependencies**

- Dependencies: individual packages
- Features: grouped dependencies
- Environments: combinations of features

#### Defining a Feature Block

Feature blocks are defined in the `pixi.toml` as follows:

```
[feature.qc.dependencies]
fastqc = "*"
multiqc = "*"

[feature.analysis.dependencies]
r-base = ">=4.3"
r-seurat = "*"
```

#### Adding Dependencies to a feature

To add a dependency to a specific feature, use the `--feature` flag in conjunction with `pixi add`

```
pixi add --feature qc fastqc
```

#### Creating environments from features

Environments are defined by combining one or more features in the `pixi.toml` file:
Here, we have separate environments for QC and analysis, and a full environment with **all** dependencies.

```
[environments]
qc = ["qc"]
analysis = ["analysis"]
full = ["qc", "analysis"]
```

#### Using environments

To activate or run commands within a specific feature environment, use the `-e` flag in conjunction with `pixi shell` or `pixi run`

```
pixi shell -e qc
pixi run -e analysis Rscript script.R
pixi shell -e full
```
> [!IMPORTANT]
> Each environment only includes the dependencies from its assigned features.