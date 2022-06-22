# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```

Copy `run-analysis.sh` file in the image to your working directory.

```bash
cp /run-analysis.sh /data
```

Edit the `run-analysis.sh` file contents for your analysis.

* The input `BASE_BED` file has to be sorted by variant positions.
* `SH_FILE` = prefix "dist_" + subdir name of your `WORK_DIR` + ".sh"

For example:

```sh
WORK_DIR="/data"
BASE_BED=$WORK_DIR"/gwas_biomart_32712.bed"
SH_FILE=$WORK_DIR"/dist_data.sh"
GWAS_IN=$WORK_DIR"/gwas_biomart_5892_uq.tsv"
ANN_PATH="/data/db_gwas"

ROAD_FILE=$ANN_PATH"/roadmap_meta.tsv"
REG_DIR=$ANN_PATH"/regulome"
ENCODE_FILE=$ANN_PATH"/wgEncodeRegTfbsClusteredWithCellsV3.bed"
```

Run `run-analysis.sh` file to get union lits:

`NOTE` Don't change your project folder path as '/data' part to other names.

```bash
bash /data/run-analysis.sh
```

Results:

* `log-*.txt` files: Logging messages from the program with brief summary of each step.
* `genome_tsv/` folder: Containing intersect results with TSV format from the basic data.
* `summary_bed/` folder: Containing intersect results with BED format the basic data.
* `custom_tsv/` folder: Containing intersect results with TSV format from the Corces et al., 2020, Nott et al., 2020 data, and any additional data by the user.
* `roadmap_*/` folders: Containing intersect results with BED format from the Roadmap data by tissue/cell types.
* `encode_*/` folders: Containing intersect results with BED/TSV formats from the ENCODE data by cell types.
* `gtex_eqtl/` folder: Containing intersect results with BED format from the GTEx data by tissue types.



From the generated log files `log_*.txt`, you can make a summary figure like this (Venn diagram and SNPsea results will generate at [[Basic 2. Summary plots]] and [[Basic 3. Variant effect analysis]], respectively):

Summary diagram example 1:

![Summary](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig%202.%20Summary.png)

Move to [[basic 2. Summary plots]].


# (Optional 1) If you want to run the summary step again or independently,

Run `--summ` function with below options:

* `--base <A path of target file or folder>`: Base BED file path or their folder is required.
* `--out <path+prefix>`: Will generate below summary tables at path with prefix of file name.
* `--sub_dir  <TRUE/FALSE>`: Whether the 'summ' function gets file paths grouped by the subfolder, optional. [default: FALSE]
* `--ann_encd <genome_tsv/encode_tsbs.tsv>`: Will generate summary table (SNP-TF pairs) of ENCODE TFBS data.
* `--ann_near <genome_tsv/nearest_gene.tsv>`: Will generate summary table (SNP-nearest gene pairs) of ENSEMBL nearest genes.
* `--ann_gtex <genome_tsv/gtex_signif_#.tsv>`: Will generate summary table (eQTL-gene-tissue triplets) of GTEx eQTL data.
* `--ann_gwas <candidate_snps.tsv>`: Will generate GWAS summary table with all annotations that you input.

Summary function will generate multiple TSV files.

```bash
Rscript src/db_summ.r --summ \
    --base     data/summary_bed,data/gtex_eqtl \
    --out      data/genome_tsv/summ \
    --sub_dir  FALSE \
    --ann_gwas data/candidate_snps.tsv \
    --ann_encd data/genome_tsv/encode_tfbs.tsv \
    --ann_near data/genome_tsv/nearest_gene.tsv \
    --ann_gtex data/genome_tsv/gtex_signif_#.tsv
```

# (Optional 2) If you want to merge or intersect bed files,

Run `src/db_summ.r --uniset` function with below arguments:

* `--base <Paths>`: Two or more BED file paths with "," splitter.
* `--out  <Path+prefix>`: Out folder path for pivot table
* `--out_bed <Path+prefix>`: Out folder path for result BED file
* `--intersect <default:FALSE>`: for intersected result, you should set as `TRUE`.

