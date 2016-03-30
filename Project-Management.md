# Project Management
Page related to project management

## Receiving Sequencing Data
### Add data to Google docs

https://docs.google.com/spreadsheets/d/1WpqKr47xqyFqDUHW7zkiis8YCL0Fh06Wqd-iXHTFvws

1. Add project number to Seq Overview sheet
2. Add project to Projects Sheet or update existing project
3. If applicable put samples in Samples sheet

### Download the data from the seq server on the cluster

First, ssh to the cluster. If it is a one off analysis, create a directory in: 

```
~/share/projects/
```

If you are using the pipeline, create a directory in:

```
~/share/data/
```
E.g.
```
mkdir ~/share/data/myproject
cd !$
```
Remember to add these paths to the [google docs](https://docs.google.com/spreadsheets/d/1WpqKr47xqyFqDUHW7zkiis8YCL0Fh06Wqd-iXHTFvws). If you are using the pipeline, create a `rawdata` directory:
```
mkdir rawdata
cd !$
```
Next, download the data from the seq server using smbclient:
```
smbclient  //seq/reisfilj/ -W MSKCC -U [username]
```
You can download a folder recursively by typing:
```
recurse ON
prompt OFF
```
Then `cd` to the project directory in smbclient and type `mget *`, e.g.:
```
cd MiSeq\Project_6603
mget *
```
Again, if using the pipeline, continue to [intialize pipeline](https://github.com/jrflab/modules/wiki/2.-Pipeline-fundamentals#initialize-pipeline).

