# Scope

This vignette covers how to install and configure Pixi both on an HPC and locally **(both are required for usage for GDSC Projects)**.

## explain when working in both python and R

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
