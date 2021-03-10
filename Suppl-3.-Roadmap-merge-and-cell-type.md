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

# Run Roadmap total union:

```CMD
docker run --rm ^
  -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas Rscript postgwas-exe.r ^
  --dbvenn   summ ^
  --base     /data/20.08-Preterm_birth/roadmap_over ^
  --out      /data/20.08-Preterm_birth/summary ^
  --sub_dir   FALSE ^
  --uni_save TRUE
```
```
** Run function: db_venn.r/summ_ann... ready
56 Files/folders input.
1 1 files in the ADRENAL
2 1 files in the BONE_encode
3 12 files in the BRAIN
4 1 files in the BRAIN_encode
5 2 files in the BREAST
6 1 files in the BREAST_encode
7 2 files in the Blood_B-cell_CD19p
8 4 files in the Blood_HSC_CD34p
9 2 files in the Blood_Leukemia_encode
10 1 files in the Blood_Lymphoblastoid_encode
...
50 6 files in the SKIN
51 2 files in the SKIN_encode
52 1 files in the SPLEEN
53 2 files in the STROMAL_CONNECTIVE
54 2 files in the THYMUS
55 1 files in the VASCULAR
56 1 files in the VASCULAR_encode
Total 127 file(s) is/are input.

** Run function: db_venn.r/venn_bed...
Read 127 files

[Message] Can't plot Venn diagram for more than 5 sets.

[Message] Can't plot Euler plot.

** Back to function: db_venn.r/summ...
Returned union list dim = [1] 614 131
Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_614.bed
[PASS] Nearest gene summary.
```

# Run Roadmap sub-group summary

```CMD
docker run --rm ^
  -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas Rscript postgwas-exe.r ^
  --dbvenn   summ ^
  --base     /data/20.08-Preterm_birth/roadmap_over ^
  --out      /data/20.08-Preterm_birth/summary ^
  --sub_dir  TRUE ^
  --uni_save TRUE
```
```
** Run function: db_venn.r/summ_ann... ready
56 Files/folders input.
1 sub_dir 1: 1 file(s) in the ADRENAL folder
2 sub_dir 2: 1 file(s) in the BONE_encode folder
3 sub_dir 3: 12 file(s) in the BRAIN folder
4 sub_dir 4: 1 file(s) in the BRAIN_encode folder
5 sub_dir 5: 2 file(s) in the BREAST folder
6 sub_dir 6: 1 file(s) in the BREAST_encode folder
7 sub_dir 7: 2 file(s) in the Blood_B-cell_CD19p folder
8 sub_dir 8: 4 file(s) in the Blood_HSC_CD34p folder
9 sub_dir 9: 2 file(s) in the Blood_Leukemia_encode folder
10 sub_dir 10: 1 file(s) in the Blood_Lymphoblastoid_encode folder
...
50 sub_dir 50: 6 file(s) in the SKIN folder
51 sub_dir 51: 2 file(s) in the SKIN_encode folder
52 sub_dir 52: 1 file(s) in the SPLEEN folder
53 sub_dir 53: 2 file(s) in the STROMAL_CONNECTIVE folder
54 sub_dir 54: 2 file(s) in the THYMUS folder
55 sub_dir 55: 1 file(s) in the VASCULAR folder
56 sub_dir 56: 1 file(s) in the VASCULAR_encode folder
Total 56 sub-folder(s) is/are input
Total 0 file(s) is/are input.

Option sub_dir = TRUE, summary table are not going to be generated.
1 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_ADRENAL_82.bed
2 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_BONE_encode_116.bed
3 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_BRAIN_188.bed
4 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_BRAIN_encode_105.bed
5 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_BREAST_112.bed
6 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_BREAST_encode_76.bed
7 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_Blood_B-cell_CD19p_108.bed
8 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_Blood_HSC_CD34p_133.bed
9 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_Blood_Leukemia_encode_83.bed
10 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_Blood_Lymphoblastoid_encode_59.bed
...
50 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_SKIN_143.bed
51 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_SKIN_encode_140.bed
52 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_SPLEEN_60.bed
53 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_STROMAL_CONNECTIVE_140.bed
54 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_THYMUS_50.bed
55 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_VASCULAR_55.bed
56 Write a BED file: /data/20.08-Preterm_birth/summary/snp_union_roadmap_over_VASCULAR_encode_89.bed
Job done: 2020-08-13 01:58:13 for 5.4 sec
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