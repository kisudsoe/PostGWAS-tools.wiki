Before you start enrichment analysis, you should check your results are produced from the latest `run-analysis.sh` bash file.

# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```



# 1-1. Roadmap ChromHMM data

## Heatmap for chromatin status

To get ideas from the whole picture of the chromatin status of candidate SNPs, you can draw a heatmap by running the below command function:

* `--f_roadmap_summ`: Path of roadmap ChromHMM summary TSV file, required. Look at the `genome_tsv` folder.
* `--f_meta`: Path of roadmap meta TSV file in the `db_gwas` folder.
* `--f_snp_filt <BED file path>`: Filter the heatmap for a specific subset of SNPs.
* `--chromhmm <25status/18status/15status>`: You should put which stauts of chromhmm data that you used.
* `--annot <BLOOD,PANCREAS,THYMUS,...>`: Put ANATOMYs of roadmap meta to annotate heatmap columns.
* `--f_snps <path1,path2,...>`: Paths for SNP subset side-annotations.
* `--file_ext <png/svg>`: Choose output figure format.
* `--out`: Out folder path

```{bash}
Rscript src/roadmap_summary.r --heatmap \
    --f_roadmap_summ data/roadmap_dist/summary_roadmap.tsv \
    --f_meta db/roadmap_meta.tsv \
    --chromhmm 25status \
    --annot BLOOD,PANCREAS,THYMUS \
    --f_snps data/summary/snp_encode_tfbs_1538.bed,data/summary/snp_roadmap_enh_merge_2234.bed,data/summary/snp_regulome2b_348.bed,data/gtex_eqtl/snp_union_gtex_eqtl_4092.bed \
    --file_ext png \
    --out data/fig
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


# 1-2. Enrichment test for chromatin status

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


# 1-3. Transcription factor analysis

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

Draw boxplot from the transformed permutation result table

```{bash}
Rscript src/enrich.r --encode_tf_boxplot \
    --encode_summ data/encode_tf_enrich_tissue.tsv \
    --out fig \
    --file_ext png
```
```
** Run encode_tf_boxplot function in enrich.r **

* data/encode_tf_enrich_tissue.tsv = [1] 539  13
  Draw plot1: fig/SNP_n...gwas_biomart_5892.png
  Draw plot2: fig/Perm_P_val...gwas_biomart_5892.png
  Draw plot3: fig/Z.score...gwas_biomart_5892.png
  Draw plot4: fig/SNP_n...overlap.1_164.png
  Draw plot5: fig/Perm_P_val...overlap.1_164.png
  Draw plot6: fig/Z.score...overlap.1_164.png
```

| SNP_n...gwas_biomart_5892.png | Perm_P_val...gwas_biomart_5892.png | Z.score...gwas_biomart_5892.png |
|--|--|--|
| ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/encode-total_SNP_n.png) | ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/encode-total_TF_Pval.png) | ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/encode-total_TF_Zscore.png) |
| SNP_n...overlap.1_164.png | Perm_P_val...overlap.1_164.png | Z.score...overlap.1_164.png |
| ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/encode-over1_SNP_n.png) | ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/encode-over1_TF_Pval.png) | ![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/encode-over1_TF_Zscore.png) |