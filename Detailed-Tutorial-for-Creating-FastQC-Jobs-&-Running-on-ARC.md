# Setup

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



# Creating FastQC jobs

## Required options

The options required for creating FastQC jobs include:

- `--analysis`
- `--partitions`
- `--maxtime`
- `--memmax`
- `--num_threads`
- `--env`
- `--isolate_list`
- `--chunk_size`
- `--fastq_ending`
- `--pair_ending`
- `--input_dir`
- `--output_dir`
- `--jobs_dir`
- `--prefix`

Below, we go over what these options mean and how to set them.

## Choose an analysis to create jobs for

The first option we need to set is the `--analysis` option. This tells the script which analysis to create jobs for. The options are 'fastqc', 'trimmomatic', and 'unicycler'.

Since we are interested in running FastQC, we shall set this option to 'fastqc' like so:

```
/path/to/script/create_arc_fastqc_trimmomatic_unicycler_jobs.py --analysis fastqc
```

## Set the relevant ARC parameters

Since we will be submitting jobs on ARC, we need to specify the relevant ARC parameters that tell the ARC scheduler what resources we are requesting.

* `--env` This is the name of the conda environment in which FastQC is installed. For example, if FastQC was installed in an environment called `fastqc-env`, then we set this option like so: `--env fastqc-env`
* `--partitions` This tells ARC which partitions we wish to use to run our jobs. Safe bets are the **single** and **lattice** partitions, as these are rarely used yet have enough cores for our needs and should run quickly. We can specify multiple partitions using a comma between partition names (with no space before/after the comma). So, if we wish to select both the single and lattice partitions, we would set this to: `--partitions single,lattice`
* `--num_threads` tells ARC how many cores we wish to use for each job. This is related to which ARC partitions we wish to use. Assuming we will use the **single** and **lattice** partitions, each of which have 8 cores available, we will set this to 8 like so: `--num_threads 8`
* `--memmax` This tells ARC the maximum amount of memory our jobs will use, and in turn, how much memory ARC should give our jobs. While FastQC is not particularly memory intensive, we will set this to **0**, which is a special way of telling ARC to give us all the memory the requested partitions have. *Note that this corresponds to ~12GB for the single and lattice partitions.* We can set this option like so: `--memmax 0`
* `--maxtime` This tells ARC the maximum amount of time to allow our job to run, specified as HH:MM:SS (e.g. 24:00:00 = 24 hours). FastQC runs quickly, but we will be able to run FastQC on multiple files in a single job later (see `--chunk_size` below). A rule of thumb is that no job should be shorter than 15 minutes in length so as not to waste resources. Even if we run FastQC on ~10 samples (20 files -- forward and reverse reads separately), it should not take too long, so we can set this to 1 hour to be safe but not overly wasteful: `--maxtime 01:00:00`


Putting this all together with the above selection of an analysis type, our command should look like:

```
/path/to/script/create_arc_fastqc_trimmomatic_unicycler_jobs.py --analysis fastqc --partitions single,lattice --num_threads 8 --memmax 0 --maxtime 01:00:00
```

## Set job specific parameters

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

#### Putting this all together

Putting the above commands together, we get:

```
/path/to/script/create_arc_fastqc_trimmomatic_unicycler_jobs.py --analysis fastqc --partitions single,lattice --num_threads 8 --memmax 0 --maxtime 01:00:00 --isolate_list /home/project/isolate_list.txt --input_dir /home/conrad.izydorczyk/project/raw-fastq-files/ --output_dir /home/conrad.izydorczyk/project/fastqc-output/ --jobs_dir /home/project/fastqc-jobs/ --chunk_size 10 --fastq_ending .fastq.gz --prefix fqc
```

### And that's it!

That completes are call to the script to create fastqc jobs. The script will do the rest and output our job files (.slurm files) into the directory we specified with `--jobs_dir`. This directory can then be uploaded to ARC and the jobs submitted to the scheduler.