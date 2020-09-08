If the process killed during loading GTEx dataset, check the docker system memory size (>10 GB). 
```CMD
docker run --rm ^
  -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas Rscript postgwas-exe.r ^
  --dbfilt  gtex_ovl ^
  --base    /data/20.08-Preterm_birth/gwas_hg19_biomart_2613.bed ^
  --out     /data/20.08-Preterm_birth ^
  --gtex    /data/db_gwas/db_gwas.db

# --gtex    /data/db_gwas/gtex_signif_5e-08_Ensgid_dt.rds
```
```
** Run function: db_filter.r/gtex_overlap...   Your memory size = [1] Inf
ready
Input GWAS SNPs N = 2613
Read, gtex_signif_5e-08_Ensgid_dt.rds = [1] 30613850        7
Overlapped eQTL-gene pairs = [1] 12796
eQTLs N = [1] 815
Associated eGenes = [1] 0

Write file: /data/20.08-Preterm_birth/gtex_signif_815.tsv
Generating BED files at "/data/20.08-Preterm_birth/gtex_eqtl" for 38 tissues.. done

Job done: 2020-08-13 01:16:37 for 4.8 min
```

Move to either of these pages:

* [[Suppl 1. Measuring distance by bedtools]]: Using `bedtools`, measuring the distance from query SNPs to the epigenomic annotations. Automatic generate bash script and run it
* [[Suppl 2. UCSC tags separation]]: Separating `ucsc_annot` into `cds`, `proximal promoter`, `whole gene tags`.
* [[Suppl 3. Roadmap merge and cell type]]: Annotating merged enhancers and cell type-specific enhancers by following meta-information, `db_gwas/roadmap_meta.tsv`
* [[Suppl 4. RegulomeDB]]: Annotating RoadmapDB ≥2b evidences to SNPs
* [[Suppl 5. lncRNASNP2]]: Annotating lncRNA to SNPs
* [[Suppl 6. GTEx eQTLs]]: Annotating tissue-specific eQTL gene association to SNPs
* [[Suppl 7. ENCODE Tfbs]]: Annotating TF binding motifs to SNPs
* [[Suppl 8. Roadmap enhancer union]]: Union the cell type-specific Roadmap enhancers as general
* [[Suppl 9. GTEx eQTLs union]]: Union the tissue type-specific eQTLs as general