# Setup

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

For example, I can upload my raw fastq files residing in `/home/project/raw-fastq-files/` to ARC like so:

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
* To specify which pair (forward or reverse) the file corresponds to with _1 for forward reads and _2 for reverse reads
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

# Download & Install the Script.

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
```