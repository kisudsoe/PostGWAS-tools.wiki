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

