# PostGWAS-tools

Last update: `3/9/2021`

![Work flow](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig%201.%20workflow.png)


# Download and Install

This program is provided as a Docker image. You need to download the Docker image and run in the Docker environment.

See details in [[Download and Install]] page.


## Test Docker image

```CMD
docker run kisudsoe/postgwas:latest Rscript postgwas-exe.r --help
```


# Usage

See details in [[Usage]] page.


# 1. Getting started

* [[Option 1. GWAS Catalog Trait]]
* [[Option 2. Gene list]]
* [[Entry - SNP Rsid list]]

# 2. Basic analysis

* [[Basic 1. Functional annotations]]
* [[Basic 2. Summary plots]]
* [[Basic 3. Variant effect analysis]]

# 3. Advanced analysis

* [[Advance 1. Erichment analysis - Roadmap]]
* [[Advance 2. Gene-set analysis]]

# Additional information

* About [[db_gwas]]

# Citation

* Kim, Seung-Soo, et al. "A comprehensive integrated post-GWAS analysis of Type 1 diabetes reveals enhancer-based immune dysregulation." PloS one 16.9 (2021): e0257265. Doi: 
[10.1371/journal.pone.0257265](
https://doi.org/10.1371/journal.pone.0257265)