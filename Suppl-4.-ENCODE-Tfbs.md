# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Split TF binding sites by cell types

```bash
Rscript src/enrich.r --split_tfbs \
  --tfbs   /data/20.08-Preterm_birth/encode_tfbs.tsv \
  --type   tsv \
  --out    /data/20.08-Preterm_birth/encode_dist \
```
```
...
```

# Converting tsv files to BED format files

```bash
Rscript src/enrich.r --tfbs2bed \
  --tfbs   /data/20.08-Preterm_birth/encode_dist \
  --out    /data/20.08-Preterm_birth/encode_over
```
```
...
```

# Annotating TF binding motifs to SNPs

```bash
Rscript postgwas-exe.r \
  --dbfilt dist \
  --base   /data/20.08-Preterm_birth/genome_dist/encode_tfbs.tsv \
  --out    /data/20.08-Preterm_birth/summary
```
```
** Run function: db_filter.r/distance_filt_multi...
Input file/folder N     = [1] 1
Input file N    = [1] 1

** Run function: db_filter.r/distance_filt... Ready
File encode_tfbs... nrow= 3357.. done
Annotations occupied by SNPs  = [1] 899
SNPs in annotations           = [1] 280
Write file: /data/20.08-Preterm_birth/summary/snp_encode_tfbs_280.bed
Job done: 2020-08-13 01:18:44 for 0.4 sec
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