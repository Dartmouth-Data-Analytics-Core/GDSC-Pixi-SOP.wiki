# Scope

This vignette covers how to install and configure Pixi both on an HPC and locally **(both are required for usage for GDSC Projects)**.


## Installations and prerequisites

> [!IMPORTANT]
> **Pixi is already installed on Discovery in GMBSR's `shared-software` folder, but needs to be added to `$PATH`.**
> **Pixi also needs to be installed *locally* for RStudio projects**


### Remote configuration

```
echo 'export PATH="/dartfs-hpc/rc/lab/G/GMBSR_bioinfo/misc/shared-
software:$PATH"' >> ~/.bashrc

source ~/.bashrc
```

### Local Installation

**(Linux/macOS):**

```
curl -fsSL https://pixi.sh/install.sh | sh
```

If your system does not use curl, you can use `wget` or `brew`

```
wget -qO- https://pixi.sh/install.sh | sh
```

```
brew install pixi
```

**Windows**

```
winget install prefix-dev.pixi
```

## Cross-Language Projects

Projects that span both Python and R often have different execution requirements. In particular, it is common for R workflows to be run locally via RStudio for interactivity, while Python workflows are often executed on a high performance cluster (HPC) for scalability and performance. In this cases, a single Pixi environment is not sufficient, since running RStudio locally while accessing data on a remote cluster via mounted network paths, the Pixi environment **must exist on the local machine** (see [RStudio Through Pixi](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/RStudio-Through-Pixi) for additional details. 

**Recommended Practice**

- Maintain separate Pixi environments for Python (HPC) and R (local), where each environment should have its own `pixi.lock` and `pixi.toml`.

- Upon project completion, be sure to move the local Pixi files for RStudio to the remote directory / associated GitHub repository to an `envs/` folder within your working directory.

