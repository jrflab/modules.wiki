## merge_fastq
### prereqs

### submakes
modules/fastq_tools/mergeFastq.mk

## gatk
### prereqs

### submakes
modules/variant_callers/gatkVariantCaller.mk

## bwa
### prereqs

### submakes
modules/aligners/bwaAligner.mk

## bwamem
### prereqs

### submakes
modules/aligners/bwamemAligner.mk

## bowtie
### prereqs

### submakes
modules/aligners/bowtieAligner.mk

## tmap
### prereqs

### submakes
modules/aligners/tmapAligner.mk

## tophat_fusion
### prereqs

### submakes
modules/sv_callers/tophatFusion.mk

## tophat
### prereqs

### submakes
modules/aligners/tophatAligner.mk

## cufflinks
### prereqs

### submakes
modules/rnaseq/cufflinks.mk

## process_bam
### prereqs

### submakes
modules/bam_tools/processBam.mk

## bam_metrics
### prereqs

### submakes
modules/qc/bamMetrics.mk

## bam_interval_metrics
### prereqs

### submakes
modules/qc/bamIntervalMetrics.mk

## rnaseq_metrics
### prereqs

### submakes
modules/qc/rnaseqMetrics.mk

## fastqc
### prereqs

### submakes
modules/qc/intervalBamQC.mk

## jsm
### prereqs

### submakes
modules/variant_callers/somatic/jsm.mk

## mutect
### prereqs

### submakes
modules/variant_callers/somatic/mutectVariantCaller.mk

## varscan_cnv
### prereqs

### submakes
modules/copy_number/varscanCNV.mk

## varscan_fpfilter
### prereqs

### submakes
modules/variant_callers/varscanFpfilter.mk

## varscanTN
### prereqs

### submakes
modules/variant_callers/somatic/varscanTN.mk

## varscan
### prereqs

### submakes
modules/variant_callers/varscan.mk


## museqTN
### prereqs

### submakes
modules/variant_callers/somatic/museqTN.mk

## merge_vcfTN
### prereqs

### submakes
modules/vcf_tools/vcfMergeTN.mk

## somatic_sniper
### prereqs

### submakes
modules/variant_callers/somatic/somaticSniper.mk

## som_indels
### prereqs

### submakes
modules/variant_callers/somatic/somaticIndelDetector.mk

## snvmix
### prereqs

### submakes
modules/variant_callers/snvmix.mk

## pyrohmm
### prereqs

### submakes
modules/variant_callers/pyroHMMVar.mk

## compare_vcf
### prereqs

### submakes
modules/vcf_tools/vcfCompare.mk

## merge_vcf_platform
### prereqs

### submakes
modules/vcf_tools/vcfMergePlatform.mk

## compare_vcfTN
### prereqs

### submakes
modules/vcf_tools/vcfCompareTN.mk

## read_depth
### prereqs

### submakes
modules/qc/readDepth.mk

## qualimap
### prereqs

### submakes
modules/qc/qualimap.mk

## hmmcopy
### prereqs

### submakes
modules/copy_number/hmmCopy.mk

## nfuse_wgss_wtss
### prereqs

### submakes
modules/copy_number/nfuseWGSSWTSS.mk

## sum_reads
### prereqs

### submakes
modules/rnaseq/sumRNASeqReads.mk

## exomecnv
### prereqs

### submakes
modules/copy_number/exomeCNV.mk

## exomecnvloh
### prereqs

### submakes
modules/copy_number/exomeCNVLOH.mk

## gistic
### prereqs

### submakes
modules/copy_number/gistic.mk

## freec
### prereqs

### submakes
modules/copy_number/controlFreeC.mk

## freecTN
### prereqs

### submakes
modules/copy_number/controlFreeCTN.mk

## freec_lohTN
### prereqs

### submakes
modules/copy_number/controlFreeCLOHTN.mk

## defuse
### prereqs

### submakes
$(call RUN_MAKE_J,modules/sv_callers/defuse.mk,$(NUM_DEFUSE_JOBS

## chimscan
### prereqs

### submakes
$(call RUN_MAKE_J,modules/sv_callers/chimerascan.mk,$(NUM_CHIMSCAN_JOBS

## oncofuse
### prereqs

### submakes
modules/sv_callers/oncofuse.mk

## lumpy
### prereqs

### submakes
modules/sv_callers/lumpy.mk

## hydra
### prereqs

### submakes
modules/sv_callers/hydra.mk

## pindel
### prereqs

### submakes
modules/variant_callers/pindel.mk

## scalpel
### prereqs

### submakes
modules/variant_callers/somatic/scalpel.mk

## snp6
### prereqs

### submakes
modules/snp6/snp6.mk

## snpcaller
### prereqs

### submakes
modules/variant_callers/snpCaller.mk

## soapfuse
### prereqs

### submakes
modules/sv_callers/soapFuse.mk

## mapsplice
### prereqs

### submakes
modules/sv_callers/mapsplice.mk

## fusioncatcher
### prereqs

### submakes
modules/sv_callers/fusioncatcher.mk

## strelka
### prereqs

### submakes
modules/variant_callers/somatic/strelka.mk

## crest
### prereqs

### submakes
modules/sv_callers/crest.mk

## pyloh
### prereqs

### submakes
modules/ploidy/pyloh.mk

## clonehd
### prereqs

### submakes
modules/clonality/clonehd.mk

## emu
### prereqs

### submakes
modules/mut_sigs/emu.mk


## extract_fastq
### prereqs

### submakes
modules/fastq_tools/extractFastq.mk

## titan
### prereqs

### submakes
modules/copy_number/titan.mk

## ann_titan
### prereqs

### submakes
modules/copy_number/annotateTitan.mk

## samtools_het
### prereqs

### submakes
modules/variant_callers/samtoolsHet.mk

## absolute_seq
### prereqs

### submakes
modules/clonality/absoluteSeq.mk

## merge_strelka_varscan
### prereqs

### submakes
modules/variant_callers/somatic/mergeStrelkaVarscanIndels.mk

## rseqc
### prereqs

### submakes
modules/qc/rseqc.mk

## integrate_rnaseq
### prereqs

### submakes
modules/sv_callers/integrateRnaseq.mk

## integrate
### prereqs

### submakes
modules/sv_callers/integrate.mk


## merge_split_fastq
### prereqs

### submakes
modules/fastq_tools/mergeSplitFastq.mk

## contest
### prereqs

### submakes
modules/contamination/contest.mk

## virus_detection_bowtie2
### prereqs

### submakes
modules/virus/virus_detection_bowtie2.mk

## fix_rg
### prereqs

### submakes
modules/bam_tools/fixRG.mk

## gatk_validation
### prereqs

### submakes
modules/variant_callers/somatic/gatkValidation.mk

## samtools_validation
### prereqs

### submakes
modules/variant_callers/somatic/samtoolsValidation.mk

## norm_copynum
### prereqs

### submakes
modules/copy_number/normalisedCopyNum.mk

## mutation_summary
### prereqs

### submakes
modules/excel/mutationSummary.mk

## recurrent_mutations
### prereqs

### submakes
modules/recurrent_mutations/report.mk

## facets
### prereqs

### submakes
modules/copy_number/facets.mk

## brass
### prereqs

### submakes
modules/sv_callers/brass.mk