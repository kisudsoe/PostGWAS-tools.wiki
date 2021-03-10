# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Annotating RegulomeDB evidences:

```bash
Rscript postgwas-exe.r \
  --dbfilt  regulome \
  --base    /data/20.08-Preterm_birth/gwas_hg19_biomart_2613.bed \
  --out     /data/20.08-Preterm_birth \
  --regulm  /data/db_gwas/regulome
```
```
** Run function: db_filter.r/regulome_filt... Ready
Input GWAS SNPs N       = [1] 2613
2 Regulome data load...
Read: /data/db_gwas/regulome/dbSNP132.Category1.txt.gz.rds; dim = [1] 39432     5
Read: /data/db_gwas/regulome/dbSNP132.Category2.txt.gz.rds; dim = [1] 407796      5

Regulome score >=2b, SNPs             = [1] 430528
Functional motifs (1a~2b - 1f only)   = [1] 34705

Regulome >=2b, GWAS SNPs              = [1] 34
GWAS SNPs occupied in
 functional motifs (1a~2b - 1f only) = [1] 10

Write file: /data/20.08-Preterm_birth/regulome_34.tsv
Write file: /data/20.08-Preterm_birth/summary/snp_regulome2b_34.bed
```

Move to either of these pages:

* [[Suppl 1. Measuring distance by bedtools]]: Using `bedtools`, measuring the distance from query SNPs to the epigenomic annotations. Automatic generate bash script and run it
* [[Suppl 2. UCSC tags separation]]: Separating `ucsc_annot` into `cds`, `proximal promoter`, `whole gene tags`.
* [[Suppl 3. Roadmap merge and cell type]]: Annotating merged enhancers and cell type-specific enhancers by following meta-information, `db_gwas/roadmap_meta.tsv`
* [[Suppl 4. ENCODE Tfbs]]: Annotating TF binding motifs to SNPs
* [[Suppl 5. RegulomeDB]]: Annotating RoadmapDB ≥2b evidences to SNPs
* [[Suppl 6. lncRNASNP2]]: Annotating lncRNA to SNPs
* [[Suppl 7. GTEx eQTLs]]: Annotating tissue-specific eQTL gene association to SNPs
* [[Suppl 8. Roadmap enhancer union]]: Union the cell type-specific Roadmap enhancers as general
* [[Suppl 9. GTEx eQTLs union]]: Union the tissue type-specific eQTLs as general