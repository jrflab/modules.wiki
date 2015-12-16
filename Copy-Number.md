# Facets

## Useful Info
* logACR = mafR
* tcn = naive total copy # estimate / tcn.em is the second-pass correction & should be used
* lcn = naive lesser copy # estimate / lcn.em is the second-pass correction & should be used
* Facets does allele-specific calls which Absolute does not do. These are necessary for clonality analysis.

## Preparation Notes
* Facets needs at least 50-100 read depth

## Running

```
make facets
```

## Troubleshooting

### if ```make facets``` fails outright
#### potential problems
* extremely low sequencing depths of either tumor or normal
* chromosome 23 instead of X (or the other way round, I cannot remember)
* for some reason, input base count files not perfectly coordinate sorted
* really noisy data and you would need to lower cval
* mismatched normal

#### fixes
* decrease FACETS_CVAL2 & FACETS_PRE_CVAL
* decrease FACETS_MIN_NHET

### if default parameters result in poor segmentation
#### potential problems
* sequencing artifacts can have "wavy" characteristic
* 

#### fixes
* rerun facets with an adjustment flag. for example:
```
make -f modules/copy_number/facets.mk FACETS_PRE_CVAL=150
```
The default is set to 50. For targeted sequencing, this value can be set lower, for exomes facets can be set higher. 150 is a reasonable value for very noisy exome data.

[facets documentation](http://biostats.bepress.com/cgi/viewcontent.cgi?article=1030&context=mskccbiostat)

### contact
Venkatraman Seshan ```seshanv@mskcc.org```

***

# ABSOLUTE
## Choosing input source
ABSOLUTE uses copy number data from a variety of different programs, specify which one you want to use in the your `config.inc` file. For facets for instance you can add the line: `USE_FACETS_COPYNUM = true` to your `config.inc` file. This variable is used [here in the code](https://github.com/raylim/modules/blob/master/clonality/absoluteSeq.mk#L32). Please see the code for other options of input files. At the time of writing varscan, titan, facets and oncoscan are all supported. 

## Run params

```
MEM=4G
```

## Run ABSOLUTE

```
make absolute_seq
```

## Review
After running `absolute_seq`, view the solutions proposed in `absolute/results/{samplename}.ABSOLUTE_plot.pdf`. To pick a solution for each of the samples, copy the calls txt file:
```
cp absolute/review/all.PP-calls_tab.txt absolute/review/all.PP-calls_tab.reviewed.txt
```
Then add an extra column at the start of each line (except the header) in the `.reviewed.` file. In that column specify the index of the solution you picked (1-based indexing, **not** zero-based). For example the third solution for sample ABC1T would be:
```
array   sample  call status purity  ploidy  Genome doublings    delta   Coverage for 80% power  Cancer DNA fraction Subclonal genome fraction   tau E_CR
3  ABC1T_ABC1N ABC1T_ABC1N called  0.62    1.13    0   0.43    9   0.48    0   1.11185614885492    0
```
Once you are done reviewing run:
```
make -f modules/clonality/absoluteSeq.mk absolute_reviewed
```
to get the results in `absolute/reviewed/`

## Add results to excel mutations table
If you want to add the cancer cell fraction column of each mutation to the summary excel of the pipeline add the following line to your `config.inc`:
```
EXCEL_MERGE_ABSOLUTE = true
```
This variable is used [here in the code](https://github.com/raylim/modules/blob/master/excel/mutationSummary.mk#L19).

## reference material
[run parameter info](http://www.broadinstitute.org/cancer/software/genepattern/using-hapseg-and-absolute-in-genepattern)