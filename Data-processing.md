## Combining bam files

### Merging bams

This example will take two bam files, sample1.bam + sample2.bam, and combine them into a new sample3.bam file with appropriate post-processing steps such as fixing the read groups such that all reads in sample3.bam have read group sample3.

  1. Move bam files to be merged to unprocessed_bam dir.

  2. In samples.split.txt, located in the root directory, add _tab-delimited_ lines:

     ```
     sample3 sample1
     sample3 sample2
     ```

  3. Execute the make target to merge with post-processing flags as defined in `modules/aligners/align.inc`:

     ```make process_bam MERGE_SPLIT_BAMS=true FIX_RG=true```

     sample3.bam should now be located in the bam/ directory

### Remove downstream files if needed

```
find mutect strelka varscan snp_vcf tables facets -name "*sample1*" -o -name "*sample2*" | xargs -I {} rm -rf {}; \
rm -rf alltables excel
```