This is a description for downloading DB data names as `db_gwas`.

# Roadmap Epigenome

Downloading the [127 cell type](https://github.com/mdozmorov/genomerunner_web/wiki/Roadmap-cell-types)-specific Roadmap **ChmmModels** BED files (**hg19**) to designated out folder. This process takes about ~35 min depending on your internet speed.

```CMD
# Downloading roadmap data takes ~35 min
Rscript postgwas-exe.r ^
  --dbdown roadmap ^
  --out db_gwas/roadmap
```
```
** Run function: db_download.r/roadmap_down...
Directory generated: db_gwas/roadmap
trying URL 'https://egg2.wustl.edu/roadmap/data/byFileType/chromhmmSegmentations/ChmmModels/imputed12marks/jointModel/final/E001_25_imputed12marks_dense.bed.gz'
Content type 'application/x-gzip' length 8930181 bytes (8.5 MB)
downloaded 8.5 MB

...

db_gwas/roadmap/E129_25_imputed12marks_dense.bed.gz
Convert: db_gwas/roadmap/E129_25_imputed12marks_dense.bed

File write: db_gwas/roadmap/E129_25_imputed12marks_dense.bed.rds
Job done: 2020-02-27 16:46:38 for 34.3 min
```


# ENCODE Tfbs

Downloading `wgEncodeRegTfbsClusteredV3.bed.gz` file (81 MB) which is regulatory transcription factor binding site (Reg-TFBS) cluster data from ENCODE.

```CMD
Rscript postgwas-exe.r ^
  --dbdown encode ^
  --out db_gwas/encode
```
```
** Run function: db_download.r/encode_down...
Directory generated: db_gwas/encode
trying URL 'http://hgdownload.cse.ucsc.edu/goldenpath/hg19/encodeDCC/wgEncodeRegTfbsClustered/wgEncodeRegTfbsClusteredV3.bed.gz'
Content type 'application/x-gzip' length 84986946 bytes (81.0 MB)
downloaded 81.0 MB

db_gwas/encode/wgEncodeRegTfbsClusteredV3.bed.gz
Job done: 2020-02-27 17:01:53 for 9.2 sec
```


# RegulomeDB

Downloading category scores for SNPs by evidences such as eQTL, TF binding, matched TF motif, matched DNase Footprint, and DNase peak from the RegulomeDB. Default filtering criteria is **score ≥2b**.

Downloading files:

* `RegulomeDB.dbSNP132.Category1.txt.gz` (2 MB)
* `RegulomeDB.dbSNP132.Category2.txt.gz` (39.3 MB)
* (optional) total dataset `RegulomeDB.dbSNP141.txt.gz` (2.8 GB)

```CMD
Rscript postgwas-exe.r ^
  --dbdown regulome ^
  --out db_gwas/regulome
```
```
** Run function: db_download.r/regulome_down...
Directory exists: db_gwas/regulome
Download RegulomeDB data

trying URL 'http://legacy.regulomedb.org/downloads/RegulomeDB.dbSNP132.Category1.txt.gz'
Content type 'application/gzip' length 2096454 bytes (2.0 MB)
downloaded 2.0 MB

[1] 39432     5
File write: db_gwas/regulome/dbSNP132.Category1.txt.gz.rds
trying URL 'http://legacy.regulomedb.org/downloads/RegulomeDB.dbSNP132.Category2.txt.gz'
Content type 'application/gzip' length 41253483 bytes (39.3 MB)
downloaded 39.3 MB

[1] 407796      5
File write: db_gwas/regulome/dbSNP132.Category2.txt.gz.rds
Job done: 2020-02-27 17:07:17 for 34.7 sec
```


# Gtex

GTEx v8 includes 17,382 samples of 54 tissues from 948 donors. See [README_eQTL_v8.txt](https://storage.googleapis.com/gtex_analysis_v8/single_tissue_qtl_data/README_eQTL_v8.txt) for description of GTEx file format.

```CMD
# Converting gtex data takes ~1 hr
Rscript postgwas-exe.r ^
  --dbdown gtex ^
  --out db_gwas/gtex
```
```
** Run function: db_download.r/gtex_down...
Directory exists: db_gwas/gtex
Download GTEx data

db_gwas/gtex/GTEx_Analysis_v8_eQTL.tar
 File write: db_gwas/gtex/gtex_files.txt
db_gwas/gtex/GTEx_Analysis_2017-06-05_v8_lookup_table.txt.gz

Loading GTEx BED files
File reading...
(1/49) Adipose_Subcutaneous
(2/49) Adipose_Visceral_Omentum
...
(48/49) Vagina
(49/49) Whole_Blood
gte_df.pval_nominal
Min.   :0.000e+00
1st Qu.:0.000e+00
Median :3.168e-07
Mean   :2.399e-05
3rd Qu.:1.633e-05
Max.   :1.759e-03
GTEx table, rows= 71478479 cols= 13
BED file read complete. Job process: 13.9 min
Loading annotation file
Annotation file read complete. Job process: 51 min
Annotation file, rows= 46569704 cols= 8
GTEx annotation, rows= 71478479 cols= 9
Saving a compiled RDS file..  db_gwas/gtex/Gtex_Analysis_v8_eQTL_rsid.rds
Job done: 2020-02-27 19:07:32 for 52.9 min
```


# lncRNASNP2

In lncRNASNP2, 141,353 human lncRNAs and 10,205,295 SNPs were archived.

```CMD
Rscript postgwas-exe.r ^
  --dbdown lncrna ^
  --out db_gwas/lncrna
```
```
** Run function: db_download.r/regulome_down...
Directory exists: db_gwas/lncrna
trying URL 'http://bioinfo.life.hust.edu.cn/static/lncRNASNP2/downloads/snps_mod.txt'
Content type 'text/plain; charset=GBK' length 477785336 bytes (455.7 MB)
downloaded 455.7 MB

trying URL 'http://bioinfo.life.hust.edu.cn/static/lncRNASNP2/downloads/lncrnas.txt'
Content type 'text/plain; charset=GBK' length 7005411 bytes (6.7 MB)
downloaded 6.7 MB

trying URL 'http://bioinfo.life.hust.edu.cn/static/lncRNASNP2/downloads/lncRNA_associated_disease_experiment.txt'
Content type 'text/plain; charset=GBK' length 31542 bytes (30 KB)
downloaded 30 KB

[1] 10205295        3
File write: db_gwas/lncrna/lncRNASNP2_snplist.txt.rds
[1] 141271      4
File write: db_gwas/lncrna/lncrnas.txt.rds
[1] 753   3
File write: db_gwas/lncrna/lncrna-diseases_experiment.txt.rds
Job done: 2020-02-27 21:10:59 for 3.2 min
```


# Ensembl Genes

Downloading Ensembl gene coordinates through biomaRt (hg19)

```CMD
Rscript postgwas-exe.r ^
  --dbdown gene ^
  --out db_gwas ^
  --hg hg19
```
```
** Run function: db_download.r/biomart_gene...
BiomaRt table, dim    = [1] 63677     5
File write: db_gwas/ensembl_gene_ann_hg19.tsv

Filtered table, dim   = [1] 57736     5
File write: db_gwas/ensembl_gene_hg19.bed

Job done: 2020-02-28 00:38:13 for 6 sec
```


# Gene from UCSC table browser

Go to UCSC browser hompage https://genome.ucsc.edu

## Coding exons - hg38

For downloading hg38 coding exons,

1. Go to **Table Browser** page
   * assembly: **hg38**
   * group: Genes and Genes Predictions
   * track: **GENCODE v32**
   * table: knownGene
   * output format: BED - browser extensible data
2. Then click the "**get output**" button. In the new page,
   * visibility= hide
   * Create one BED record per: **Coding Exons**
3. Then download the file by click the "**get BED**" button.
   * Set the file name as `db_gwas/ucsc_tbBrowser_Gencode_v32_CDS_hg38.bed`.

## Coding exons - hg19

For downloading hg19 coding exons:

1. Go to **Table Browser** page
   * assembly: **Feb. 2009 (GRCh37/hg19)**
   * group: Genes and Genes Predictions
   * track: **Ensembl Genes**
   * table: ensGene
   * output format: BED - browser extensible data
2. Then click the "**get output**" button. In the new page,
   * visibility= hide
   * Create one BED record per: **Coding Exons**
3. Then download the file by click the "**get BED**" button.
   * Set the file name as `db_gwas/ucsc_tbBrowser_ensGene_CDS_hg19.bed`.

## Promoter regions - hg19

For downloading hg19 2K proximal promoter regions:

1. Go to **Table Browser** page
   * assembly: **Feb. 2009 (GRCh37/hg19)**
   * group: Genes and Genes Predictions
   * track: **Ensembl Genes**
   * table: ensGene
   * output format: BED - browser extensible data
2. Then click the "**get output**" button. In the new page,
   * visibility= hide
   * Create one BED record per: **Upstream by 2000 bases**
3. Then download the file by click the "**get BED**" button.
   * Set the file name as `db_gwas/ucsc_tbBrowser_ensGene_Up2K_hg19.bed`

## Gene body - hg19

For downloading hg19 gene body regions:

1. Go to **Table Browser** page
   * assembly: **Feb. 2009 (GRCh37/hg19)**
   * group: Genes and Gene Predictions
   * track: **Ensembl Genes**
   * table: ensGene
   * output format: BED - browser extensible data
2. Then click the "**get output**" button. In the new page,
   * visibility= hide
   * Create one BED record per: **Whole Gene**
3. Then download the file by click the "**get BED**" button.
   * Set the file name as `db_gwas/ucsc_tbBrowser_ensGene_wholeGene_hg19.bed`