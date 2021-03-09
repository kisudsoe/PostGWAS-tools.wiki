# Roadmap ChromHMM data

## Get a summary table

To generate summary table of Roadmap ChromHMM by SNPs, run below command function:

```{bash}
Rscript src/enrich.r --pivot \
    --f_roadmap_dist data/roadmap_dist
```
```
** Run pivot function in roadmap_summary.r **

* 127 files are found: Read [..........] = [1] 230759      4
* File write: data/summary_roadmap.tsv

* Filter enhancers [.....] = [1] 1817    3
* File write: data/summary_roadmap_enh.tsv

Job done for 6.7 sec
```

## Heatmap for chromatin status

To get ideas from the whole picture of the chromatin status of candidate SNPs, you can draw a heatmap by running the below command function:

```{bash}
Rscript src/enrich.r --heatmap \
    --f_roadmap_summ data/summary_roadmap.tsv \
    --f_meta db/roadmap_meta.tsv \
    --annot BLOOD,PANCREAS,THYMUS \
    --f_snps data/summary/snp_encode_tfbs_1538.bed,data/summary/snp_roadmap_enh_merge_2234.bed,data/summary/snp_regulome2b_348.bed,data/gtex_eqtl/snp_union_gtex_eqtl_4092.bed \
    --file_ext png \
    --out fig
```
```
** Run heatmap function in roadmap_summary.r **

* Read file: data/summary_roadmap.tsv = [1] 5892  128
* Meta-info table = [1] 127   9
  Reordering -> extract ha1 -> extract ha2 -> done
  Configuration for heatmap -> done
* Read SNPs BED files  [....] Annotation merge -> done
* Draw heatmap -> done

Save as fig/roadmap_summ.png

Job done: 2021-02-04 03:15:41 for 47.1 sec
```

| 5,892 T1D candidate SNPs               | 2,234 enhancer residing SNPs                         |
| -------------------------------------- | ---------------------------------------------------- |
| ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/roadmap_summ.png)              | ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/roadmap_summ_snp_roadmap_enh_merge_2234.png) |
| 982 enhancer & TFBS SNPs               | 164 high-probability SNPs (overlap-1)                |
| ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/roadmap_summ_enh_tfbs_982.png) | ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/roadmap_summ_overlap1_164.png)               |


# Enrichment test for chromatin status

To generate a summary table of Roadmap ChromHMM by SNPs, run the below command function by performing GSEA.

**5,892 T1D candidate SNPs**

```{bash}
Rscript src/enrich.r --roadmap_perm \
    --gwas_snp data/input_bed/gwas_biomart_5892.bed \
    --f_roadmap db/roadmap_bed \
    --db_source roadmap_bed \
    --perm_n 1000 \
    --out data/enrich
```
```
** Run perm_test function in enrich.r **

* Gwas snp = [1] 5892    4
* 127 files were found from db/roadmap_bed.

1 E001: 25 [.....] Job process: 7.7 min
2 E002: 25 [.....] Job process: 7.1 min
...
126 E128: 25 [.....] Job process: 8.9 min
127 E129: 25 [.....] Job process: 9.5 min

* Write file: data/enrich/roadmap_bed-gwas_biomart_5892-permn_1000-zscore.tsv
* Write file: data/enrich/roadmap_bed-gwas_biomart_5892-permn_1000-pval.tsv
* Write file: data/enrich/roadmap_bed-gwas_biomart_5892-permn_1000-overlap.tsv
  There were 50 or more warnings (use warnings() to see the first 50)

Job done: 2021-02-04 22:39:17 for 18.5 hr
```

**164 high-probability SNPs (overlap-1)**

```{bash}
Rscript src/enrich.r --roadmap_perm \
    --gwas_snp data/input_bed/overlap-1_164.bed \
    --f_roadmap db/roadmap_bed \
    --db_source roadmap_bed \
    --perm_n 1000 \
    --out fig
```
```
** Run perm_test function in enrich.r **

* Gwas snp = [1] 164   4
* 127 files were found from db/roadmap_bed.

1 E001: 25 [.....] Job process: 9.1 min
2 E002: 25 [.....] Job process: 8.6 min
...
126 E128: 25 [.....] Job process: 7 min
127 E129: 25 [.....] Job process: 7.5 min

* Write file: data/enrich/roadmap_bed-overlap-1_164-permn_1000-zscore.tsv
* Write file: data/enrich/roadmap_bed-overlap-1_164-permn_1000-pval.tsv
* Write file: data/enrich/roadmap_bed-overlap-1_164-permn_1000-overlap.tsv
  There were 50 or more warnings (use warnings() to see the first 50)

Job done: 2021-02-04 22:59:05 for 18.3 hr
```

