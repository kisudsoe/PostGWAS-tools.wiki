# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Draw UpSet plots

Summary stats for variant prioritization by drawing the UpSet plot

Three results from Roadmap are `roadmap_25-enh_prom_#`, `roadmap_18-enh_prom_#`, and `roadmap_15-enh_prom_#`. Default is using the `roadmap_18-enh_prom_#`.

If you want to change the format of plot, use `--file_ext` option to choose between `png` or `svg`.

```bash
Rscript src/db_summ.r --upset \
    --base /data/gwas_biomart_32711.bed,/data/summary_bed/roadmap_25-enh_8926.bed,/data/summary_bed/snp_encode_tfbs_6389.bed,/data/summary_bed/snp_regulome2b_581.bed,/data/summary_bed/gtex_eqtl_4245.bed \
    --names candidate_32711,Roadmap_enhancer_8926,Encode_tfbs_6389,RegulomeDB_2b_581,GTEx_eQTLs_4245 \
    --wh_size 8.5,3.5 \
    --file_ext png \
    --out /data/candidate_snp_32711
```
```text
** Run function: src/db_summ.r/draw_upset function **

[1] "/data/2019-06_Longevity_subthreshold/postgwas-Jiping2/gwas_biomart_32711.bed"
[2] "/data/2019-06_Longevity_subthreshold/postgwas-Jiping2/summary_bed/roadmap_25-enh_8926.bed" 
[3] "/data/2019-06_Longevity_subthreshold/postgwas-Jiping2/summary_bed/snp_encode_tfbs_6389.bed"
[4] "/data/2019-06_Longevity_subthreshold/postgwas-Jiping2/summary_bed/snp_regulome2b_581.bed"  
[5] "/data/2019-06_Longevity_subthreshold/postgwas-Jiping2/summary_bed/gtex_eqtl_4245.bed"      
5 File(s) is/are input.

Write file: /data/2019-06_Longevity_subthreshold/postgwas-Jiping2/candidate_snp_32711.tsv

A combination matrix with 5 sets and 16 combinations.
  ranges of combination set size: c(12, 17604).      
  mode for the combination size: distinct.
  sets are on rows.

Top 8 combination sets are:
  candidate_32711 Roadmap_enhancer_8926 Encode_tfbs_6389 RegulomeDB_2b_581 GTEx_eQTLs_4245  code  size
                x                                                                          10000 17604
                x                     x                                                    11000  5264
                x                                      x                                   10100  2792
                x                                                                        x 10001  2736
                x                     x                x                                   11100  2380
                x                     x                                                  x 11001   635
                x                                      x                                 x 10101   389
                x                     x                x                                 x 11101   330

Sets are:
                    set  size
        candidate_32711 32711
  Roadmap_enhancer_8926  8926
       Encode_tfbs_6389  6389
      RegulomeDB_2b_581   581
        GTEx_eQTLs_4245  4245
Draw plot: /data/2019-06_Longevity_subthreshold/postgwas-Jiping2/candidate_snp_32711.png

Job done: 2021-11-13 19:20:14 for 4.7 sec
```

![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/candidate_snp_32711.png)


Summary stats for prioritized Overlap-1 and Overlap-2 variants

* Overlap-1 = Roadmap_enhancer_promoter (Default: 18 status) + Encode_tfbs + RegulomeDB_2b
* Overlap-2 = Roadmap_enhancer_promoter (Default: 18 status) + Encode_tfbs + GTEx_eQTLs

