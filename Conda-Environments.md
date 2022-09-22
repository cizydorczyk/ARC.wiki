# What is conda?

**Conda is a package manager**. That means it is used to **install, update, uninstall, and otherwise manage** software on your machine.

**What is the advantage of using conda?** Answer: it **handles dependencies for you**, and installation of software is often as simple as a single command.

If a program relies on 10 others to run, you only need to ask conda to install the main program; it will automatically find and install the remaining 10 for you.

Conda operates on **environments**, or discrete digital spaces as I think of them. Another analogy is to think of environments as discrete "rooms". Conda can **create, modify, and remove** these environments, and can **install software into specific environments**. The **major advantage of environments** is that they allow for the simultaneous installation of software that has conflicting dependencies (multiple pieces of software that require different versions of the same dependency, for example).

**Environments allow for the compartmentalisation of software** so that different pieces/versions do not interfere with one another.

# Creating environments, activating, and deactivating environments

To create a conda environment, we use the following command:

```
conda create -n <name of environment>
```

Once an environment is created, we can **activate** it (i.e. enter the room) by typing:

```
conda activate <name of environment>
```

Once we are finished running whatever software is in our environment (see below), we **deactivate** the environment to return to the base environment like so:

```
conda deactivate
```

*Note we do not need to specify the name of the environment when deactivating.*


## FastQC conda environment

The script requires FastQC to be installed in a conda environment on ARC. The conda environment must be named **fastqc-env** (this will be changeable in a future update of the script).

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