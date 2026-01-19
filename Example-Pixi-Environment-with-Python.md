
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
