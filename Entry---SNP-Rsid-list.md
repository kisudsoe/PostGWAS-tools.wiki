# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```

You can start analysis from either "option 1" or "option 2".

# (Option 1) Prepare Seed SNPs BED (hg19) file from Rsid list

This step requires dbSNP151 database file. Please put this file at working directory. [[dbsnp151_hg19.db downloaded (13.2 GB, decompressed 37.8 GB)](https://seungsoo.s3.amazonaws.com/Public/dbsnp151_hg19.db.zip)]

From the downloaded GWAS Catalog data or your own interested SNPs, prepare input txt file format including `<Rsid>` at a first column:

```bash
DBDIR=data/db_gwas
WORKDIR=data/<work directory>
NAMEIN=data/<input txt file name>

# Set configurations
RSID=$WORKDIR/$NAMEIN.tsv
RSTMP=$WORKDIR/$NAMEIN.tmp
BEDOUT=$WORKDIR/$NAMEIN.bed

# Extract Rsids
cut -f1 $RSID > $RSTMP

# Extract Coordinates
sqlite3 $DBDIR/dbsnp151.db -cmd \
	"pragma auto_vacuum = 1;" \
	".mode tabs" \
	".import $RSTMP rsid" \
	".output $BEDOUT" \
	"select * from dbsnp151 where NAME in (select * from rsid);" \
	".output stdout" \
	"drop table rsid;"

# Clear temp file
rm $RSTMP

# Sort BED file
sortBed -i $BEDOUT > ${NAMEIN}_sorted.bed
```

Manually prepare LDlink input file with SNP population information

`NOTE` Table 1. 1000 Genome project populations: [[See details](https://github.com/igsr/1000Genomes_data_indexes/blob/master/README_populations.md)]

| Population (ALL)            | Subpopulations              |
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

`NOTE` The query have to have three columns: 'Rsid', 'Pops', and 'File'. And save as `Tab` delimited text format.

```
<Rsid>      <Pops>   <File>
rs10014469  EUR      rs10014469 EUR.txt
rs10043829  EUR AFR  rs10043829 EUR AFR.txt
rs10044001  EUR      rs10044001 EUR.txt
```


# (Option 2) Prepare Seed SNPs BED (hg19) file from GWAS Catalog file

Refer to Table 1 above (1000 Genome project populations), manually prepare the below pmid-population table by following the format (TSV file).

```
<PMID>      <Population>
28672053	EUR AFR CHB CHS CDX EAS
30552108	EUR AFR
29695241	EUR
31537649	EUR
24595857	EUR
```


Using the GWAS snp pivot table (generated from [[Option 1. GWAS Catalog Trait]], SNPs are needed to annotate populations and filter by the P-value criteria.

```CMD
Rscript postgwas-exe.r \
  --ldlink input \
  --base /data/gwas/EFO0001359_2020-02-19_snp.tsv \
  --popul /data/gwas/population.tsv \
  --p.criteria 5e-8 \
  --out /data
```
```
* Run function ldlink_input...
Read, /data/gwas/EFO0001359_2020-02-19_snp.tsv = [1] 464   6
Read, /data/gwas/population.tsv = [1] 28  2

Filter by <5e-8 = [1] 277   6
Prepare input file = [1] 152   5
Write file: /data/rsid_pops-5e-08-152.tsv
Job done: 2021-06-10 20:27:43 for 0.3 sec
```


# Incorporate LD linked SNPs (R<sup>2</sup>>0.6)

To expand the seed SNPs to the neighbor SNPs within the LD block, LD associated SNPs from the seed SNPs are downloaded from the LDlink DB (Machiela et al, 2015, Bioinformatics, pmid 26139635).



Download from LDlink DB by calculating with AMR, EUR populations.

`NOTE` LDlink downloading takes a long time. If your query number is over 200, please split the query and submit separately.

`NOTE` If you get "error: Concurrent API requests restricted", please hold a moment (10 min ~ 1 hr), and try again.


Run `--ldlink down` function for downloading ld linked proxy snps.

```bash
# To avoid invalid cross-device link error...
mkdir /data/20.08-Preterm_birth/ldlink

Rscript postgwas-exe.r \
  --ldlink down \
  --base /data/20.08-Preterm_birth/gwas_biomart_132.tsv \
  --out /data/ldlink \
  --token [your token]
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

`NOTE` Annotating hg19 coordinates of SNPs, please use an option `--srch_db <WORKDIR>/dbsnp151.db`. Once [[dbsnp151_hg19.db downloaded](https://seungsoo.s3.amazonaws.com/Public/dbsnp151_hg19.db.zip)], you need to unzip the file to ready to use.

`NOTE` For Ensembl biomaRt annotation, you can enable the option by using `--srch_bio TRUE`. The default status is FALSE. This function is depending on Ensembl server which is sometimes unstable. [Check the server status here](https://useast.ensembl.org/info/website/archives/index.html)

`NOTE` If you don't need LD block calculation, you can disable the option by using `--blk_idx FALSE`. The default is TRUE.

```CMD
Rscript postgwas-exe.r \
  --ldlink filter \
  --base   /data/20.08-Preterm_birth/gwas_biomart_132.tsv \
  --ldpath /data/20.08-Preterm_birth/ldlink \
  --out    /data/20.08-Preterm_birth \
  --r2     0.6 \
  --blk_idx TRUE \
  --srch_db /data/dbsnp151.db \
  --hg hg19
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
Rscript postgwas-exe.r \
  --ldlink  bed \
  --base    /data/20.08-Preterm_birth/gwas_biomart_ld_2613.tsv \
  --out     /data/20.08-Preterm_birth
```
```
** Run function ldlink_bed...
Read, /data/20.08-Preterm_birth/gwas_biomart_ld_2613.tsv = [1] 2628   11
Write file:     /data/20.08-Preterm_birth/gwas_hg19_biomart_2616.bed
Write file:     /data/20.08-Preterm_birth/gwas_hg38_biomart_2615.bed
Job done: 2020-08-12 20:41:24 for 2.9 sec
```

Using SNP list BED file, move to [[Basic 1. Functional annotations]] page.

---

## Get cytoband information (hg19)

```{r}
Rscript src/utils.r --cytoband --base data/gwas_biomart_17510_sort.bed --out data
```