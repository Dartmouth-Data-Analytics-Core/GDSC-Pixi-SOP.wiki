# Scope

This vignette explains how to install R packages (particularly those hosted through Bioconductor) and run RStudio through a Pixi environment. This is a slightly more involved process, but ensures reproducibility. 

> [!IMPORTANT]
> This vignette assumes you are running RStudio *locally* while referencing project paths from a mounted GMBSR folder (eg., from `/Volumes/`).
> **Your pixi environment *needs to be made locally, not on a Dartmouth HPC***. For this, I recommend having a folder somewhere on your mac where R project environments will be stored. This allows you to run RStudio locally and still document your project.**


## Adding RStudio Task

To run RStudio through a pixi workspace, add the following task to your `toml`. This command will open your local RStudio window. This `pixi.toml` file **needs to be on your local machine**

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

### Adding R Packages

Any packages installed within your session will be added to your pixi folder's R library and will be accessible in future sessions, but **will not** be explicitly added to the `toml` or lock-file. To reflect R packages in these files, you need to install directly through pixi or through the `toml`. However, installing R packages on pixi is simple *if* the package is hosted on CRAN (i.e. Seurat.) To install a cran package, one can simply do:

```
pixi add r-Seurat
```

R packages hosted on Github or Bioconductor can also be installed (with some caveats). 

### Bioconda Recipies

> [!IMPORTANT] 
> Bioconductor is not natively supported through Pixi, but bioconductor packages can be installed *if* there is an associated **bioconda recipie**. For this, ensure you have `bioconda` specified in your channels, and use the `bioconductor-packagename` nomenclature in the dependencies section (all lowercase).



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

> [!IMPORTANT]
> Many bioconductor packages are installed as package shells with post-scripts that control the payload. Pixi does not automatically run post-scripts, but this setting can be changed locally (project-specific) or globally, for all Pixi environments. 

```shell
pixi config set --global run-post-link-scripts insecure
```

This helps to ensure seamless installation of all your packages.

 ### Task Installation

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
> If you set an installation task for bioconductor packages, it is imperative that you set `ask=FALSE` as bioconductor installations often prompt users for input regarding package version updates. If you do not do this, your script will time-out waiting for user input. The same is true for `repos = ...`

## Connecting to an R-Project on Discovery

1. Initialize a Pixi workspace **locally** in a reliable folder where other environments live (best to separate by client and project.) `cd` into the newly created pixi workspace, modify the `pixi.toml` by adding dependencies and install using `pixi install`.

2. Mount Discovery (GMBSR_bioinfo) to your local machine using `smb://dartfs-hpc.dartmouth.edu/rc/lab/G/GMBSR_bioinfo/`

3. Open RStudio locally and initialize a new Rproject (`.Rproj). Assuming a project folder exists on Discovery, point the location of the new `.Rproj` to the necessary mounted folder (e.g., `/Volumes/GMBSR_bioinfo/Labs/malaney/251201-Malaney-Lymphoma-Signature/251201-Malaney-Lymphoma-Signature.Rproj`)

4. In your `pixi.toml` (which is *local*), add an RStudio task to open the `.Rproj` you just created using `rstudio = "open -n -a Rstudio /Volumes/GMBSR_bioinfo/Labs/malaney/251201-Malaney-Lymphoma-Signature/251201-Malaney-Lymphoma-Signature.Rproj"`

5. When the project is completed, be sure to add your local `pixi.toml` and `pixi.lock` to the associated remote folder **and** push to the associated GitHub repository.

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
