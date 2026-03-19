# Scope

This vignette provides a step-by-step guide to initialize and manage a Pixi environment (initialization, adding dependencies, and activation / running processes through the environment.) Before starting this vignette, make sure you have completed the [Quick Start](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/Quick-Start) guide for installation and setup. 

## Initializing the Pixi Environment

To initialize a pixi environment you can run 1 of the following commands:

1. `pixi init`: Creates a `pixi.toml` file *directly* in your project root. 

2. `pixi init env_name`: Creates a folder in your project root named as env_name where all pixi information (i.e., toml, lock, and other information) will live. (*recommended*)

*note:* if option 2 is used, be sure to `cd` into the folder created by pixi to modify toml or add packages.

Following our example:

```
cd 260101_Smith_RNASeq
pixi init alignment
cd alignment
```

## Adding Software to the Pixi Environment 

Tools and software can be added to the Pixi environment:

**A.** directly from the command line with `pixi add` (which will automatically update the `toml` and `lock`)

**B.** Directly modifying the `toml` and running `pixi install`

In general, Pixi will try and first resolve packages through conda-based libraries (conda-forge, bioconda, etc.) before turning to PyPI, falling back on `UV`, a Rust-based package solver. 

Example of Option A:

```
pixi add samtools
```

Example of Option B (from a text editor such as nano or bbedit).
The fields you will mostly edit are:

- **channels**:  Controls the channels packages are pulled from. Currently, pixi supports: conda-forge, bioconda, robostack, nvidia, pytorch. 

- **dependencies**: Add software dependencies here, OR have them automatically updated if you install interactively. 

- **tasks:** define reproducible tasks (more on this below.)

> [!IMPORTANT]
> **Pixi has a dedicated `pypi-dependencies table to manage packages from PyPI**

```
**This is how the toml file will look:**

authors = ["mikemartinez99 <mike.j.martinez99@gmail.com>"]
channels = ["conda-forge"]          #! Add channels here
name = "alignment"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]

[dependencies]
samtools="*"    #! Add your tool and a version. "*" means find any!

```

Now install the packages

```
pixi install
```

If you want to add a package only available through pip (PyPI) you can use this command:

```
pixi add --pypi <somePackage>
```

You can also install python packages directly from github using this command:

```
pixi add --pypi "pixi add --pypi "mypkg @ git+https://github.com/myuser/myrepo.git@dev""
```

> [!IMPORTANT]
> **Installing R packages it a little more involved if the package is not hosted on CRAN. For more information on this, see the [R installation instructions](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/RStudio-Through-Pixi)**

## Activating the Environments 

There are different ways to interact with the environment (also see [HPC Through Pixi Vignette](https://github.com/Dartmouth-Data-Analytics-Core/GDSC-Pixi-SOP/wiki/HPC-Through-Pixi)

#### Project Local Shell

To activate a project-local shell (similar to `conda activate`), run the following command from within the pixi folder:

```
# From within the alignment folder in our project directory...
pixi shell
```

#### Execute Commands Locally

Commands and scripts can be ran directly in the environment (similar to `singularity exec`).

```
# From any folder, as long as pixi shell has been activated
pixi run ../code/alignReads.sh
```
