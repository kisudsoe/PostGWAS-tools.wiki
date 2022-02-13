# Ensembl Variant Effect Predictor (VEP)

* Ref (hg19): http://grch37.ensembl.org/Homo_sapiens/Tools/VEP?db=core
* Identifiers: https://useast.ensembl.org/info/genome/variation/prediction/predicted_data.html#consequence_type_table

Through Ensembl VEP, you can get various mutation residing information.

## Summary VEP result by using the postgwas-tools

* Download the result with TEXT format (Tab-delimited) as below example `gwas_biomart_32711.txt.gz`:

```text
<#Uploaded_Variation> <Location> <Allele> <Consequence> <IMPACT> <...>
rs772776562	1:962994-962994	A	upstream_gene_variant	MODIFIER	...
rs772776562	1:962994-962994	C	upstream_gene_variant	MODIFIER	...
rs772776562	1:962994-962994	T	upstream_gene_variant	MODIFIER	...
rs772776562	1:962994-962994	A	intron_variant	MODIFIER	...
...
``` 

* Run docker container

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```

* Using VEP meta file in `db_gwas`: "vep_consequences_meta.tsv"

```bash
Rscript src/utils.r --vep \
    --base /data/ensembl_vep/gwas_biomart_32711.txt.gz \
    --meta /data/db_gwas/vep_consequences_meta.tsv \
    --out /data/ensembl_vep
```
```Text
** Run function: utils.r/summ_vep **

Read file: /data/gwas_biomart_32711.vep.gz = 674795 -> ENSG: 303725 -> trim columns = [1] 83741     5
Read file: /data/db_gwas/vep_consequences_meta.tsv = [1] 36  8

Iteration: 28824 [..........] = [1] 28824     5

Write file: /data/ensembl_vep/summ_vep_28824.tsv
Write file: /data/ensembl_vep/summ_vep_table.tsv
Job done for 3.5 min
```


# SNP-nexus

Ref: https://www.snp-nexus.org/v4/

SNPnexus is a web-based variant annotation tool designed to simplify and assist in the selection and prioritisation of known and novel genomic alterations. SNPnexus does not require any installation or registration and is free to use for everyone.

Through using SNP-nexus, you can get the CDS mutation information and so on.


# SNPsea

## References

* Ref: http://pubs.broadinstitute.org/mpg/snpsea/
* Github repo: https://github.com/slowkow/snpsea
* Manual: https://snpsea.readthedocs.io/en/latest/
* Slowikowski, K. et al. SNPsea: an algorithm to identify cell types, tissues, and pathways affected by risk loci. Bioinformatics (2014). doi [10.1093/bioinformatics/btu326](https://doi.org/10.1093/bioinformatics/btu326)

## Install (1): Windows
Download and unzip the ready-to-use program:
* [util-snpsea](https://drive.google.com/file/d/1EMlk-hmK6mulFYIq7TYaOqZWyvRcP6MB/view?usp=sharing)

## Install (2): Linux

```bash
wget https://drive.google.com/file/d/1EMlk-hmK6mulFYIq7TYaOqZWyvRcP6MB/view?usp=sharing
mkdir snpsea
unzip util-snpsea.zip -d snpsea
```

## Prepare data and run

Prepare GWAS file `20.08-PHD3_1569.gwas` by following below format:

```
<CHR>  <POS>  <SNP>
chr1   10000  rs100
```

Edit bash file `20.08-PHD3.sh` and change proper name. For example:

```bash
#!/usr/bin/env bash

GWAS_INPUT="gwas/20.08-PHD3_1569.gwas"
OUT_DIR="out/20.08-PHD3"


options=(
    --snps              $GWAS_INPUT
    --gene-matrix       FANTOM2014.gct.gz
    --gene-intervals    NCBIgenes2013.bed.gz
    --snp-intervals     TGP2011.bed.gz
    --null-snps         Lango2010.txt.gz
    --out               "$OUT_DIR"-FANTOM
    --slop              10e3
    --threads           8
    --null-snpsets      0
    --min-observations  100
    --max-iterations    1e7
)

# Run SNPsea.
./bin/snpsea ${options[*]}

# Create a horizontal bar plot of condition p-values.
./bin/snpsea-barplot "$OUT_DIR"-FANTOM


options=(
    --snps              $GWAS_INPUT
    --gene-matrix       GeneAtlas2004.gct.gz
    --gene-intervals    NCBIgenes2013.bed.gz
    --snp-intervals     TGP2011.bed.gz
    --null-snps         Lango2010.txt.gz
    --out               "$OUT_DIR"-GA2004
    --slop              10e3
    --threads           8
    --null-snpsets      0
    --min-observations  100
    --max-iterations    1e7
)

# Run SNPsea.
./bin/snpsea ${options[*]}

# Create a horizontal bar plot of condition p-values.
./bin/snpsea-barplot "$OUT_DIR"-GA2004


options=(
    --snps              $GWAS_INPUT
    --gene-matrix       GTEx_v8_gene_median_tpm.gct.gz
    --gene-intervals    Ensemblgenes2020.bed.gz
    --snp-intervals     TGP2011.bed.gz
    --null-snps         Lango2010.txt.gz
    --out               "$OUT_DIR"-GTEx
    --slop              10e3
    --threads           8
    --null-snpsets      0
    --min-observations  100
    --max-iterations    1e7
)

# Run SNPsea.
./bin/snpsea ${options[*]}

# Create a horizontal bar plot of condition p-values.
./bin/snpsea-barplot "$OUT_DIR"-GTEx
```

Run SNPsea through Docker image

```CMD
docker run -v "C:\Users\kisud\OneDrive\Suh's Lab\Postgwas_v3:/data" kisudsoe/postgwas /bin/sh -c "cd /data/util-snpsea && bash ./20.08-PHD3.sh"
```

`ISSUE` GTEx "condition_pvalues.txt" file have error on last row `Whole` -> `Whole Blood`. Then Run snpsea-barplot:

```CMD
docker run -v "C:\Users\kisud\OneDrive\Suh's Lab\Postgwas_v3:/data" kisudsoe/postgwas /bin/sh -c "cd /data/util-snpsea && ./bin/snpsea-barplot out/20.08-PHD3-GTEx"
```

Change figure size for GTEx at `bin/snpsea-barplot`:

```CMD
width = float(20) # 10 (GA, FANTOM) -> 20 (gtex)
top = int(60)     # 20 (GA, FANTOM) -> 60 (gtex)
```

Run again:

```CMD
docker run -v "C:\Users\kisud\OneDrive\Suh's Lab\Postgwas_v3:/data" kisudsoe/postgwas /bin/sh -c "cd /data/util-snpsea && ./bin/snpsea-barplot out/20.08-PHD3-GTEx"
```

![SNPsea](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig5.%20SNPsea.png)


# LD block plot

LocusZoom, Ref: http://locuszoom.org/

GWAS Catalog, Ref: https://www.ebi.ac.uk/gwas/variants/rs75418188

UCSC browser hg18 - Hapmap project