This tutorial covers an easy way to use the `rsync` utility to move files to/from ARC.

# The `rsync` Utility

`rsync` is a tool to quickly and efficiently copy files between locations, including over the internet.

`rsync` is a good choice of tool because:

- It can pick up where it left off during a copy/upload/download, even if the copy/upload/download is suddenly interrupted.
- Only copies/uploads/downloads files that *are not present* in the destination folder. This means it will not waste time copying a file if it already exists in the target location.
- It has many options, allowing for fine control of its behavior.


# Using `rsync`

The general syntax of `rsync` is:

```
rsync [-options] <location to copy from> <location to copy to>
```

Options can be omitted if none are desired, but a good set of options to use is `-av`, i.e.

```
rsync -av <location to copy from> <location to copy to>
```

The `-a` option tells `rsync` to run in "archive" mode, which in brief, preserves a bunch of modification times, permissions, and other...things...but importantly **runs in recursive mode**, meaning it will copy the directory and all directories in it as well (which `rsync` won't do by default).

The `-v` option simply tells `rsync` to run in **verbose** mode (i.e. to print stuff to the terminal).

Another interesting option is the `--delete` option. It is used to delete all files at the <location to copy to> that are ****not**** present in the `location to copy from`. This is useful, for example, when uploading files to ARC but you want to remove other files at the destination that are no longer necessary and were deleted on your local machine.


# Upload Files to ARC

To upload a folder to ARC, we can use a command like so:

```
rsync -av /local/directory/with/fastq-files username@arc.ucalgary.ca:/path/to/location/on/arc/
```

**Note** that here, when we specify the `location to copy to`, we are first specifying our `username@arc.ucalgary.ca`, followed by a ':', followed by the `location to copy to` **on ARC**. Also note that **there is no space before or after the ":"**.

**Also Note** that there is no forward slash ('/') after the name of the first directory we wish to upload -- this means the *entire directory* will be uploaded to our desired location on ARC. If we had included the trailing '/', then only the *contents* of the raw fastq directory would be uploaded, meaning individual raw fastq files.

After running a command like this, you will be prompted for your password (ARC account password). Simply type it and hit 'Enter', and the file upload process will begin.

* `local/directory/with/raw/fastq/files/` with the directory where we have our fastq files stored on our local computer 
* `username@arc.ucalgary.ca` with our real username for ARC, and 
* `/path/to/desired/directory/on/arc/` with the folder on ARC where we want our fastq files to reside. 

 **Also note the ':' between our username and the directory to which we are uploading.**

For example, we can upload our raw fastq files residing in `/home/project/raw-fastq-files/` to ARC like so:

`rsync -av /home/project/raw-fastq-files conrad.izydorczyk@arc.ucalgary.ca:/home/conrad.izydorczyk/project/`

This will copy the entire `raw-fastq-files` directory (and all its contents) to `/home/conrad.izydorczyk/project/` on ARC.