# GTEx Aging Analysis

These are codes for GTEx aging analysis.



# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```



# Run gtex-exe.sh

Make working directory and go to that location.

```bash
cd /data/gtex_aging
mkdir workdir
cd workdir
```

Prepare input TSV file

* TSV file columns: `<...> <Ensgid> <...>`

Run gtex-exe.sh by `bash gtex-exe.sh`

```bash
## Set configurations here ##
OUTDIR=data/21.11-Di-Proteostasis
INPUT=$OUTDIR/input_3.tsv

## Do not change below codes ##
DBAGE=gtex_age_list_bonf_0.05.rds
AGEGENE=$OUTDIR/age_bonf0.05_ann.rds

printf '\n1. Searching age-correalted genes\n'
Rscript gtex-exe.r --age --gene $INPUT --dbage $DBAGE --out $OUTDIR
printf '\n2. Generate histogram plot\n'
Rscript gtex-exe.r --hist --geneage $AGEGENE --out $OUTDIR
printf '3. Generate heatmap plot\n'
Rscript gtex-exe.r --heat --geneage $AGEGENE --out $OUTDIR
printf 'done\n'


## Examples
# Rscript gtex-exe.r --help
# OUTDIR=21.09-CSAD
# Step 1: Rscript gtex-exe.r --age --gene $OUTDIR/input_5.tsv --dbage gtex_age_list_bonf_0.05.rds --out $OUTDIR
# Step 2: Rscript gtex-exe.r --hist --geneage $OUTDIR/age_bonf0.05_ann.rds --out $OUTDIR
# Step 3: Rscript gtex-exe.r --heat --geneage $OUTDIR/age_bonf0.05_ann.rds --out $OUTDIR
# Step 4-1: Rscript gtex-exe.r --viol --geneage $OUTDIR/age_bonf0.05_ann.rds --ensgid ENSG00000139631,ENSG00000131389,ENSG00000144644,ENSG00000167741,ENSG00000136881 --organrank 1 --out $OUTDIR
# Step 4-2: Rscript gtex-exe.r --viol --geneage $OUTDIR/age_bonf0.05_ann.rds --ensgid ENSG00000197299 --organrank 2 --out $OUTDIR
```


![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/venn_input_28_Age-correlated%20genes_Bonf0.05.png)
![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/hist_bonf0.05.png)
![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/beta_organ_bonf0.05_over_1.png)
![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/BIN1_Adipose_Visceral_(Omentum)_scatter.png)
![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/BIN1_Adipose_Visceral_(Omentum)_violin.png)