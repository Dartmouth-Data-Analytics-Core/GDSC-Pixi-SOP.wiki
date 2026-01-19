> [!IMPORTANT]
> **Running RStudio through pixi is a bit more complicated. For starters, if you are running RStudio locally while referencing project paths from GMBSR as it is mounted (eg., from `/Volumes/`) your pixi environment *needs to be made locally, not on a Dartmouth HPC*. For this, I recommend having a folder somewhere on your mac called where project environments will be stored. This allows you to run RStudio locally and still document your project. Thank's to Pixi's multi-platform support, the environment can be replicated across machines and you can still use the networked folders on Discovery localled by mounting.**


#### Adding RStudio Task

To run RStudio through a pixi environment, add the following task to your `toml`

```
authors = ["mikemartinez99 <mike.j.martinez99@gmail.com>"]
channels = ["conda-forge", "bioconda"]
name = "alignment"
platforms = ["osx-arm64", "linux-64"]
version = "0.1.0"

[tasks]
qc = "python ../code/qc.py"

kernel = "python -m ipykernel install --user --name=alignment --display-name 'Pixi: aligment'"

rstudio = "open -n -a RStudio"

[dependencies]
samtools="*"
fastqc="*"
multiqc="*"    
r-Seurat="4.4.0"
r-ggplot2="*"
```

Then you can run the task to open a new RStudio window:

```
pixi run rstudio
```

Any packages installed within your session will be added to your pixi folder's R library and will be accessible in future sessions, but **will not** be explicitly added to the `toml` or lock-file. To reflect R packages in these files, you need to install directly through pixi or through the `toml`. However, installing R packages on pixi is simple *if* the package is hosted on CRAN (i.e. Seurat.) To install a cran package, one can simply do:

```
pixi add r-Seurat
```

R packages hosted on Github or Bioconductor can also be installed (with some caveats)

#### Bioconda Recipies

Bioconductor packages can be installed directly through the `toml` like a normal python package or CRAN package as long as they have a bioconda recipie. Bioconda needs to be specified as a channel. Bioconda recipies for R-bioconductor packages use the prefic `bioconductor-packagename> all lowercase. An example is below:

In this example, we install an R package from github, R packages from CRAN, and R packages from bioconductor (through bioconda)

```
[dependencies]
r-base = "4.4.1"
r-sessioninfo = "*"
r-remotes = "*"
r-devtools = "*"
r-tidyverse = "*"
r-dplyr = "*"
r-tidyr = "*"
"r-data.table" = "*"
r-pheatmap = "*"
r-ggplot2 = "*"
r-ggpubr = "*"
r-ggrepel = "*"
r-RColorBrewer = "*"
r-ggh4x = "*"
r-MatchIt = "*"
bioconductor-deseq2="*"
bioconductor-apeglm="*"
bioconductor-clusterprofiler="*"    # Bioconda packages
bioconductor-annotationdbi="*"
"bioconductor-org.hs.eg.db"="*"

```

 #### Task Installation

Task installation is helpful for packages that are only available on github repositories. 

You can add a task like this to your `toml` and execute it using `pixi run taskname`:

```
[tasks]

# Run RStudio project
rstudio = "open -n -a Rstudio /Volumes/GMBSR_bioinfo/Labs/malaney/251201-Malaney-Lymphoma-Signature/251201-Malaney-Lymphoma-Signature.Rproj"

# Install github packages
install-git = """
Rscript -e '
devtools::install_github("mikemartinez99/RGenEDA")
'
"""

```

Then run with `pixi run install-git`

> [!IMPORTANT]
> **If you set an installation task for bioconductor packages, it is imperative that you set `ask=FALSE` as bioconductor installations often prompt users for input regarding package version updates. If you do not do this, your script will time-out waiting for user input. The same is true for `repos = ...`**

> [!WARNING]
> **Pixi currently does not support bioconductor natively. Some bioconductor packages will work by either installing interactively, or through a task, but not all are guarenteed to work. The best work around to have these packages installed and documented in the toml and lock is to find a bioconda recipie and install through the toml (see real world example below**


## Real Project Example in R

Below is an example for a basic differential expression project. After cloning the repo to our lab folder, I created a .Rproj file in the root. This was the process:

1. Environment initialization from a **local** folder on your machine. Here, my folder lives in `/Users/mike/Desktop/GDSC/`

```
cd /Users/mike/Desktop/GDSC/malaney/251201-Malaney-Lymphoma-Signature/
mkdir envs && cd envs
pixi init envs
```

2. Modification of `pixi.toml`

Key additions include the following:

- Under `workspace` in the `channels` field, I added `bioconda` to facilitate installation of bioconductor packages (R)

- Under `tasks` I added `rstudio` which calls and activates my Rproj in a local RStudio window (for when I mount the cluster)

- Under `tasks` I added `install-git` which calls for the installation of packages only available through github

- Under `dependencies` I added all CRAN, bioconda, and other packages needed for this project.

```
[workspace]
authors = ["Mike Martinez <mike.j.martinez99@gmail.com>"]
channels = ["conda-forge", "bioconda"]
name = "envs"
platforms = ["osx-arm64","linux-64"]
version = "0.1.0"

[tasks]

# Run RStudio project
rstudio = "open -n -a Rstudio /Volumes/GMBSR_bioinfo/Labs/malaney/251201-Malaney-Lymphoma-Signature/251201-Malaney-Lymphoma-Signature.Rproj"

# Install github packages
install-git = """
Rscript -e '
devtools::install_github("mikemartinez99/RGenEDA")
'
"""

[dependencies]
r-base = "4.4.1"
r-sessioninfo = "*"
r-remotes = "*"
r-devtools = "*"
r-tidyverse = "*"
r-dplyr = "*"
r-tidyr = "*"
"r-data.table" = "*"
r-pheatmap = "*"
r-ggplot2 = "*"
r-ggpubr = "*"
r-ggrepel = "*"
r-RColorBrewer = "*"
r-ggh4x = "*"
r-MatchIt = "*"
bioconductor-deseq2="*"
bioconductor-apeglm="*"
bioconductor-clusterprofiler="*"
bioconductor-annotationdbi="*"
"bioconductor-org.hs.eg.db"="*"

```

3. Install the environment

```
cd envs
pixi install
```

4. Run the `install-git` task

```
pixi run install-git
```

5. Call the Rproj task to open the project in RStudio, with paths mounted to the cluster

```
pixi run rstudio
```
> [!IMPORTANT]
> **Once a project is complete, ensure you transfer the `pixi.lock` and `pixi.toml` to the remote repository and push to Github project**
