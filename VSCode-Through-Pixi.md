# Scope

This vignette covers how to run Python code in Pixi and how to use your Pixi environment interactively as a kernel on VSCode.

> [!IMPORTANT]
> To use VSCode through Pixi, you **must** specify `ipykernel` as a dependency.


## explain ssh connection to HPC !!!!
## Adding Environment as a Kernel

1. Install ipykernel in your pixi environment

```
pixi add ipykernel
```

2. Run this command after activating the shell (change `name` to whatever you like)

```
pixi shell
python -m ipykernel install --user --name=alignment --display-name "Pixi:
aligment"
```

(**Note**, this command can be put under tasks in the `toml` to act as an alias of sorts) (example below)

```
authors = ["mikemartinez99 <mike.j.martinez99@gmail.com>"]
channels = ["conda-forge", "bioconda"]
name = "alignment"
platforms = ["osx-arm64"]
version = "0.1.0"

[tasks]
qc = "python ../code/qc.py"
kernel = "python -m ipykernel install --user --name=alignment --display-name 'Pixi: aligment'"

[dependencies]
samtools="*"
fastqc="*"
multiqc="*"    
```

Then we can run the task:

```
pixi run kernel
```

3a. Run your python code interactively by specifying run blocks in your `.py` file using `#%%`. Hit `run block`. This should open an interactive window. 

3b. In the top right hand corner, click "select kernel" --> Jupyter Kernels --> refresh (if needed) and select your kernel. 

You can also install packages through notebook blocks using Jupyters "!" syntax:

```
!pixi add numpy pandas matplotlib
```

## Real Project Example in Python
1. Navigate to the project directory on Discovery/Andes/Polaris. Initialize a pixi directory and provide it a name.

```
pixi init multivelo
cd multivelo

```

2. Modify the `toml` by definig channels, tasks, and packages. 

> [!IMPORTANT]
> **If you want to run your python code interactively, you need to install `ipykernel` in the environment and include a task to activate the env as a kernel**

```
[workspace]
authors = ["Mike Martinez <f007qps@dartmouth.edu>"]
channels = ["conda-forge", "bioconda"]
name = "multivelo"
platforms = ["linux-64"]
version = "0.1.0"

[tasks]
kernel = "python -m ipykernel install --user --name multivelo-pixi --display-name 'Python (MultiVelo Pixi)'"

[dependencies]
python = "3.11.*"
pip = "*"
ipykernel = "*"
multivelo = "*"
loompy = ">=3.0.8,<4"
```

3. Activate the pixi environment

```
pixi shell
```

4. Run the `kernel` task to register the Jupyter kernel

```
pixi run kernel
```

5. In VS Code or Jupyter, select “Python (MultiVelo Pixi)” from the available kernel list.
