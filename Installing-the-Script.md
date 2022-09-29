# Download & Install the Script

The script is a simple Python script and only requires that Python be installed on your computer.

To use this script, go to the [homepage of this GitHub repo](https://github.com/cizydorczyk/ARC/), click the green 'Code' button in the top right, and click 'Download ZIP'.

Simply unzip the file by double clicking on it and extract the contents to wherever you want the Python script to reside.

There are two ways to run the script: as an executable or as a python script.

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

If making the script executable does not work for whatever reason, or you simply prefer to run it as a python script, all you have to do is add 'python' in front of the call to the script, like so:

```
python /path/to/create_arc_fastqc_trimmomatic_unicycler_jobs.py --help
```

## Script help menu

Regardless of how you run the script (as an executable program or as a python script), you should get the following help menu when testing the installation as above:

```
$ create_arc_fastqc_trimmomatic_unicycler_jobs.py --help
usage: create_arc_fastqc_trimmomatic_unicycler_jobs.py [-h] -an str [-nt int]
                                                       [-mx int] -mt MAXTIME
                                                       [-p str] -i file -cs
                                                       int [-fe str] -pe str
                                                       -d path/to/dir -o
                                                       path/to/dir -j
                                                       path/to/dir -pre str -e
                                                       str [-a file] [-ml int]
                                                       [-r int] [-q int]
                                                       [-mo str] [-dp float]
                                                       [-mc int]

Create FastQC, Trimmomatic, Unicycler, or SKESA jobs for ARC.

optional arguments:
  -h, --help            show this help message and exit
  -an str, --analysis str
                        Analysis to run, one of: fastqc, trimmomatic,
                        unicycler, or skesa. Required. (default: None)
  -nt int, --num_threads int
                        Number of threads to use for job. Set based on
                        partitions desired. Default=8 appropriate for
                        partitions single,lattice. (default: 8)
  -mx int, --memmax int
                        Max memory to use for job in MB; default=all available
                        (0). Required. (default: 0)
  -mt MAXTIME, --maxtime MAXTIME
                        max time for job to run. Required. (default: None)
  -p str, --partitions str
                        ARC partitions to use, comma-separated list;
                        default="single,lattice". Required. (default:
                        single,lattice)
  -i file, --isolate_list file
                        path to isolate list on local computer; one isolate
                        per line in list. Required. (default: None)
  -cs int, --chunk_size int
                        number of isolates (chunk) to analyze in one job file.
                        Required. Recommended size for Unicycler = 1.
                        (default: None)
  -fe str, --fastq_ending str
                        fastq file ending, one of: .fastq, .fq, .fastq.gz, or
                        .fq.gz. Required. (default: .fastq.gz)
  -pe str, --pair_ending str
                        how forward/reverse read pairs are specified. One of
                        _1,_2 or _R1,_R2. (default: None)
  -d path/to/dir, --input_dir path/to/dir
                        input directory on ARC containing fastq files to be
                        trimmed. Default = current dir. Required. (default:
                        None)
  -o path/to/dir, --output_dir path/to/dir
                        output directory on ARC where trimmed files will be
                        placed. Default = current dir. Required. (default:
                        None)
  -j path/to/dir, --jobs_dir path/to/dir
                        directory (local) to write job files to. default =
                        current dir. Required. (default: None)
  -pre str, --prefix str
                        job name prefix for job scripts, .out, and .err files.
                        Required. (default: None)
  -e str, --env str     Conda environment on ARC that has desired analysis
                        software installed. Required. (default: None)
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