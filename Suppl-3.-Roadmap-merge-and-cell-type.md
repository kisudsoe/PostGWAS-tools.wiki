# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker run -it -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Run enhancer merge

```bash
Rscript postgwas-exe.r \
  --dbfilt dist \
  --base   /data/20.08-Preterm_birth/roadmap_dist/roadmap_enh_merge.tsv \
  --out    /data/20.08-Preterm_birth/summary
```
```
** Run function: db_filter.r/distance_filt_multi...
Input file/folder N     = [1] 1
Input file N    = [1] 1

** Run function: db_filter.r/distance_filt... Ready
File roadmap_enh_merge... nrow= 2613.. done
Annotations occupied by SNPs  = [1] 308
SNPs in annotations           = [1] 614
Write file: /data/20.08-Preterm_birth/summary/snp_roadmap_enh_merge_614.bed
Job done: 2020-08-14 19:23:27 for 0.5 sec
```

# Group cell types by following meta-information

```bash
Rscript postgwas-exe.r \
  --dbfilt dist \
  --base   /data/20.08-Preterm_birth/roadmap_dist \
  --out    /data/20.08-Preterm_birth/roadmap_over \
  --meta   /data/db_gwas/roadmap_meta.tsv
```
```
** Run function: db_filter.r/distance_filt_multi...
Input file/folder N     = [1] 1
Input file N    = [1] 128
Read metadata file dim        = [1] 127   9

** Run function: db_filter.r/distance_filt... Ready
File roadmap_001_enh... nrow= 2613.. done
Annotations occupied by SNPs  = [1] 73
SNPs in annotations           = [1] 107
Write file: /data/20.08-Preterm_birth/roadmap_over/ESC/snp_roadmap_001_enh_107.bed
Job process: 0.3 sec

...

** Run function: db_filter.r/distance_filt... Ready
File roadmap_128_enh... nrow= 2613.. done
Annotations occupied by SNPs  = [1] 75
SNPs in annotations           = [1] 99
Write file: /data/20.08-Preterm_birth/roadmap_over/LUNG_encode/snp_roadmap_128_enh_99.bed
Job process: 0.1 sec


** Run function: db_filter.r/distance_filt... Ready
File roadmap_129_enh... nrow= 2613.. done
Annotations occupied by SNPs  = [1] 86
SNPs in annotations           = [1] 116
Write file: /data/20.08-Preterm_birth/roadmap_over/BONE_encode/snp_roadmap_129_enh_116.bed
Job process: 0.1 sec

[BREAK] roadmap_enh_merge.tsv is not existing in meta file.
Job done: 2020-08-15 04:44:17 for 12.5 sec
```

# Summary total roadmap annotations

```bash
Rscript postgwas-exe.r \
  --dbvenn summ \
  --base   /data/20.08-Preterm_birth/roadmap_over \
  --out    /data/20.08-Preterm_birth/summary \
  --sub_dir FALSE \
  --uni_save TRUE
```
```
...
```

# Summary sub-total roadmap annotations

```bash
Rscript postgwas-exe.r \
  --dbvenn summ \
  --base   /data/20.08-Preterm_birth/roadmap_over \
  --out    /data/20.08-Preterm_birth/summary \
  --sub_dir TRUE \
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