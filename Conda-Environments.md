# What is conda?

Conda comes in two flavors - Anaconda, a full sized version, and Miniconda, a bare-bones version. Regardless, **conda is a package manager**. That is, it is used to manage, install, update, and remove software on your machine.

What is the advantage of using conda? Answer: it handles dependencies for you. If a program relies on 10 other programs to run, you only need to ask conda to install the main program, and it will automatically find compatible versions of the remaining 10 and install them for you.

# What are environments?

Environments are discrete, digital "spaces" where conda can install software. Think of them as "rooms", into which conda can put "furniture" (software/programs). When you have conda installed & you fire up your terminal, you are in the **base** environment -- the default room. You are more than welcome to simply install programs here and not think twice about it...

But you may want to think twice. Often, various programs depend on specific versions of other programs to work. When a situation arises where you need two different versions of the same software, you will have to pick and choose which you keep, or perhaps will have to constantly specify which version each program should use.

Sounds like a pain.

That's where environments come in. Whenever you wish to install a new program, you can simply ask conda to create a new environment, into which you can then install your desired program. Conda will download all requirements the program has, such as requiring a specific version of python to be installed, into this and only this environment. i.e. It fills the "room" (environment) with "furniture" (your program + its dependencies).

The great thing about rooms? They're discrete. That means that if you enter a different room, you have a fresh start as to what you put in it. Same goes for conda environments -- when you create a new environment, you have a blank slate as to what goes in it. So if two pieces of software require different versions of some dependency, simply install each in a separate environment and voila -- no problems!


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