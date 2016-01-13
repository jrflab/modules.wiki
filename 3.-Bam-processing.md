## Combining bam files

### Merging bams

This example will take two bam files, sample1.bam + sample2.bam, and combine them into a new sample3.bam file and fix the read groups such that all reads in sample3.bam have read group sample3.

  1. In samples.split.txt, located in the root directory, add _tab-delimited_ lines:

     ```
     sample3 sample1
     sample3 sample2
     ```

  2. Execute the make target to merge with post-processing flags as defined in `modules/aligners/align.inc`:

     ```make merge_bam```

     sample3.bam should now be located in the bam/ directory

## Fixing read groups

To fix read groups for bams obtained by from a collaborator or elsewhere, place the bams in `unprocessed_bam` and ensure the names of the bams to be processed are in `samples.txt` or whatever the `SAMPLE_FILE` is set to and run `make fix_rg`.

### Remove downstream files if needed

```
find mutect strelka varscan snp_vcf tables facets -name "*sample1*" -o -name "*sample2*" | xargs -I {} rm -rf {}; \
rm -rf alltables summary
```