```bash
Rscript src/db_summ.r --uniset \
    --base      data/summary_bed/roadmap_18-enh_prom_1284.bed,data/summary_bed/snp_encode_tfbs_367.bed \
    --out       data/test/enh_prom_tfbs \
    --out_bed   data/test/enh_prom_tfbs \
    --intersect TRUE
```

# (Optional 3) If you want to convert bedtools result TSV files to BED format,

Run `src/utils.r --tsv2bed` function with below arguments:

* `--tsv <Path>`: Directory with bedtools out TSV files
* `--out <Path>`: Out folder path

```bash
Rscript src/utils.r --tsv2bed \
    --tsv data/catlas_hg38 \
    --out data/catlas_hg38_bed
```


# (Optional 4) If you want to find gene symbols and names by Ensgids,

Run `src/db_summ.r --qry_ensgid` function with below arguments:

* `--ensgid <ensgids file path>`: A file including a single column of Ensgids without column name.
* `--out <out folder path>`: A path for out folder, required.

```bash
Rscript src/db_summ.r --qry_ensgid \
    --ensgid  data/ \
    --out     data/ensgid
```

# (Optional 5) If you want to use bedtools with target BED files in a folder,

Run `src/utils.r --bash_custom` function with below arguments:

* `--base <Path>`: A path for input BED file, required.
* `--bedtools <default: intersect>`: Choose bedtools function between `intersect/closest`, optional.
* `--ann <Path>`: db_gwas folder path
* `--out <Path>`: A path for out folder

```bash
Rscript src/utils.r --bash_custom \
    --base data/gwas_biomart_17472_hg38.bed.gz \
    --bedtools intersect \
    --ann db_gwas/catlas_bed_hg38 \
    --out data/data_Catlas_hg38

cat data/data_Catlas_hg38.sh | parallel
```

Summary of the result TSV files

```bash
Rscript src/db_summ.r --uniset \
	--base data/catlas_tsv \
	--out data/genome_tsv/catlas \
	--out_bed data/summary_bed/catlas \
	--intersect FALSE

Rscript src/db_summ.r --uniset \
	--base data/summary_bed/catlas_419.bed,data/summary_bed/enh_prom_tfbs_294.bed \
	--out datagenome_tsv/atac_enh_prom_tfbs \
	--out_bed data/summary_bed/atac_enh_prom_tfbs \
	--intersect TRUE

Rscript src/db_summ.r --uniset \
	--base data/summary_bed/catlas_419.bed,data/summary_bed/overlap-1_59.bed \
	--out data/genome_tsv/atac_overlap-1 \
	--out_bed data/summary_bed/atac_overlap-1 \
	--intersect TRUE

Rscript src/db_summ.r --uniset \
	--base data/summary_bed/catlas_419.bed,data/summary_bed/overlap-2_249.bed \
	--out data/genome_tsv/atac_overlap-2 \
	--out_bed data/summary_bed/atac_overlap-2 \
	--intersect TRUE
```

# (Optional 6) Run function step by step

Below this description is for step by step analysis.

* [[Suppl 1. Measuring distance by bedtools]]: Using `bedtools`, measuring the distance from query SNPs to the epigenomic annotations. Automatic generate bash script and run it
* [[Suppl 2. UCSC tags separation]]: Separating `ucsc_annot` into `cds`, `proximal promoter`, `whole gene tags`.
* [[Suppl 3. Roadmap merge and cell type]]: Annotating merged enhancers and cell type-specific enhancers by following meta-information, `db_gwas/roadmap_meta.tsv`
* [[Suppl 4. ENCODE Tfbs]]: Annotating TF binding motifs to SNPs
* [[Suppl 5. RegulomeDB]]: Annotating RoadmapDB ≥2b evidences to SNPs
* [[Suppl 6. lncRNASNP2]]: Annotating lncRNA to SNPs
* [[Suppl 7. GTEx eQTLs]]: Annotating tissue-specific eQTL gene association to SNPs