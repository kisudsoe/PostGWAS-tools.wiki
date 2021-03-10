# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Quick run

Copy `ann-analysis.sh` file in the image to your working directory.

```bash
cp /ann-analysis.sh /data
```

Edit the `ann-analysis.sh` file contents for your analysis.

* The input `BASE_BED` file has to be sorted by variant positions.
* `SH_FILE` = prefix "dist_" + subdir name of your `WORK_DIR` + ".sh"

For example:

```sh
WORK_DIR="data"
BASE_BED=$WORK_DIR"/input_bed/gwas_biomart_5892.bed"
SH_FILE="dist_data.sh"
ANN_PATH="db"

ROAD_FILE=$ANN_PATH"/roadmap_meta.tsv"
REG_DIR=$ANN_PATH"/regulome"
ENCODE_FILE=$ANN_PATH"/wgEncodeRegTfbsClusteredWithCellsV3.bed"
```

Run `ann-analysis.sh` file to get union lits:

`NOTE` Don't change your project folder path as '/data' part to other names.

```bash
bash /data/ann-analysis.sh"
```

From the generated log files `log_*.txt`, you can make a summary figure like this (Venn diagram and SNPsea results will generate at [[Analysis 2. Summary table]] and [[Analysis 3. Additional analysis]], respectively):

Summary diagram example 1:

![Summary](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig%203.%20New%20summary.png)

Summary diagram example 2:

![Summary2](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig%203-1.%20New%20summary%202.png)


Move to [[Analysis 2. Summary table]].


# (Optional) Run function step by step

Below this description is for step by step analysis.

* [[Suppl 1. Measuring distance by bedtools]]: Using `bedtools`, measuring the distance from query SNPs to the epigenomic annotations. Automatic generate bash script and run it
* [[Suppl 2. UCSC tags separation]]: Separating `ucsc_annot` into `cds`, `proximal promoter`, `whole gene tags`.
* [[Suppl 3. Roadmap merge and cell type]]: Annotating merged enhancers and cell type-specific enhancers by following meta-information, `db_gwas/roadmap_meta.tsv`
* [[Suppl 4. RegulomeDB]]: Annotating RoadmapDB ≥2b evidences to SNPs
* [[Suppl 5. lncRNASNP2]]: Annotating lncRNA to SNPs
* [[Suppl 6. GTEx eQTLs]]: Annotating tissue-specific eQTL gene association to SNPs
* [[Suppl 7. ENCODE Tfbs]]: Annotating TF binding motifs to SNPs
* [[Suppl 8. Roadmap enhancer union]]: Union the cell type-specific Roadmap enhancers as general
* [[Suppl 9. GTEx eQTLs union]]: Union the tissue type-specific eQTLs as general