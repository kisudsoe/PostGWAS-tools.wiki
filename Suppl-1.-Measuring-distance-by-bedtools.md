# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Generating bash script and run it:

```bash
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas /bin/sh -c ^
  "Rscript postgwas-exe.r --utils bash --base /data/20.08-Preterm_birth/gwas_hg19_biomart_2613.bed --out /data/20.08-Preterm_birth --ann /data/db_gwas && mv dist_20.08-Preterm_birth.sh /data/dist_20.08-Preterm_birth.sh && bash /data/dist_20.08-Preterm_birth.sh"
```
```
** Run function: utils.r/bash_script... Ready
Write bash file: dist_20.08-Preterm_birth.sh
Job done: 2020-08-12 20:51:25 for 49.5 sec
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