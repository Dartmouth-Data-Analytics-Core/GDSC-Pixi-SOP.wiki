# Scope

This vignette covers how to run Python code in Pixi and how to use your Pixi environment interactively as a kernel on VSCode.

> [!IMPORTANT]
> To use VSCode through Pixi for **interactive Python coding**, you must have the [Remote Development Using SSH Extension](https://code.visualstudio.com/docs/remote/ssh) installed and activated. Additionally, you **must** specify `ipykernel` as a dependency. 

## Adding Environment as a Kernel

1. SSH into the HPC using the SSH plugin in VSCode

2. Install ipykernel and all other dependencies in your pixi environment (note, if a dependency is added afterwards, you will most likely need to restart your kernel for changes to take effect.)

```
pixi add ipykernel
```

or, if installing all dependencies at once:

```
pixi install
```

3. Activate the pixi environment and expose the kernel (change `name` to whatever you like)

```
pixi shell
python -m ipykernel install --user --name=alignment --display-name "Pixi:alignment --sys-prefix"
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

4a. Run your python code interactively by specifying run blocks in your `.py` file using `#%%`. Hit `run block`. This should open an interactive window. 

4b. In the top right hand corner, click "select kernel" --> Jupyter Kernels --> refresh (if needed) and select your kernel. 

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

3. Install and activate the pixi environment

```
pixi install
pixi shell
```

4. Run the `kernel` task to register the Jupyter kernel

```
pixi run kernel
```

5. In VS Code or Jupyter, select “Python (MultiVelo Pixi)” from the available kernel list.
