# Setup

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

## Upload raw fastq files to ARC 

To be able to use this script to create jobs for running FastQC on ARC, we first need to **upload our raw fastq files to ARC**.

This can be achieved using the `rsync` command line tool. `rsync` is a good choice because it can pick up where it left off during an upload/download even if the upload/download is suddenly interrupted in the middle of moving a file. It also only uploads/downloads files that are not already present at the destination folder, which means it avoids unnecessary transfer of files, which may be slow for a lot of large files.

The general syntax of `rsync` is `rsync /folder/we/wish/to/upload /folder/we/wish/to/upload/to/`. 

For example, to upload raw fastq files to ARC, we can use a command like:

`rsync -av /local/directory/with/raw/fastq/files username@arc.ucalgary.ca:/path/to/desired/directory/on/arc/`

where we simply replace 

* `local/directory/with/raw/fastq/files/` with the directory where we have our fastq files stored on our local computer 
* `username@arc.ucalgary.ca` with our real username for ARC, and 
* `/path/to/desired/directory/on/arc/` with the folder on ARC where we want our fastq files to reside. 

**Note that there is no forward slash ('/') after the name of the first directory we wish to upload -- this means the *entire directory* will be uploaded to our desired location on ARC.** If we had included the trailing '/', then only the *contents* of the raw fastq directory would be uploaded, meaning individual raw fastq files. **Also note the ':' between our username and the directory to which we are uploading.**

For example, we can upload our raw fastq files residing in `/home/project/raw-fastq-files/` to ARC like so:

`rsync -av /home/project/raw-fastq-files conrad.izydorczyk@arc.ucalgary.ca:/home/conrad.izydorczyk/project/`

This will copy the entire `raw-fastq-files` directory (and all its contents) to `/home/conrad.izydorczyk/project/` on ARC.

## Create an isolate list

The script requires an isolate list to run. This is a plain text file with each isolate/sample's name on a separate line.

For example, if I have five samples named `sample_1`, `sample_2`, etc., the isolate list should look like:

```
sample_1
sample_2
sample_3
sample_4
sample_5
```
This isolate list is **not required on ARC**, and so only needs to exist on your local machine.

## Fastq file naming conventions

All our fastq files in our raw fastq directory we uploaded to ARC must be consistently named. They can be gzipped or not. That is, they need:

* To all have the isolate name in their filename
* To specify which pair (forward or reverse) the file corresponds to with _1 or _R1 for forward reads and _2 or _R2 for reverse reads
* To end with one of: .fastq, .fastq.gz, .fq, or .fq.gz

Proper naming examples include:

```
sample1_1.fastq
sample1_2.fastq

sample2_1.fq
sample2_2.fq

sample3_1.fastq.gz
sample3_2.fastq.gz

sample4_1.fq.gz
sample4_2.fq.gz
```

# Download & Install the Script

The script for creating FastQC jobs is a simple Python script and only requires that Python be installed on your computer.

