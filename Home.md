Welcome to the single-cell-DNA wiki!

# Pipeline Goal: 

Perform single-cell DNA-seq analysis from FastQ files to figures file for missionbio tapestri data.

# Steps available:

* Alignment
* Preprocessing (filtering bad quality variants, CNV and cells)
* SNV_CNV (Normalization dimension Reduction and clustering)
* PROTEIN (Normalization dimension Reduction and clustering)
* ALL (Combining DNA-seq analysis & Proteomic analysis)
* Phylogeny (reconstruction of mutations events)


![](https://brcf.medicine.umich.edu/wp-content/uploads/2022/05/TapestriWorkflow.png)

# Usage
***
## Usage on Flamingo, the GR's computing cluster

:heavy_exclamation_mark: if you already used the single-cell RNA-seq pipeline it is identical

* make the parameters file according to your needs (see below how to configure the parameter file)
* indicate the path to this file in the path_to_configfile variable
* run the snakemake command

```
module load singularity

path_to_configfile="<path/to/your_configfile.yaml>"
path_to_pipeline="<path/to/single-cell-dna-seq>"

snakemake --profile ${path_to_pipeline}/profiles/local -s ${path_to_pipeline}/Snakefile --configfile ${path_to_configfile}
```

# Configuration
***
## 1. steps: choose the steps to run
| name | description | example | default value |
| --- | --- | --- | --- |
| steps | steps to run | [Aligment,preprocessing,SNV_CNV,ALL,phylogeny] | NA |
| tmp | temporary directory | /tmp | NA |
| sample | sample(s) to run | [sample_1,sample_2] | NA |


## 2.Alignment: create yaml file & launch tapestri pipeline
| name | description | example | default value |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
