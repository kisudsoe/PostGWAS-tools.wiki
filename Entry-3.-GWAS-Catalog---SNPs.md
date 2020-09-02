# For example

GWAS Catalog download files:
1. EFO_0003917-premature_birth.tsv
2. EFO_0006917-spontaneous_preterm_birth.tsv
3. MONDO_0012511-preterm_premature_rupture_of_the_membranes.tsv

`Note` Remove spaces in the file name.


# Generating pivot tables

Generating summary tables for EFO_0003917.

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas ^
  Rscript postgwas-exe.r ^
  --gwas trait gene study ^
  --base /data/20.08-Preterm_birth/gwascatalog/EFO_0003917-premature_birth.tsv ^
  --out  /data/20.08-Preterm_birth/gwascatalog
```

Generating summary tables for EFO_0006917.

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas ^
  Rscript postgwas-exe.r ^
  --gwas trait gene study ^
  --base /data/20.08-Preterm_birth/gwascatalog/EFO_0006917-spontaneous_preterm_birth.tsv ^
  --out  /data/20.08-Preterm_birth/gwascatalog
```

Generating summary tables for MONDO_0012511.

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas ^
  Rscript postgwas-exe.r ^
  --gwas trait gene study ^
  --base /data/20.08-Preterm_birth/gwascatalog/MONDO_0012511-preterm_premature_rupture_of_the_membranes.tsv ^
  --out  /data/20.08-Preterm_birth/gwascatalog
```

# Prepare Seed SNPs BED (hg19) file

Prepare input txt file format including 'Rsid' Column:

`<...> <Rsid> <...>`

Run `--dbdown genebed` function to get coordinate of SNPs:

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas /bin/sh -c ^
  Rscript postgwas-exe.r ^
  --dbdown genebed ^
  --base   /data/20.08-Preterm_birth/input_snp_149.tsv ^
  --out    /data/20.08-Preterm_birth ^
  --hg     hg19
```
```
** Run function: db_download.r/gene_bed...ready
Read, ./data/20.08-Preterm_birth/input_snp_149.tsv = [1] 146   1
Search biomart for SNP coordinates:
Query SNPs            = [1] 146
Hg19 result table     = [1] 132   4
Cytoband annotation... 132.. done
Merged table          = [1] 132   5

Write TSV file: ./data/20.08-Preterm_birth/gwas_biomart_132.tsv
Write BED file: ./data/20.08-Preterm_birth/gwas_biomart_132.bed
Job done: 2020-08-12 17:09:03 for 47.9 sec
```


# Incorporate LD linked SNPs (R<sup>2</sup>>0.6)

1000 Genome project populations

| Population            | Subpopulations              |
| --------------------- | --------------------------- |
| AFR African           | YRI LWK GWD MSL ESN ASW ACB |
| AMR Ad Mixed American | MXL PUR CLM PEL             |
| EAS East Asian        | CHB JPT CHS CDX KHV         |
| EUR European          | CEU TSI FIN GBR IBS         |
| SAS South Asian       | GIH PJL BEB STU ITU         |

Select populations from 7 studies of 3 traits

1. **Hong X (28598419)**: African American
2. **Jilling T (29538362)**: African American, Hispanic Caucasian, European
3. **Liu X (31477735)**: European, Finnish
4. **Tiensuu H (31194736)**: Finnish
5. **Torgerson DG (30113228)**: European, African American, Hispanic
6. **Zhang G (28877031)**: European
7. **Zhang H (25599974)**: European, African American, Hispanic

Download from LDlink DB by calculating with AMR, EUR populations

```CMD
# To avoid invalid cross-device link error...
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas /bin/sh -c ^
  "Rscript postgwas-exe.r --ldlink down --base /data/20.08-Preterm_birth/gwas_biomart_132.tsv --out /ldlink --popul AMR EUR && mkdir /data/20.08-Preterm_birth/ldlink && mv /ldlink/* /data/20.08-Preterm_birth/ldlink"
```
```
** Run function ldlink_down... ready
Rsid query = 132..   error: rs10678727 is not a biallelic variant.,
error: rs201450565 is not in 1000G reference panel.,
error: rs2115040 is not a biallelic variant.,
error: rs35464758 is not a biallelic variant.,
error: rs201386833 is not in 1000G reference panel.,
error: rs72134357 is not a biallelic variant.,
done
Files are moved to target folder:     /ldlink
Job done: 2020-08-12 19:23:05 for 25.3 min
```

Filtering LD data by R2 >0.6

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas Rscript postgwas-exe.r ^
  --ldlink filter ^
  --base   /data/20.08-Preterm_birth/gwas_biomart_132.tsv ^
  --ldpath /data/20.08-Preterm_birth/ldlink ^
  --out    /data/20.08-Preterm_birth ^
  --r2     0.6
```
```
** Run function ldlink_filter...
Read download files... 132
Error in file(file, "rt") : cannot open the connection
In addition: Warning message:
In file(file, "rt") :
cannot open file '/data/20.08-Preterm_birth/ldlink/rs10678727.txt': No such file or directory
[ERROR] rs10678727
Error in file(file, "rt") : cannot open the connection
In addition: Warning message:
In file(file, "rt") :
cannot open file '/data/20.08-Preterm_birth/ldlink/rs201450565.txt': No such file or directory
...
Read LDlink results           = [1] 121041     12
 Filtering by "r2 > 0.6": [1] 2688   12
 [Message] No filter criteria for Dprime.
Filtered data dimension       = [1] 2688    3
Excluded no rsid elements     = [1] 20

Basic summary of LDlink results:
SNP Tier 1                    = 132
SNP Tier 2                    = 2481
SNP candidates                = 2613
SNP source annotation table   = [1] 2613    2

Add annotations:
Calculate LD block index... [1] 122

Search biomart for SNP coordinates:
Query SNPs            = [1] 2613
Hg19 result table     = [1] 2613    4
Hg38 result table     = [1] 2615    4
Cytoband annotation... 2628.. done
Merged table          = [1] 2628   11

Write file: /data/20.08-Preterm_birth/gwas_biomart_2613.tsv
```


# Prepare input BED file (hg19)

`NOTE` Before you run this function, you should fill the `NA` coordinates in hg19 columns as much as you can.

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas Rscript postgwas-exe.r ^
  --ldlink  bed ^
  --base    /data/20.08-Preterm_birth/gwas_biomart_ld_2613.tsv ^
  --out     /data/20.08-Preterm_birth
```
```
** Run function ldlink_bed...
Read, /data/20.08-Preterm_birth/gwas_biomart_ld_2613.tsv = [1] 2628   11
Write file:     /data/20.08-Preterm_birth/gwas_hg19_biomart_2616.bed
Write file:     /data/20.08-Preterm_birth/gwas_hg38_biomart_2615.bed
Job done: 2020-08-12 20:41:24 for 2.9 sec
```