```bash
Rscript src/db_summ.r --upset \
    --base /data/summary_bed/overlap-1_277.bed,/data/summary_bed/overlap-2_2987.bed \
    --names Overlap-1_277,Overlap-2_2987 \
    --wh_size 4,3 \
    --file_ext png \
    --out /data/Overlaps
```
```text
** Run function: src/db_summ.r/draw_upset function **

[1] "/data/2019-06_Longevity_subthreshold/postgwas-Jiping2/summary_bed/overlap-1_277.bed" 
[2] "/data/2019-06_Longevity_subthreshold/postgwas-Jiping2/summary_bed/overlap-2_2987.bed"
2 File(s) is/are input.

Write file: /data/2019-06_Longevity_subthreshold/postgwas-Jiping2/Overlaps.tsv

A combination matrix with 2 sets and 2 combinations.
  ranges of combination set size: c(277, 2710).     
  mode for the combination size: distinct.
  sets are on rows.

Combination sets are:
  Overlap-1_277 Overlap-2_2987 code size
              x              x   11  277
                             x   01 2710

Sets are:
             set size
   Overlap-1_277  277
  Overlap-2_2987 2987
Draw plot: /data/2019-06_Longevity_subthreshold/postgwas-Jiping2/Overlaps.png

Job done: 2021-11-13 19:35:05 for 4.7 sec
```

![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Overlaps.png)


---

# Option 1. Heatmap

From the result `genome_tsv/summary_gwas.tsv` file, you can make a heatmap plot by using Excel like below:

![Annotation heatmap](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig%204a.%20Annotation%20result.png)


# Option 2. Venn diagram

Enhancer SNPs from Roadmap & ENCODE

```CMD
# Draw venn diagram and generate binary table
Rscript /src/venn_analysis.r --venndi \
    --base /data/20.08-PHD3/summary/snp_union_roadmap_over_2950.bed /data/20.08-PHD3/encode_dist/snp_encode_tfbs_2022.bed \
    --out  /data/20.08-PHD3

# Convert the binary table to BED format
Rscript /src/venn_analysis.r --venn2bed \
    --bed /data/20.08-PHD3/t1d_gwas_p5e-8_ld6_rsid_7843.bed \
    --tsv /data/20.08-PHD3/venn_snp_union_roadmap_over_2950_snp_encode_tfbs_2022.tsv \
    --outname /data/20.08-PHD3/enh-tfbs
```
```
** Run venn_analysis function **

Figure draw: /skim/postgwas/t1d/venn_snp_union_roadmap_over_2950_snp_encode_tfbs_2022.png
File write: /skim/postgwas/t1d/venn_snp_union_roadmap_over_2950_snp_encode_tfbs_2022.tsv

** Run venn2bed function **

Read file: /skim/postgwas/t1d/t1d_gwas_p5e-8_ld6_rsid_7843.bed = [1] 7843    4
Read file: /skim/postgwas/t1d/venn_snp_union_roadmap_over_2950_snp_encode_tfbs_2022.tsv = [1] 3710    3
Extract overlap ids  = [1] 1262    4

Write file: /skim/postgwas/t1d/enh-tfbs_1262.bed done
```

![Enh-Tfbs](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig%204b.%20Enh-Tfbs.png)


Manually generate Roadmap Enhancer & Encode TFBS overlapped SNPs BED file.

Then, Run below code to generate Venn diagram for SNPs from Enhancer-TFBS / RegulomeDB / GTEx eQTLs.

```CMD
Rscript /src/venn_analysis.r --fig ^
  --base /data/20.08-PHD3/Enhancer-TFBS_53.bed /data/20.08-PHD3/summary/snp_regulome2b_51.bed /data/20.08-PHD3/gtex_eqtl/snp_union_gtex_eqtl_1159.bed ^
  --out  /data/20.08-PHD3
```
```
​      original fitted residuals regionError

A            7      7         0       0.000
B            3      3         0       0.000
C         1078   1078         0       0.002
A&B          2      0         2       0.002
A&C         35     35         0       0.000
B&C         37     37         0       0.000
A&B&C        9      9         0       0.000

diagError: 0.002
stress:    0

Euler fit is done.

Figure draw: /data/20.08-PHD3/venn_Enhancer-TFBS_53_snp_regulome2b_51.png
```

![Enh-Tfbs-RegulomeDB-GTEx](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/Fig%204c.%20Enh-Tfbs-RegulomeDB-GTEx.png)
