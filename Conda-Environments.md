# What is conda?

**Conda is a package manager**. That means it is used to **install, update, uninstall, and otherwise manage** software on your machine.

**What is the advantage of using conda?** Answer: it **handles dependencies for you**, and installation of software is often as simple as a sing]le command.

If a program relies on 10 others to run, you only need to ask conda to install the main program; it will automatically find and install the remaining 10 for you.

Conda operates on **environments**, or discrete digital spaces as I think of them. Another analogy is to think of environments as discrete "rooms". Conda can **create, modify, and remove** these environments, and can **install software into specific environments**.

**Environments allow for the compartmentalisation of software** so that different pieces/versions do not interfere with one another.

# Installing conda

Conda comes in two flavors: **Anaconda**, which is the main version that comes with many commonly used programs pre-installed, and **Miniconda**, a bare-bones, lightweight version. The choice of which you use is up to you.

To install conda, use one of the following. **Please note** that the download links may change for Anaconda: see [the Anaconda Downloads page](https://www.anaconda.com/products/distribution) or [the Anaconda repo/archive](https://repo.anaconda.com/archive/) for the latest links.

**On Linux (Ubuntu)**
```
## Download Miniconda:
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

## Install Miniconda:
bash Miniconda3-latest-Linux-x86_64.sh

### OR ###

## Download Anaconda:
wget https://repo.anaconda.com/archive/Anaconda3-2022.05-Linux-x86_64.sh

## Install Anaconda:
bash Anaconda3-2022.05-Linux-x86_64.sh
```

**On Mac**
```
## Download Miniconda:
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh

## Install Miniconda:
bash Miniconda3-latest-MacOSX-arm64.sh

### OR ###

## Download Anaconda:
wget https://repo.anaconda.com/archive/Anaconda3-2022.05-MacOSX-arm64.sh

## Install Anaconda:
bash Anaconda3-2022.05-MacOSX-arm64.sh
```

# Creating, activating, and deactivating environments

To create a conda environment, we use the following command:

```
conda create -n <name of environment>
```

Once an environment is created, we can **activate** it by typing:

```
conda activate <name of environment>
```

*Note: Only by activating an environment can we access the software installed within.*


Once we are finished running whatever software is in our environment (see below), we **deactivate** the environment to return to the base environment like so:

```
conda deactivate
```

*Note we do not need to specify the name of the environment when deactivating.*

## Check Installed Environments

To see what environments have already been created, you can use the following command:

```
conda-env list
```

This will print all installed environments to your terminal.


# Creating Required Environments

This script requires **three environments on ARC**:

1. **fastqc-env** containing FastQC installed
2. **trimmomatic-env** containing Trimmomatic installed
3. **unicycler-env** containing Unicycler installed

These environments *must* be named as indicated above so that the script can find them. In later versions of the script, this behavior will be updated so that you can tell the script the name of your environment, but this is not the case yet.

These environments **must be created on ARC**.


## Create FastQC Environment

To run FastQC on ARC, we need it installed in its own environment. This can be done like so **on ARC**:

```
# Create fastqc-env:
conda create -n fastqc-env

# Activate fastqc-env:
conda activate fastqc-env

# Install FastQC:
conda install -c bioconda fastqc

# Deactivate fastqc-env after installation:
conda deactivate
```

## Create Trimmomatic Environment

To run Trimmomatic on ARC, we need it installed in its own environment. This can be done like so **on ARC**:

```
# Create trimmomatic-env:
conda create -n trimmomatic-env

# Activate trimmomatic-env:
conda activate trimmomatic-env

# Install Trimmomatic:
conda install -c bioconda trimmomatic

# Deactivate Trimmomatic-env after installation:
conda deactivate
```

## Create Unicycler Environment

To run Unicycler on ARC, we need it installed in its own environment. This can be done like so **on ARC**:

```
# Create unicycler-env:
conda create -n unicycler-env

# Activate unicycler-env:
conda activate unicycler-env

# Install Unicycler:
conda install -c bioconda unicycler

# Deactivate unicycler-env after installation:
conda deactivate
```





FastQC to be installed in a conda environment on ARC. The conda environment must be named **fastqc-env** (this will be changeable in a future update of the script).

This environment can be created using conda like so:

```
# Create conda environment:
conda create -n fastqc-env

# Activate conda environment:
source activate fastqc-env

# Install FastQC:
conda install -c bioconda fastqc
```

This should work with any (relatively new) version of FastQC. Make sure the conda environment can be activated using `source activate fastqc-env`, as this is the command the script uses to activate the environment.

If the environment is not able to be activated using the above command, try running `conda activate base` first, and then `source activate fastqc-env`. If this fixes the issue, **make sure you activate the base conda environment *prior* to submitting job files created with this script!!!**