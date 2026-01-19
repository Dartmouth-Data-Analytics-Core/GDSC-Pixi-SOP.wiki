# Scope

This vignette demonstrates how to use Pixi environments to facilitate running code interactively or via an HPC scheduler like SLURM. Pixi provides a lightweight, declarative system to ensure that all commands, scripts, and analyses are run in a consistent and reproducible environment. 

## Project Local Shell

To activate a project-local shell (similar to `conda activate`), run the following command from within the pixi folder:

```
# From within the alignment folder in our project directory...
pixi shell
```

## Execute Commands Locally

Commands and scripts can be ran directly in the environment (similar to `singularity exec`).

```
# From any folder, as long as pixi shell has been activated
pixi run ../code/alignReads.sh
```

## Using Pixi Environments with SLURM

sbatch scripts can be used in the same way, however rather than sourcing and activating the environment how you would with conda, you replace your script call with the `pixi run` command. Below is an example SBATCH script.

```
#!/bin/bash
#SBATCH --job-name=aln
#SBATCH --output=aln.out
#SBATCH --error=aln.err
#SBATCH --cpus-per-task=4
#SBATCH --mem=100G
#SBATCH --time=24:00:00
#SBATCH --partition=preempt1
#SBATCH --account=dac
#SBATCH --mail-user=f007qps@dartmouth.edu
#SBATCH --mail-type=FAIL

#-------------------------
# Run Alignment
#-------------------------
set -euo pipefail

cd /dartfs-hpc/rc/lab/G/GMBSR_bioinfo/Labs/smith/260101_RNASeq/alignment/

pixi run ../code/alignReads.sh

```

## Defining Reproducible Tasks

Reproducible tasks can be defined in the `toml` under the `tasks` section. These can be script calls, installations (*Note*, this will come in handy for R package installation), and more.

```
**TOML File**

authors = ["mikemartinez99 <mike.j.martinez99@gmail.com>"]
channels = ["conda-forge", "bioconda"]
name = "alignment"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]
qc = "python ../code/qc.py"

[dependencies]
samtools="*"
fastqc="*"
multiqc="*"    
```

Then we can run the task:

```
pixi run qc
```
