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

# Run GTEx eQTLs union

```CMD
docker run --rm ^
  -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas Rscript postgwas-exe.r ^
  --dbvenn   summ ^
  --base     /data/20.08-Preterm_birth/gtex_eqtl ^
  --out      /data/20.08-Preterm_birth/gtex_eqtl ^
  --subdir   FALSE ^
  --uni_save TRUE
```
```
** Run function: db_venn.r/summ_ann... ready
38 Files/folders input.
1 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Adipose_Subcutaneous_352.bed
2 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Adipose_Visceral_Omentum_313.bed
3 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Adrenal_Gland_31.bed
4 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Artery_Aorta_308.bed
5 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Artery_Coronary_30.bed
6 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Artery_Tibial_379.bed
7 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Brain_Anterior_cingulate_cortex_BA24_1.bed
8 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Brain_Caudate_basal_ganglia_25.bed
9 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Brain_Cerebellar_Hemisphere_22.bed
10 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Brain_Cerebellum_63.bed
...
30 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Skin_Not_Sun_Exposed_Suprapubic_302.bed
31 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Skin_Sun_Exposed_Lower_leg_327.bed
32 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Small_Intestine_Terminal_Ileum_40.bed
33 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Spleen_260.bed
34 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Stomach_48.bed
35 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Testis_516.bed
36 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Thyroid_293.bed
37 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Uterus_35.bed
38 /data/20.08-Preterm_birth/gtex_eqtl/snp_gtex_Whole_Blood_19.bed
Total 38 file(s) is/are input.

** Run function: db_venn.r/venn_bed...
Read 38 files

[Message] Can't plot Venn diagram for more than 5 sets.

[Message] Can't plot Euler plot.

** Back to function: db_venn.r/summ...
Returned union list dim = [1] 815  42
Write a BED file: /data/20.08-Preterm_birth/gtex_eqtl/snp_union_gtex_eqtl_815.bed
[PASS] Nearest gene summary.

Job done: 2020-08-13 01:29:51 for 3.5 sec
```


Move to either of these pages:

* [[Suppl 1. Measuring distance by bedtools]]: Using `bedtools`, measuring the distance from query SNPs to the epigenomic annotations. Automatic generate bash script and run it
* [[Suppl 2. UCSC tags separation]]: Separating `ucsc_annot` into `cds`, `proximal promoter`, `whole gene tags`.
* [[Suppl 3. Roadmap merge and cell type]]: Annotating merged enhancers and cell type-specific enhancers by following meta-information, `db_gwas/roadmap_meta.tsv`
* [[Suppl 4. ENCODE Tfbs]]: Annotating TF binding motifs to SNPs
* [[Suppl 5. RegulomeDB]]: Annotating RoadmapDB ≥2b evidences to SNPs
* [[Suppl 6. lncRNASNP2]]: Annotating lncRNA to SNPs
* [[Suppl 7. GTEx eQTLs]]: Annotating tissue-specific eQTL gene association to SNPs