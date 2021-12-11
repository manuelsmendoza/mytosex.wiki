# Introduction
There are many genes whose expression is strongly influence by the sex, introducing some bias in the results of gene 
expression analysis and make necessary the individual sexation of each sample previously to sequencing. However, the 
sex determination in some marine invertebrates involved the observation of gametes or mature gonads which are no 
always available so here we present a novel tools to determine the sex of marine bivalves based on a special mechanisms 
of mitochondria inheritance. Our tool filter the reads that belong to the mitogenomes from the rest of RNA-Seq reads 
and after that quantify multiple metrics to infer the sex of the individual sex. Furthermore, we also implemented 
additional analysis to bring more support to the results, the first is based on dimensional reduction of multiple 
metrics quantified previously and, the other, is a phylogenetic analysis of protein-coding genes extracted from the 
samples and from other species.

## Metrics
### Genome coverage
### Sequencing depth
### Sequencing depth uniformity


# Implementation
`MyToSex` infers the sex of some bivalves species based on the mitochondrial genomes content. It is distributed under 
MIT license and its code is freely available in this repository and can be installed as follows:

```shell
conda create --yes --name mytosex_env
conda install --yes --name mytosex_env --channel channel_name mythosex [...] 
```

`MyToSex` can be used as follows:
```shell
conda activate mytosex_env 
python mytosex.py settings.yaml
```

## Settings description
The different options to use in the analysis can be passed to `MyToSex` using a `yaml` file, which can be separated 
into five blocks of information:
1. **Resources** (Optional): Assign the computational resources (number of threads and maximum memory) to use. If this 
    information is not provided, then all the threads and the whole memory will be employed.
2. **Output directory**: The directory path to store the result.
3. **Mitotypes of references**: Both mitotypes (mtF and mtM) from the specie that we are analysing. 
    This information can be stored locally so, only the path is required; but it also can be fetched from the NCBI
    Nucleotide database, providing the sequence accession. If the references are fetched from the database, an alias 
    will be required to identify them together with a common name.
4. **Samples reads**: Specify the sample alias and the path to the reads. The samples can be single-end or paired-end 
    and can ben fetched from the NCBI SRA database if required.
5. **Other species mitogenomes** (Optional): Sequence of other mitogenomes from different species, these species can 
    have or not double uniparental inheritance also, or not.

We present an example of settings file [here](https://github.com/manuelsmendoza/mytosex/blob/master/settings.yaml).