Draw a merged heatmap

```{bash}
Rscript src/enrich.r --heatmap \
    --pm_data "data/enrich/roadmap_bed-gwas_biomart_5892-permn_1000-zscore.tsv, data/enrich/roadmap_bed-overlap-1_164-permn_1000-zscore.tsv" \
    --meta db/roadmap_meta.tsv \
    --out fig \
    --range -4,4 \
    --annot BLOOD,PANCREAS,THYMUS \
    --file_ext png
```
```
** Run draw_heatmap function in enrich.r **

* Read 2 file(s):
  1 roadmap_bed-gwas_biomart_5892-permn_1000-zscore.tsv;  -> Reorder rows by Status -> done
  2 roadmap_bed-overlap-1_164-permn_1000-zscore.tsv;      -> Reorder rows by Status -> done

* [Optional] Add meta-info. table = [1] 127   9
  Reorder meta-info -> extract ha1-> extract ha2 -> done
* Configuration for heatmap -> set file name -> done
* Draw heatmap: 1 2 -> done

Save as data/enrich/merged_2.png
Warning message:
Heatmap/annotation names are duplicated: Enrich. z-score

Job done: 2021-02-05 03:23:00 for 6 sec
```

![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/merged_2.png)


# Transcription factor analysis

To identify T1D enriched TFs and their cell types, run the below command:

```{bash}
f=(gwas_biomart_5892.bed overlap-1_164.bed overlap-2_585.bed)

for i in {0..2}
do
    printf "$i. Running ${f[i]}:"
    Rscript src/enrich.r --roadmap_perm \
        --gwas_snp data/input_bed/${f[i]} \
        --f_roadmap db/encode_bed \
        --db_source encode_bed \
        --perm_n 1000 \
        --out data/enrich \
        > data/enrich/log_${f[i]}.txt
    printf " done\n"
done
```
```
0. Running gwas_biomart_5892.bed:There were 50 or more warnings (use warnings() to see the first 50)
   done
1. Running overlap-1_164.bed:There were 50 or more warnings (use warnings() to see the first 50)
   done
2. Running overlap-2_585.bed:bash:There were 50 or more warnings (use warnings() to see the first 50)
   done
```

To merge the ENCODE permutation test results, run the below command:

```{bash}
Rscript src/enrich.r --encode_tf_summ \
    --encode_perm_results data/enrich \
    --out data
```
```
** Run conv_dicevcf2db function in enrich.r **

* In data/enrich, 9 encode_bed files found.

* Convert [...] merge = [1] 539  12
* Write file: data/encode_tf_summ.tsv

Job done: 2021-02-06 18:16:00 for 0.6 sec
```

Split the `encode_tfbs.tsv` file by cell types.

```{bash}
Rscript src/enrich.r --split_tfbs \
    --tfbs data/encode_tfbs.tsv \
    --type tsv \
    --out data/encode_dist
```
```
** Run split_tfbs function in enrich.r **

* ENCODE TFBS table = [1] 7757   11
* 90 unique cell types are found.

1 A549: 593 regions, filtering [..........] row = 593, TFs = 24. Save: data/encode_dist/A549.tsv; Job process: 0.4 sec
2 AG04449:      73 regions, filtering [..........] row = 73, TFs = 1. Save: data/encode_dist/AG04449.tsv; Job process: 0.1 sec
...
89 WERI-Rb-1:   69 regions, filtering [...........] row = 69, TFs = 1. Save: data/encode_dist/WERI-Rb-1.tsv; Job process: 0.1 sec
90 WI-38:       42 regions, filtering [..........] row = 42, TFs = 1. Save: data/encode_dist/WI-38.tsv; Job process: 0.1 sec

Job done: 2021-02-06 05:50:36 for 19.9 sec
```