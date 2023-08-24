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
## 1. steps & alignment: choose the steps to run
| name | description | example | default value |
| --- | --- | --- | --- |
| steps | steps to run | [Aligment,preprocessing,SNV_CNV,ALL,phylogeny] | NA |
| tmp | temporary directory | /tmp | NA |
| sample | sample(s) to run | [sample_1,sample_2] | NA |
| reference_genome_path | path of the reference genome | "/mnt/beegfs/pipelines/single-cell_dna/tapestri_database/v2/hg19/ucsc_hg19.fa" | "/mnt/beegfs/pipelines/single-cell_dna/tapestri_database/v2/hg19/ucsc_hg19.fa" |
| reference_genome | reference genome release | "hg19" | "hg19" |
| type_analysis | select your analysis dna or dna+protein" | "dna+protein" | NA |
| panel_path | path of your panel of variants | "/your/path/to/panel/file/location" | NA |
| panel_protein_path | path of the reference fasta for protein | "/mnt//beegfs/pipelines/single-cell_dna/tapestri_database/v2/panels/protein" | "/mnt//beegfs/pipelines/single-cell_dna/tapestri_database/v2/panels/protein" |


## 2.filtering: remove bad quality variants & preprocess your data
| name | description | example | default value |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
