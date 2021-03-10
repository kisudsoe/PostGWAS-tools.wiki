# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Separate ucsc_annot into cds, proximal promoter, whole gene tags:

```bash
Rscript postgwas-exe.r \
  --dbfilt   dist \
  --base     /data/20.08-Preterm_birth/genome_dist/ucsc_annot.tsv \
  --out      /data/20.08-Preterm_birth/summary \
  --infotype ucsc
```
```
** Run function: db_filter.r/distance_filt... Ready
File ucsc_annot... nrow= 11621.. done
Annotations occupied by SNPs  = [1] 853
SNPs in annotations           = [1] 1733

UCSC annotations: 3 tags
 1 cds:      53.. Save at: /data/20.08-Preterm_birth/summary/snp_ucsc_cds_14.bed
 2 proximalPromoter: 298.. Save at: /data/20.08-Preterm_birth/summary/snp_ucsc_proximalPromoter_188.bed
 3 wholeGene:        10295.. Save at: /data/20.08-Preterm_birth/summary/snp_ucsc_wholeGene_1708.bed
Job done: 2020-08-12 21:05:04 for 0.8 sec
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