### Header for mutation_summary.xlxs

| current | CHROM | POS | TUMOR_SAMPLE | NORMAL_SAMPLE | ANN[*].GENE | ANN[*].HGVS_P | ANN[*].HGVS_C | ANN[*].EFFECT | TUMOR_MAF | NORMAL_MAF | TUMOR.DP | NORMAL.DP | dbNSFP_ExAC_Adj_AF | dbNSFP_MutationTaster_pred | cancer_gene_census | kandoth | lawrence | hap_insuf | REF | ALT | ANN[*].IMPACT |
|---------|-------|-----|--------------|---------------|-------------|---------------|---------------|---------------|-----------|------------|----------|-----------|--------------------|-----------------------------|--------------------|---------|----------|-----------|-----|-----|---------------|
| proposed | CHROM | POS | TUMOR_SAMPLE | NORMAL_SAMPLE | GENE | AA_CHANGE | BASE_CHANGE | EVENT_EFFECT | TUMOR_MAF | NORMAL_MAF | TUMOR_DP | NORMAL_DP | dbNSFP_ExAC_Adj_AF ?? | MUT_TASTER_PRED | CG_CENSUS | KANDOTH | LAWRENCE | HAP_INSUFFICIENT | REF_BASE | ALT_BASE | EVENT_IMPACT |

### Additions

#### Reference guide
* Short explanation of each column & which algorithm it came from.

#### Columns
* Quality of tumor & normal call at each position
* Facets CN assignment via segment lookup
* Absolute results - Allele-specific CN, CCF
* Pyclone clonal estimates
* Pathway association?
* DBSNP & other database status

We should be keeping REF/ALT & TUMOR/NORMAL labeled consistently. 'NORMAL.DP' above actually refers to REF depth.

#### Files
* Per-sample subset tables
* Per-sample tables
* .tsv versions