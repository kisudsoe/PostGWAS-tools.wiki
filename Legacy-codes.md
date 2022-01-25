# Legacy description

# Analysis 1. Functional annotations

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
bash /data/ann-analysis.sh
```


# Analysis 2. Summary table


## Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

## Generating summary tables

Copy `summ-analysis.sh` file in the image to your working directory.

```bash
cp /summ-analysis.sh /data
```

Edit the `summ-analysis.sh` file for your analysis. For example:

* `ANN_GWAS` = Put file path achieved from [[Entry - SNP Rsid list]] step here
* `ANN_GTEX` = Put file path achieved from [[Analysis 1. Functional annotations]] step here

```bash
WORK_DIR="/data/20.08-PHD3"
ANN_GWAS=$WORK_DIR"/gwas_biomart_fill_1569.tsv"
ANN_GTEX=$WORK_DIR"/gtex_signif_1159.tsv"
```

Run `summ-analysis.sh` file:

```bash
bash /data/summ-analysis.sh
```

Check result and log file.

```
** Run function: db_venn.r/summ_ann... ready
58 Files/folders input.
1 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Adipose_Subcutaneous_974.bed
2 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Adipose_Visceral_Omentum_748.bed
3 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Adrenal_Gland_467.bed
4 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Artery_Aorta_709.bed
5 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Artery_Coronary_564.bed
6 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Artery_Tibial_856.bed
7 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Brain_Amygdala_50.bed
8 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Brain_Anterior_cingulate_cortex_BA24_334.bed
9 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Brain_Caudate_basal_ganglia_313.bed
10 /data/20.08-PHD3/gtex_eqtl/snp_gtex_Brain_Cerebellar_Hemisphere_566.bed
...
50 /data/20.08-PHD3/gtex_eqtl/snp_union_gtex_eqtl_1159.bed
51 /data/20.08-PHD3/summary/snp_encode_tfbs_195.bed
52 /data/20.08-PHD3/summary/snp_lncrnasnp_45.bed
53 /data/20.08-PHD3/summary/snp_regulome2b_51.bed
54 /data/20.08-PHD3/summary/snp_roadmap_enh_merge_245.bed
55 /data/20.08-PHD3/summary/snp_ucsc_cds_25.bed
56 /data/20.08-PHD3/summary/snp_ucsc_proximalPromoter_200.bed
57 /data/20.08-PHD3/summary/snp_ucsc_wholeGene_1211.bed
58 /data/20.08-PHD3/summary/snp_union_roadmap_over_245.bed
Total 58 file(s) is/are input.

** Run function: db_venn.r/venn_bed...
Read 58 files

[Message] Can't plot Venn diagram for more than 5 sets.


[Message] Can't plot Euler plot.
** Back to function: db_venn.r/summ...
Returned union list dim = [1] 1506   62
[PASS] uni_save = FALSE

ENCODE dim = [1] 2574   13
Merge dim = [1] 1192   61
Extract snp-tfbs pair = [1] 195   2
Write a TSV file: /data/20.08-PHD3/summary_encode.tsv

Nearest gene dim = [1] 1747    9
Search biomaRt... 77.. parsing.. 69.. done
Sub-merge = [1] 1747    5
Extract snp-gene pair = [1] 1569    2
Merge dim = [1] 1747   63
Write a TSV file: /data/20.08-PHD3/summary_nearest.tsv

GTEx dim = [1] 43236     7
Search biomaRt... 60.. parsing.. 59.. done
Merge dim = [1] 43236    67
Extract snp-eGene pair = [1] 1159    2
Write a TSV file: /data/20.08-PHD3/summary_gtex.tsv

GWAS dim = [1] 1569    8
Merge dim = [1] 1569   69
Write a TSV file: /data/20.08-PHD3/summary_gwas.tsv

Job done: 2020-08-21 02:35:36 for 26.6 sec
```

From the result `summary_gwas.tsv` file, you can make a heatmap plot.
