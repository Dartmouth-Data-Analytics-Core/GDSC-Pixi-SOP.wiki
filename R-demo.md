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