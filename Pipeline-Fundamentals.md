# Initialize pipeline
Assuming you are working on our cluster with all dependencies installed. Go to the project dir and run:
```
wget -qO- https://raw.githubusercontent.com/jrflab/modules/master/scripts/initProject.pl | perl
```

# Setting options

Various options can be set in the created `config.inc` file.  For example, the `REF` variable can be set to `mm10`, and `EXOME` can be set to `true` or `false`.  Paths to various binaries can be set in the `modules/config.inc` file.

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

## Call mutations against normals
Make a file called `sample_sets.txt` in the root dir of the project and add the sample ids with their normal on the same line separated by spaces, e.g.:
```
$ cat sample_sets.txt
S11P S12P S1N
S21P S22P S2N
S3P S3N
S41P S42P S4N
S5P S5N
```

# Executing submodules
## A single submodule
1. Navigate to root directory of the local repo
2. Execute simulated compilation [-f to specify specific files, -n to perform print-only run]

```make -nf /full/path/to/make.mk```

Modules can also be run by specifying the name of the module (listed in `modules/Makefile`).

e.g. ```make bwamem```

## A sequence of submodules

```make bwamem && make -j 10 bam_interval_metrics fastqc snpcaller mutect strelka varscanTN facets && make merge_strelka_varscan mutation_summary```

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
## Recurrent mutations
The recurrent mutations report consists of:
1. Generate a heatmap with all recurrent nonsynonymous mutations in `recurrent_mutations/` as well as tsvs of the data that the plot is based on.
2. Run [sufam](https://github.com/inodb/sufam) against all samples using the set of all nonsynonymous mutations combined and plot those in an ipython notebook (also outputted as HTML). This is useful to e.g. get an idea of why certain mutations were not called in other samples.
To command is:
```
make recurrent_mutations
```
You can further adjust what to display in the sufam plots by setting the following variables in `config.inc` of the project's root dir:
```
SUFAM_PLOT_SAMPLE_ORDER=SAMPLE1 SAMPLE2
SUFAM_PLOT_MIN_NR_SAMPLES_WITH_MUTATION=2
```
The `SUFAM_PLOT_SAMPLE_ORDER` also allows you to select a subset of samples to be plotted (e.g. no normals).
The variables are used in the code [here](https://github.com/jrflab/modules/blob/master/recurrent_mutations/report.mk):
#### 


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

# Contingency

``` make {target} USE_CLUSTER=FALSE```

check the memory used by a dead job while it's still in the queue with ```qacct -j {job name} | grep maxvmem```

# Cluster Usage

## all jobs, all users
```qstat -u "*"```

## full job names
```qstat -r -u {user}```