Welcome to the modules wiki!

# Initialize pipeline
Assuming you are working on our cluster with all dependencies installed. Go to the project dir and run:
```
wget -qO- https://raw.githubusercontent.com/raylim/modules/master/scripts/initProject.pl | perl
```

Various options can be set in the created `config.inc` file.

# Prepare fastq files
Copy all `fastq` files to `rawdata` directory.

If you have a single run in `rawdata`:
```
bash modules/scripts/prepareFastq.sh > samples.txt
```
If you have multiple runs in `rawdata`:
```
bash modules/scripts/prepareMultirunFastq.sh > samples.txt
```
Both will generate a tab-delimited file, `samples.split.txt`, that maps a sample to the corresponding fastq files, e.g.:

```
$ head -5 samples.split.txt
SCC1T   SCC1T_ACTGAT4001
SCC1T   SCC1T_ACTGAT4002
SCC1T   SCC1T_ACTGAT4003
SCC1T   SCC1T_ACTGAT4004
SCC1T   SCC1T_ACTGAT4005
```

Sometimes data will be in a form that will not be recognized by the aforementioned bash scripts.  In that case, the tab-delimited `samples.split.txt` will have to be created manually.  All special characters, including underscores should be removed from sample names.  It is also preferable that samples do not start with a digit. 

## Trim fastq

If you need to trim the reads before aligning you can do so as follows.

Rename the `fastq` dir:

```
mv fastq unprocessed_fastq
```

Change `config.inc`. If you for instance want to remove 30 bases from both ends of the read add the following two lines:

```
TRIM_READS = true
TRIM_OPTS = -s 30 -e 30
```

Afterwards you can [align](#alignment) the reads.

# Execute single submodule
1. Navigate to root directory of the local repo
2. Execute simulated compilation [-f to specify specific files, -n to perform print-only run]

```make -nf /full/path/to/make.mk```

# Alignment
For RNASeq
```
make bowtie
```
Otherwise
```
make bwamem
```

# Mutation Reports
## Excel summary
Generate an excel with all snv and indel mutations
```
make mutation_summary
```
## Revertant mutations
Generate a heatmap with all recurrent nonsynonymous mutations in `recurrent_mutations/` as well as tsvs of the data that the plot is based on:
```
make recurrent_mutations
```


# Case-Specific Workflows
## Exome/MSK-IMPACT/breast panel or any other solution capture based DNA sequencing method
1. align
```make bwamem```
2. QC
```make bam_interval_metrics fastqc snpcaller```
3. call mutations
```make mutect strelka varscanTN merge_strelka_varscan mutation_summary```
4. call CNAs
```make facets```

Running the workflows in sequence:
```make bwamem && make -j 10 bam_interval_metrics fastqc snpcaller mutect strelka varscanTN facets && make merge_strelka_varscan mutation_summary```

To interrupt a running workflow, find the pid of the make process (with `ps` or save `$!` after running make) and type ```kill -- -{pid}```.  An alternative if you have the controlling shell with the make job, is to terminate it there.  While make should handle being killed gracefully, it is nonetheless prudent to check for truncated, or 0-size files that are left behind.