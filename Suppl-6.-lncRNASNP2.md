# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Annotating lncRNA regions:

```bash
Rscript postgwas-exe.r \
  --dbfilt  lnc_ovl \
  --base    /data/20.08-Preterm_birth/gwas_hg19_biomart_2613.bed \
  --out     /data/20.08-Preterm_birth \
  --lncrna  /data/db_gwas/db_gwas.db
```
```
** Run function: db_filter.r/lncrna_overlap... Ready
Input GWAS SNPs N = 2613
3 lncRNASNP2 data load...
Read: /data/db_gwas/lncrna/lncRNASNP2_snplist.txt.rds, = [1] 10205295        3
Read: /data/db_gwas/lncrna/lncrnas.txt.rds, = [1] 141271      4
Read: /data/db_gwas/lncrna/lncrna-diseases_experiment.txt.rds, = [1] 753   3

Summary =
lncRNA SNPs
1     84  128

Write file: /data/20.08-Preterm_birth/summary/snp_lncrnasnp_128.bed
Write file: /data/20.08-Preterm_birth/lncrnasnp_128.tsv
Job done: 2020-08-14 18:38:36 for 38.1 sec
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