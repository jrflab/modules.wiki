## Combining bam files

### Merge bams

This example will take two bam files, sample1.bam + sample2.bam, and combine them into a new sample3.bam file.

  1. Ensure the samples you would like to combine are in the bam/ directory.
  2. In samples.split.txt, located in the root directory, add the following lines:

     ```
     sample3.bam sample1.bam
     sample3.bam sample2.bam
     ```
  3. Execute the make target to merge:

     ```make process_bam```
     sample3.bam should now be located in the bam/ directory

### Fixing bam read groups

  1. Create merged_bam directory in the root project directory if it does not yet exist:

     ```mkdir merged_bam```
  2. Move new bam file to the merged_bam directory.

     ```mv bam/sample3.bam merged_bam/sample3.bam```
  3. Execute the make target to fix read grops:

     ```make fix_rg```
  4. Remove the bam index file and reindex to new read groups.

     ```
     rm bam/sample3.bam.bai; \
     samtools index bam/sample3.bam
     ```
  5. Regenerate md5 hash file.
     ```md5sum bam/sample3.bam > bam/sample3.bam.md5```

  5. Move processed sample back to bam directory.

     ```mv merged_bam/sample3.bam bam/sample3.bam```

### Remove downstream files if needed
```
find mutect strelka varscan snp_vcf facets -name "*13-MGA*" | xargs -I {} rm -rf {}; \
find alltables -name "*mutect*" | xargs -I {} rm -rf {}; \
rm -rf excel
```