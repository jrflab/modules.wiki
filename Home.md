Welcome to the modules wiki!

# Initialize pipeline
Assuming you are working on our cluster with all dependencies installed. Go to the project dir and run:
```
wget -qO- https://raw.githubusercontent.com/raylim/modules/master/scripts/initProject.pl | perl
```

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
Both will generate a files `samples.split.txt` that maps a sample to the corresponding fastq files, e.g.:

```
$ head -5 samples.split.txt
SCC1T   SCC1T_ACTGAT4001
SCC1T   SCC1T_ACTGAT4002
SCC1T   SCC1T_ACTGAT4003
SCC1T   SCC1T_ACTGAT4004
SCC1T   SCC1T_ACTGAT4005
```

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

# Exome/MSK-IMPACT/breast panel or any other solution capture based DNA sequencing method
1. align
```make bwamem```
2. QC
```make bam_interval_metrics fastqc snpcaller```
3. call mutations
```make mutect strelka varscanTN merge_strelka_varscan mutation_summary```
4. call CNAs
```make facets```