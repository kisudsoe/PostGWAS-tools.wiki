# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Run gtex_ovl function

If the process killed during loading GTEx dataset, check the docker system memory size (>? GB, not tested yet).

```bash
Rscript postgwas-exe.r \
  --dbfilt  gtex_ovl \
  --base    /data/20.08-Preterm_birth/gwas_hg19_biomart_2613.bed \
  --out     /data/20.08-Preterm_birth \
  --gtex    /data/db_gwas/db_gwas.db
```
```
** Run function: db_filter.r/gtex_overlap...
ready
Input GWAS SNPs N = 2613
SNP query to db_gwas.db = [1] 12796     7
  eQTLs N = [1] 815
  Associated eGenes = [1] 44

Write file: /data/20.08-Preterm_birth/gtex_signif_815.tsv
Generating BED files at "/data/20.08-Preterm_birth/gtex_eqtl" for 38 tissues.. done

Job done: 2020-09-08 04:56:18 for 4.3 min
```

# Summary GTEx annotations

```bash
Rscript postgwas-exe.r \
  --dbvenn summ \
  --base   /data/20.08-Preterm_birth/gtex_eqtl \
  --out    /data/20.08-Preterm_birth/gtex_eqtl \
  --sub_dir FALSE \
  --uni_save TRUE
```
```
...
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