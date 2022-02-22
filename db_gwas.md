This is a description of `db_gwas` data.

# Roadmap Epigenome

The [RoadMAP project](https://egg2.wustl.edu/roadmap/web_portal/imputed.html) provides epigenome annotations such as [12-mark/127-reference epigenome/25-state Imputation Based Chromatin State Model](https://egg2.wustl.edu/roadmap/data/byFileType/chromhmmSegmentations/ChmmModels/imputed12marks/jointModel/final/) by using ChromHMM algorithm (Ernst and Kellis, 2012, Nature Methods, pmid 22373907).

## Download data

Downloading the [127 cell type](https://github.com/mdozmorov/genomerunner_web/wiki/Roadmap-cell-types)-specific Roadmap **ChmmModels** BED files (**hg19**) to designated out folder. This process takes about ~35 min depending on your internet speed.

```bash
cp /git/PostGWAS-tools/src/db_download.r /src/
# Downloading roadmap data takes ~35 min
Rscript postgwas-exe.r \
  --dbdown roadmap \
  --type 15-state \
  --out /data/\(common\)_Postgwas_v3/db_gwas/roadmap_15_bed
```

```text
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

## Filter enhancer data

Filtering the Roadmap data by "Enhancers" (e.g., 13_EnhA1, 14_EnhA2, 15_EnhAF, 16_EnhW1, 17_EnhW2, 18_EnhAc). This process might take ~3 min.

The roadmap annotation code information is [here](https://egg2.wustl.edu/roadmap/web_portal/imputed.html).

```bash
Rscript postgwas-exe.r \
  --dbfilt roadmap \
  --base db_gwas/roadmap \
  --out db_gwas \
  --enh TRUE
```

```
** Run function: db_filter.r/roadmap_filt...
Reading files..
 10/129 being processed.
 ...
Error in gzfile(file, "rb") : cannot open the connection
In addition: Warning messages:
1: package 'plyr' was built under R version 3.6.2
2: package 'data.table' was built under R version 3.6.2
3: package 'numbers' was built under R version 3.6.2
4: In gzfile(file, "rb") :
cannot open compressed file 'db_gwas/roadmap/E060_25_imputed12marks_dense.bed.rds', probable reason 'No such file or directory'
db_gwas/roadmap/E060_25_imputed12marks_dense.bed.rds - file not found.
Error in gzfile(file, "rb") : cannot open the connection
In addition: Warning message:
In gzfile(file, "rb") :
cannot open compressed file 'db_gwas/roadmap/E064_25_imputed12marks_dense.bed.rds', probable reason 'No such file or directory'
db_gwas/roadmap/E064_25_imputed12marks_dense.bed.rds - file not found.
...
120/129 being processed.
Finished reading and filtering 129 files.

Write file: db_gwas/roadmap_enh.bed
Job done: 2020-02-27 23:57:08 for 2.5 min
```

## Enhancer total

```bash
Rscript postgwas-exe.r \
  --dbfilt	 roadmap \
  --base	 db_gwas/roadmap \
  --out		 db_gwas
```

```
** Run function: db_filter.r/roadmap_filt...
Reading files..
 10/129 being processed.
 20/129 being processed.
 30/129 being processed.
 40/129 being processed.
 50/129 being processed.
Error in gzfile(file, "rb") : cannot open the connection
In addition: Warning message:
In gzfile(file, "rb") :
cannot open compressed file 'db_gwas/roadmap/E060_25_imputed12marks_dense.bed.rds', probable reason 'No such file or directory'
db_gwas/roadmap/E060_25_imputed12marks_dense.bed.rds - file not found.
 60/129 being processed.
Error in gzfile(file, "rb") : cannot open the connection
In addition: Warning message:
In gzfile(file, "rb") :
cannot open compressed file 'db_gwas/roadmap/E064_25_imputed12marks_dense.bed.rds', probable reason 'No such file or directory'
db_gwas/roadmap/E064_25_imputed12marks_dense.bed.rds - file not found.
 70/129 being processed.
 80/129 being processed.
 90/129 being processed.
 100/129 being processed.
 110/129 being processed.
 120/129 being processed.
Finished reading and filtering 129 files.

Write file: db_gwas/roadmap_enh.bed
Job done: 2020-04-11 19:17:57 for 6 min
```

## Enhancer in each cell type

```bash
Rscript postgwas-exe.r \
  --dbfilt roadmap \
  --base db_gwas/roadmap \
  --out  db_gwas/roadmap_enh \
  --enh  TRUE \
  --sep  TRUE
```

```
** Run function: db_filter.r/roadmap_filt...
Directory generated: db_gwas/roadmap_enh
Reading files..
 10/129 being processed.
 ...
Error in gzfile(file, "rb") : cannot open the connection
In addition: Warning message:
In gzfile(file, "rb") :
cannot open compressed file 'db_gwas/roadmap/E060_25_imputed12marks_dense.bed.rds', probable reason 'No such file or directory'
db_gwas/roadmap/E060_25_imputed12marks_dense.bed.rds - file not found.
Error in gzfile(file, "rb") : cannot open the connection
In addition: Warning message:
In gzfile(file, "rb") :
cannot open compressed file 'db_gwas/roadmap/E064_25_imputed12marks_dense.bed.rds', probable reason 'No such file or directory'
db_gwas/roadmap/E064_25_imputed12marks_dense.bed.rds - file not found.
 ...
 120/129 being processed.
Finished processing 129 files.

Job done: 2020-03-03 22:04:51 for 3.1 min
```



# ENCODE Tfbs

The ENCODE ChIP-seq for regulatory transcription factor binding site (Reg-TFBS) cluster data can be downloaded with `wgEncodeRegTfbsClusteredWithCellsV3.bed` file from [UCSC FTP](http://hgdownload.cse.ucsc.edu/goldenpath/hg19/encodeDCC/wgEncodeRegTfbsClustered/) (68 MB) or [bioconductor data ("wgEncodeTfbsV3")](https://www.bioconductor.org/packages/devel/bioc/vignettes/ChIPpeakAnno/inst/doc/ChIPpeakAnno.html).

Downloading `wgEncodeRegTfbsClusteredWithCellsV3.bed.gz` file (50 MB) which is regulatory transcription factor binding site (Reg-TFBS) cluster data measuring ChIP-seq of 161 TFs by ENCODE project.

```bash
Rscript src/enrich.r --split_tfbs \
    --tfbs db/wgEncodeRegTfbsClusteredWithCellsV3.bed \
    --type bed \
    --out db/tfbs_cell
```

```
** Run function: db_download.r/encode_down...
  Directory generated: db_gwas/encode
trying URL 'http://hgdownload.cse.ucsc.edu/goldenpath/hg19/encodeDCC/wgEncodeRegTfbsClustered/wgEncodeRegTfbsClusteredWithCellsV3.bed.gz'
Content type 'application/x-gzip' length 52552678 bytes (50.1 MB)
==================================================
downloaded 50.1 MB

db_gwas/encode/wgEncodeRegTfbsClusteredWithCellsV3.bed.gz
Job done: 2021-02-05 17:20:46 for 7.4 sec
```

## Split ENCODE BED files by cells

To prepare a dataset for enrichment analysis, the downloaded ENCODE TFBS BED file is needed to be splited.

```bash
Rscript src/enrich.r --splittfbs \
    --tfbs db_gwas/wgEncodeRegTfbsClusteredWithCellsV3.bed \
    --out db_gwas/encode_bed
```

```
** Run split_tfbs function in enrich.r **

* ENCODE TFBS table = [1] 4380443       6
* 91 unique cell types are found.

1 A549: 380569 regions, filtering [..........] row = 380569, TFs = 24. Save: db/tfbs_cell/A549.bed; Job process: 2.7 min
2 AG04449:      49378 regions, filtering [..........] row = 49378, TFs = 1. Save: db/tfbs_cell/AG04449.bed; Job process: 23.2 sec
...
90 WERI-Rb-1:   49892 regions, filtering [..........] row = 49892, TFs = 1. Save: db/tfbs_cell/WERI-Rb-1.bed; Job process: 30.4 sec
91 WI-38:       31216 regions, filtering [..........] row = 31216, TFs = 1. Save: db/tfbs_cell/WI-38.bed; Job process: 20.9 sec
```



# RegulomeDB

## Download data

The [RegulomeDB](https://www.regulomedb.org/regulome-search) provides [category scores](https://www.regulomedb.org/regulome-help/) for SNPs by evidence

Downloading category scores for SNPs by evidence such as eQTL, TF binding, matched TF motif, matched DNase Footprint, and DNase peak from the RegulomeDB. The default filtering criteria is **score ≥2b**.

Downloading files:

* `RegulomeDB.dbSNP132.Category1.txt.gz` (2 MB)
* `RegulomeDB.dbSNP132.Category2.txt.gz` (39.3 MB)
* (optional) total dataset `RegulomeDB.dbSNP141.txt.gz` (2.8 GB)

```bash
Rscript postgwas-exe.r \
  --dbdown regulome \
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



# Gtex eQTLs

The [Genotype-Tissue Expression (GTEx)](https://gtexportal.org/home/) project is a public resource to study tissue-specific gene expression and its regulation by eQTLs.

## Download data

GTEx v8 includes 17,382 samples of 54 tissues from 948 donors. See [README_eQTL_v8.txt](https://storage.googleapis.com/gtex_analysis_v8/single_tissue_qtl_data/README_eQTL_v8.txt) for a description of GTEx file format. [GTEx download homepage link](https://gtexportal.org/home/datasets)

```bash
# Converting gtex data takes ~1 hr
Rscript postgwas-exe.r \
  --dbdown gtex \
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

## Filter data by p-value <5e-8

[Nominal p-values](https://gtexportal.org/home/documentationPage) from GTEx data were generated for each variant-gene pair by testing the alternative hypothesis that the slope of a linear regression model between genotype and expression deviates from 0.

```bash
Rscript postgwas-exe.r \
  --dbfilt gtex \
  --base db_gwas/gtex/Gtex_Analysis_v8_eQTL_rsid.rds \
  --out db_gwas \
  --pval 5e-8
```

```
** Run function: db_filter.r/gtex_filt...
P-value threshold     = [1] 5e-08
GTEx data, dim        = [1] 71478479        9
gtex_sig.pval_nominal
Min.   :0.000e+00
1st Qu.:0.000e+00
Median :8.100e-13
Mean   :3.518e-09
3rd Qu.:9.148e-10
Max.   :5.000e-08
GTEx <5e-08, dim      =[1] 30613850        9
Write file: db_gwas/gtex_signif_5e-08.rds
Job done: 2020-02-28 00:15:35 for 2.9 min
```

## Convert rds to SQL db file

Tutorial, Ref: https://www.datacamp.com/community/tutorials/sqlite-in-r

Below code is contained at `src/snippet-sqlite.r`.

```R
library(dplyr)
library(RSQLite)

f_rds = 'db_gwas/gtex_signif_5e-08_Ensgid_dt.rds'
f_db = 'db_gwas/db_gwas.db'

# Read gtex file
gtex = readRDS(f_rds) %>% as.data.frame
dim(gtex) %>% print

# Generate gtex.db file
conn = dbConnect(SQLite(),f_db)
dbWriteTable(conn,"gtex",gtex)

# Check db list
dbListTables(conn)
dbGetQuery(conn, "SELECT * FROM gtex LIMIT 10")

# Close the database connection
dbDisconnect(conn)
```



## Convert pre-METAL format for locuszoom

Prepare SQLite file, gtex_eqtl_metal.db for locusZoom plot generation.

```R
library(dplyr)
library(RSQLite)

workdir = '/skim/postgwas/GTEx_Analysis_v8_eQTL'
f_rds = paste0(workdir,'/Gtex_Analysis_v8_eQTL_rsid.rds')
f_db  = paste0(workdir,'/gtex_eqtl_metal.db')

# Read original gtex RDS file
gtex = readRDS(f_rds) %>% as.data.frame

# Make slim for METAL format
gtex$ensgid = lapply(gtex$gene_id %>% as.character, function(x) { strsplit(x,'[.]')[[1]][1] }) %>% unlist
gtex_metal = gtex[,c(9,10,3,6)] %>% unique
colnames(gtex_metal) = c("MarkerName","Ensgid","P-value","Tissue")

# Generate SQLite db
conn = dbConnect(SQLite(), f_db)
dbWriteTable(conn, "eqtl", gtex_metal)

# Check db list
dbListTables(conn)
dbGetQuery(conn, "SELECT * FROM eqtl LIMIT 10")

dbDisconnect(conn)
```





# GTEx Transcirpt TPM by tissue

## Download data

Downloaded from https://gtexportal.org/home/datasets: Median gene-level TPM by tissue. Median expression was calculated from the file GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_tpm.gct.gz.

* [GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct.gz](https://storage.googleapis.com/gtex_analysis_v8/rna_seq_data/GTEx_Analysis_2017-06-05_v8_RNASeQCv1.1.9_gene_median_tpm.gct.gz) (6.7 MB)
* Changed the file name to `gene_tpm/GTEx_v8_gene_median_tpm.gct.gz`

## Prepare Ensgid and tissue names

Remove version number from the Ensgid

```R
library(dplyr)
gtex = read.delim('GTEx_v8_gene_median_tpm.gct.gz',skip=2)

# Remover version numbers
ensgid = lapply(gtex$Name, function(x) { strsplit(x,'[.]')[[1]][1] }) %>% unlist
gtex$Name = ensgid

# Cleaning tissue names
tissues = colnames(gtex)
tissues = gsub('\\.\\.\\.'," - ",tissues)
tissues = gsub('\\.\\.'," (",tissues)
tissues = gsub('\\.$',")",tissues)
tissues = gsub('\\.'," ",tissues)
colnames(gtex) = tissues

# Save as tsv file
write.table(gtex,'GTEx_v8_gene_median_tpm.tsv',sep='\t',row.names=F,quote=F)
```

Save the result file as `gene_tpm/GTEx_v8_gene_median_tpm.tsv.gz`



# DICE Gene Expression Mean TPM by cell types

## Download data

Downloaded from https://dice-database.org/downloads#expression_download: RNA expression data for each cell type reported as transcripts per million (TPM). Each row contains the expression value for the gene indicated in column A, and starting in column D are individual replicates from different donors. Replicates from the same donor are not necessarily in the same column.

* [All cell types (Mean TPM)](https://dice-database.org/download/mean_tpm_merged.csv) (10.5 MB)
* Changed the file name to `DICE_mean_tpm_merged.csv.gz`

## Add gene symbols

```R
library(dplyr)
dice = read.csv('DICE_mean_tpm_merged.csv.gz')
colnames(dice)[1] = 'Ensgid'
ensg_bed = read.delim('../ensembl_gene_hg19.bed.gz',header=F)
colnames(ensg_bed) = c('Chr','Start','End','Name')

# Split the Name by '//'
ensgid_li = lapply(ensg_bed$Name, function(x) {
    x1 = strsplit(x, '//')[[1]]
    data.frame(Ensgid=x1[1], Symbol=x1[2])
})
ensgid_df = data.table::rbindlist(ensgid_li)

# Merge the symbol to DICE TPM table by Ensgid
dice_merge = merge(ensgid_df,dice, by='Ensgid', all.y=T)

# Cleaning tissue names
colnames(dice_merge) = c("Ensgid","Symbol","T cell, CD4, naive [activated]","NK cell, CD56dim CD16+","T cell, CD4, TFH","T cell, CD4, memory TREG","T cell, CD4, TH1/17","B cell, naive","T cell, CD4, TH2","T cell, CD4, TH1","T cell, CD4, naive","T cell, CD4, TH17","Monocyte, classical","Monocyte, non-classical","T cell, CD4, naive TREG","T cell, CD8, naive","T cell, CD8, naive [activated]")

# Save as tsv file
write.table(dice_merge,'DICE_mean_tpm_merged.tsv',sep='\t',row.names=F,quote=F)
```

Save the result file as `gene_tpm/DICE_mean_tpm_merged.tsv.gz`



# lncRNASNP2

## Download and Convert as RDS files

Human SNPs located in long non-coding RNAs (lncRNAs) are archived in [lncRNASNP2 database](http://bioinfo.life.hust.edu.cn/lncRNASNP#!/). In lncRNASNP2, 141,353 human lncRNAs and 10,205,295 SNPs were archived. You can download these data at the [download page](http://bioinfo.life.hust.edu.cn/lncRNASNP#!/download):

* `lncRNASNP2_snplist.txt.gz` - **SNP list** includes the list of human SNPs in lncRNASNP database.
* `lncrnas.txt.gz` - **lncRNA list** includes the list of human lncRNAs in lncRNASNP database.
* `lncrna-diseases_experiment.txt.gz` - **Experimental validated lncRNA-associated diseases** includes all experiment validated lncRNA-associated diseases.

```bash
Rscript postgwas-exe.r \
  --dbdown lncrna \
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

## Merge data and save as SQL `db_gwas.db` file

```R
library(dplyr)
library(RSQLite)

#f_rds   = 'db_gwas/gtex_signif_5e-08_Ensgid_dt.rds'

slnc_path = '/data/db_gwas/lncrna/lncRNASNP2_snplist.txt.rds'
ann_path  = '/data/db_gwas/lncrna/lncrnas.txt.rds'
dis_path  = '/data/db_gwas/lncrna/lncrna-diseases_experiment.txt.rds'
f_db    = '/data/db_gwas/db_gwas.db'
db_name = 'lncrna'

# Read rds files
#gtex = readRDS(f_rds) %>% as.data.frame
#dim(gtex) %>% print
paste0('  Read: ',slnc_path) %>% cat
snplnc = readRDS(slnc_path)
paste0(' = ') %>% cat; dim(snplnc) %>% print

paste0('  Read: ',ann_path) %>% cat
ann = readRDS(ann_path)
colnames(ann)[1] = 'lncRNA'
paste0(' = ') %>% cat; dim(ann) %>% print

paste0('  Read: ',dis_path) %>% cat
dis = readRDS(dis_path)
paste0(' = ') %>% cat; dim(dis) %>% print

snp_lnc_ann = merge(snplnc,ann,by='lncRNA') %>% unique
data_in = merge(snp_lnc_ann,dis,by='lncRNA',all.x=T) %>% unique


# Generate gtex.db file
conn = dbConnect(RSQLite::SQLite(),f_db)
dbWriteTable(conn, db_name, data_in)

# Check db list and data
dbListTables(conn) %>% print
my_query = paste0('SELECT * FROM ',db_name,' LIMIT 10')
dbGetQuery(conn, my_query) %>% print

# Close the database connection
dbDisconnect(conn)
```



# Ensembl Genes

Downloading Ensembl gene coordinates through biomaRt (hg19)

```bash
Rscript postgwas-exe.r \
  --dbdown gene \
  --out db_gwas \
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

## Filtering UCSC annotations

Compiling promoter/gene/cds regions

```bash
Rscript postgwas-exe.r \
  --dbfilt ucsc \
  --base db_gwas/ucsc_tbBrowser_ensGene_CDS_hg19.bed db_gwas/ucsc_tbBrowser_ensGene_wholeGene_hg19.bed db_gwas/ucsc_tbBrowser_ensGene_Up2K_hg19.bed \
  --out db_gwas
```

```text
** Run function: db_filter.r/lncrna_overlap... ready
Read CDS file, dim            = [1] 753667      6
Read Gene file, dim           = [1] 204940     12
Read Promoter file, dim       = [1] 204940      6

Generate tags... 1.. 2.. 3.. done
Compile the three UCSC data... [1] 1163547       4
Write a BED file: db_gwas/ucsc_annot.bed
Job done: 2020-03-19 21:23:11 for 1.2 min
```



# ENCODE - Candidate cis-Regulatory Elements (cCREs)

The Registry contains 1,063,878 human cCREs in GRCh38 (see details at https://screen.wenglab.org/).

* Moore, Jill E., et al. "Expanded encyclopaedias of DNA elements in the human and mouse genomes." *Nature* 583.7818 (2020): 699-710. Doi: [10.1038/s41586-020-2493-4](https://doi.org/10.1038/s41586-020-2493-4)

Registry of cCREs V3 was downloaded from https://api.wenglab.org/screen_v13/fdownloads/V3/GRCh38-cCREs.bed

* All human cCREs are 1,063,878 from 1,518 cell types (BED format).
* Among the columns: <chr> <start> <end> <rDHS_accession> <cCRE_accession> <group>
  * Remain the columns: <chr> <start> <end> <group>
  * By using awk function: `zcat encode-cCREs_hg38.bed.gz | awk '{print $1"\t"$2"\t"$3"\t"$6}' > encode-cCREs_hg38.bed`
* LiftOver (https://genome.ucsc.edu/cgi-bin/hgLiftOver); the data was converted to hg19.
* Set the file name as `encode-cCREs_hg19lift.bed.gz`
