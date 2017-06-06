# Helpful macros

There are helpful macros for writing workflows in `modules/Makefile.inc`.  These macros are useful for launching scripts to the cluster (SGE/PBS).  Here I will go over the most useful macros and their arguments, and give an example.

`LSCRIPT`: Submits the specified script to the cluster, requesting the default amount of memory. For example, to run sort on a text file,

```
%.sorted.txt : %.txt
    $(call LSCRIPT,"sort $< > $@")
```

`LSCRIPT_MEM`: Submits the specified script to the cluster and request memory. For example, to merge two bam files:

```
%.bam : %.1.bam %.2.bam
    $(call LSCRIPT_MEM,7G,8G,"samtools merge $^ $@")
```
`LSCRIPT_PARALLEL_MEM`: Submits a job that requires multiple CPUs and a certain amount of memory _per_ CPU. For example, to run bwa mem on 8 cores. 

```
%.bwamem.bam : %.1.fastq.gz %.2.fastq.gz
    $(call LSCRIPT_PARALLEL_MEM,8,1G,1.5G,"bwa mem -t 8 hg19.fasta $^ | samtools view -bhS - > $@")
```

`LSCRIPT_CHECK`, `LSCRIPT_CHECK_MEM`, and `LSCRIPT_CHECK_PARALLEL_MEM`: Submits a job and checks for non-zero file size of `$@`.  This is almost essential when running jobs that create small files.  For example, sorting a vcf file:

```
%.sorted.vcf : %.vcf
    $(call LSCRIPT_CHECK,"vcf-sort ref.dict $< > $@")
```

`LSCRIPT_ENV`, `LSCRIPT_ENV_CHECK`, `LSCRIPT_ENV_CHECK_MEM`, etc.: Submit a job a that uses the specified anaconda environment instead of the default. For example,

```
%.bwamem.bam : %.1.fastq.gz %.2.fastq.gz
    $(call LSCRIPT_ENV_PARALLEL_MEM,bwa-0.7.12,8,1G,1.5G,"bwa mem -t 8 hg19.fasta $^ | samtools view -bhS - > $@")
```

This will probably be refactored into something a bit easier to use at some point (e.g. running a wrapper python script  would be preferable).