To use this script, go to the [homepage of this GitHub repo](https://github.com/cizydorczyk/ARC/), click the green 'Code' button in the top right, and click 'Download ZIP'.

Simply unzip the file by double clicking on it and extract the contents to wherever you want the Python script to reside.

## Make the Python script executable

To ensure that you can run the Python script as a program, navigate in your terminal to the directory where you extracted the GitHub repo to and use the `chmod` command like so:

```
# Change directories to downloaded repo:
cd /path/to/downloaded/repo/

# Make script executable as a program using chmod:
chmod -x create_arc_fastqc_trimmomatic_unicycler_jobs.py

# Test that the script works by typing:
/path/to/script/create_arc_fastqc_trimmomatic_unicycler_jobs.py --help
```

## Run as a Python script

If making the script executable does not work for whatever reason, the script can always be run as a normal python script like so:

```
python /path/to/create_arc_fastqc_trimmomatic_unicycler_jobs.py --help
```

## Script help menu

Regardless of how you run the script (as an executable program or as a python script), you should get the following help menu when testing the installation as above:

```
usage: create_arc_trimmomatic_jobs.py [-h] -an str [-nt int] [-mx int] -mt
                                      MAXTIME [-p str] -i file -cs int
                                      [-fe str] -d path/to/dir -o path/to/dir
                                      -j path/to/dir -pre str [-a file]
                                      [-ml int] [-r int] [-q int] [-mo str]
                                      [-dp float] [-mc int]

Create Trimmomatic or FastQC jobs for ARC.

optional arguments:
  -h, --help            show this help message and exit
  -an str, --analysis str
                        Analysis to run, one of: trimmomatic or fastqc.
                        Required for FastQC and Trimmomatic. (default: None)
  -nt int, --num_threads int
                        Number of threads to use for job. Set based on
                        partitions desired. Default=8 appropriate for
                        partitions single,lattice. (default: 8)
  -mx int, --memmax int
                        Max memory to use for job in MB; default=all available
                        (0). Required for FastQC and Trimmomatic. (default: 0)
  -mt MAXTIME, --maxtime MAXTIME
                        max time for job to run. Required for FastQC and
                        Trimmomatic. (default: None)
  -p str, --partitions str
                        ARC partitions to use, comma-separated list;
                        default="single,lattice". Required for FastQC and
                        Trimmomatic. (default: single,lattice)
  -i file, --isolate_list file
                        path to isolate list on local computer; one isolate
                        per line in list. Required for FastQC and Trimmomatic.
                        (default: None)
  -cs int, --chunk_size int
                        number of isolates (chunk) to analyze in one job file.
                        Required for FastQC and Trimmomatic. Recommended size
                        for Unicycler = 1. (default: None)
  -fe str, --fastq_ending str
                        fastq file ending, one of: .fastq, .fq, .fastq.gz, or
                        .fq.gz. Required for FastQC and Trimmomatic. (default:
                        .fastq.gz)
  -d path/to/dir, --input_dir path/to/dir
                        input directory on ARC containing fastq files to be
                        trimmed. Default = current dir. Required for FastQC
                        and Trimmomatic. (default: None)
  -o path/to/dir, --output_dir path/to/dir
                        output directory on ARC where trimmed files will be
                        placed. Default = current dir. Required for FastQC and
                        Trimmomatic. (default: None)
  -j path/to/dir, --jobs_dir path/to/dir
                        directory (local) to write job files to. default =
                        current dir. Required for FastQC and Trimmomatic.
                        (default: None)
  -pre str, --prefix str
                        job name prefix for job scripts, .out, and .err files.
                        Required for FastQC and Trimmomatic. (default: None)
  -a file, --adapters_file file
                        path to adapters file on ARC. Required for
                        Trimmomatic. (default: None)
  -ml int, --min_len int
                        minimum length for trimmed reads, MINLEN argument in
                        Trimmomatic. Required for Trimmomatic. (default: None)
  -r int, --read_len int
                        read length to crop to, CROP argument in Trimmomatic.
                        Required for Trimmomatic. (default: None)
  -q int, --min_qual int
                        minimum quality in 4bp sliding window; SLIDINGWINDOW
                        argument in Trimmomatic. Required for Trimmomatic.
                        (default: None)
  -mo str, --mode str   Unicycler mode to run. Choose from bold, normal, or
                        conservative. Required for Unicycler. (default: None)
  -dp float, --depth_filter float
                        Unicycler depth filter to use. Recommended value =
                        0.25. Required for Unicycler. (default: None)
  -mc int, --min_contig_len int
                        Minimum contig length Unicycler should produce.
                        Required for Unicycler. (default: None)
```

# Creating FastQC jobs

There are a LOT of options in this script but we shall walk through them one by one and set the appropriate options for creating FastQC jobs.

### Choose an analysis to create jobs for

The first option we need to set is the `--analysis` option. This tells the script which analysis to create jobs for. The options are 'fastqc', 'trimmomatic', and 'unicycler'.

Since we are interested in running FastQC, we shall set this option to 'fastqc' like so:

```
/path/to/script/create_arc_fastqc_trimmomatic_unicycler_jobs.py --analysis fastqc
```

### Set the relevant ARC parameters

Since we will be submitting jobs on ARC, we need to specify the relevant ARC parameters that tell the ARC scheduler what resources we are requesting.

* `--partitions` This tells ARC which partitions we wish to use to run our jobs. Safe bets are the **single** and **lattice** partitions, as these are rarely used yet have enough cores for our needs and should run quickly. We can specify multiple partitions using a comma between partition names (with no space before/after the comma). So, if we wish to select both the single and lattice partitions, we would set this to: `--partitions single,lattice`
* `--num_threads` tells ARC how many cores we wish to use for each job. This is related to which ARC partitions we wish to use. Assuming we will use the **single** and **lattice** partitions, each of which have 8 cores available, we will set this to 8 like so: `--num_threads 8`
* `--memmax` This tells ARC the maximum amount of memory our jobs will use, and in turn, how much memory ARC should give our jobs. While FastQC is not particularly memory intensive, we will set this to **0**, which is a special way of telling ARC to give us all the memory the requested partitions have. *Note that this corresponds to ~12GB for the single and lattice partitions.* We can set this option like so: `--memmax 0`
* `--maxtime` This tells ARC the maximum amount of time to allow our job to run, specified as HH:MM:SS (e.g. 24:00:00 = 24 hours). FastQC runs quickly, but we will be able to run FastQC on multiple files in a single job later (see `--chunk_size` below). A rule of thumb is that no job should be shorter than 15 minutes in length so as not to waste resources. Even if we run FastQC on ~10 samples (20 files -- forward and reverse reads separately), it should not take too long, so we can set this to 1 hour to be safe but not overly wasteful: `--maxtime 01:00:00`


Putting this all together with the above selection of an analysis type, our command should look like:

```
/path/to/script/create_arc_fastqc_trimmomatic_unicycler_jobs.py --analysis fastqc --partitions single,lattice --num_threads 8 --memmax 0 --maxtime 01:00:00
```

### Set job specific parameters

We now need to tell the script about our input/output files/directories, where our isolate list is, and where we want the script to write our job files to.

* `--isolate_list` sets the path to the isolate list on our machine. This is only used by the script to create job files and does not need to be on ARC. For example, if our isolate list is found in `/home/project/isolate_list.txt`, we can set this to: `--isolate_list /home/project/isolate_list.txt`
* `--input_dir` This is the directory on ARC containing our raw fastq files. For example, from the Setup section above, this was `--input_dir /home/conrad.izydorczyk/project/raw-fastq-files/`
* `--output_dir` sets the output directory where FastQC will write all reports to. For example: `--output_dir /home/conrad.izydorczyk/project/fastqc-output/`
* `--jobs_dir` This is the directory on our local machine where the script will write job scripts (.slurm files) to. These can then be uploaded to ARC and submitted. For example: `--jobs_dir /home/project/fastqc-jobs/`

An important option to set next is the `--chunk_size` option. This tells the script how many FastQC commands to place in a single job script. The greater the number, the longer an individual job will run and the more samples an individual job will process. This can be as low as 1 or as high as the total number of samples. **A good starting place is 10**, which will run FastQC on 20 files total (once for each forward/reverse pair for each sample):

```
--chunk_size 10
```

Another important option is the `--fastq_ending` option. This tells the script what our fastq files end with, and whether they are gzipped or not. The options are '.fastq', '.fastq.gz', '.fq', and '.fq.gz'. Note that this only specifies the *file extension* of the fastq files, and not the forward/reverse read pairs. Depending on how our files are named, the following are all appropriate settings for this option:

```
--fastq_ending .fastq
--fastq_ending .fastq.gz
--fastq_ending .fq
--fastq_ending .fq.gz
```

Similarly, whether paired fastq files end with _1 and _2 or _R1 and _R2 is set with the `--pair_ending` option. If our files end in _R1.fastq.gz for forward reads and _R2.fastq.gz, for example, we would set this option like so: `--pair_ending _R1,_R2`. **Note there is no space between the comma and the endings.**

The last option we have to set is the `--prefix` option. This is simply a short prefix to use for our job names. For example, if we set `--prefix fqc`, our output job files will be named `0.fqc.slurm`, `1.fqc.slurm`, etc. (for as many job files as is required to include all samples, based on chunk size set previously).

#### Putting this all together, we get the following command:
```
/path/to/script/create_arc_fastqc_trimmomatic_unicycler_jobs.py --analysis fastqc --partitions single,lattice --num_threads 8 --memmax 0 --maxtime 01:00:00 --isolate_list /home/project/isolate_list.txt --input_dir /home/conrad.izydorczyk/project/raw-fastq-files/ --output_dir /home/conrad.izydorczyk/project/fastqc-output/ --jobs_dir /home/project/fastqc-jobs/ --chunk_size 10 --fastq_ending .fastq.gz --prefix fqc
```

### And that's it!

That completes are call to the script to create fastqc jobs. The script will do the rest and output our job files (.slurm files) into the directory we specified with `--jobs_dir`. This directory can then be uploaded to ARC and the jobs submitted to the scheduler.