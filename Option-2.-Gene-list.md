**This page is a draft version. We will update soon.**

# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Search age-related gene

Prepare input file `util-GTEx_age/20.08-PHD3/input_22.tsv`

Run `--age` function to get age-correlated gene list:

```CMD
Rscript gtex-exe.r --age --gene 20.08-PHD3/input_22.tsv --dbage gtex_age_list_bonf_0.05.rds --out 20.08-PHD3
```
```
** Function age start..
Read, 20.08-PHD3/input_22.tsv = [1] 22  4
Read, gtex_age_list_bonf_0.05.rds = [1] 49

Extract gene lists.. done

Figure draw: 20.08-PHD3/venn_input_22_Age-correlated genes_Bonf0.05.png

Extract Ensgids = [1] 22
Overlap the genes with GTEx Age DB:

1 Adipose_Subcutaneous... [1] 4 8
2 Adipose_Visceral_(Omentum)... [1] 8 8
3 Adrenal_Gland... NULL
4 Artery_Aorta... [1] 5 8
5 Artery_Coronary... NULL
6 Artery_Tibial... [1] 10  8
7 Bladder... NULL
8 Brain_Amygdala... NULL
9 Brain_Anterior_cingulate_cortex_(BA24)... NULL
10 Brain_Caudate_(basal_ganglia)... NULL
11 Brain_Cerebellar_Hemisphere... [1] 1 8
12 Brain_Cerebellum... [1] 2 8
13 Brain_Cortex... NULL
14 Brain_Frontal_Cortex_(BA9)... NULL
15 Brain_Hippocampus... [1] 1 8
16 Brain_Hypothalamus... [1] 2 8
17 Brain_Nucleus_accumbens_(basal_ganglia)... NULL
18 Brain_Putamen_(basal_ganglia)... NULL
19 Brain_Spinal_cord_(cervical_c-1)... NULL
20 Brain_Substantia_nigra... NULL
21 Breast_Mammary_Tissue... [1] 1 8
22 Cells_Cultured fibroblasts... NULL
23 Cervix_Ectocervix... NULL
24 Colon_Sigmoid... [1] 4 8
25 Colon_Transverse... [1] 1 8
26 Esophagus_Gastroesophageal_Junction... [1] 6 8
27 Esophagus_Mucosa... [1] 9 8
28 Esophagus_Muscularis... [1] 3 8
29 Heart_Atrial_Appendage... NULL
30 Heart_Left_Ventricle... [1] 1 8
31 Liver... NULL
32 Lung... [1] 3 8
33 Minor_Salivary_Gland... NULL
34 Muscle_Skeletal... [1] 3 8
35 Nerve_Tibial... [1] 2 8
36 Ovary... NULL
37 Pancreas... NULL
38 Pituitary... NULL
39 Prostate... NULL
40 Skin_Not_Sun_Exposed_(Suprapubic)... [1] 3 8
41 Skin_Sun_Exposed_(Lower_leg)... [1] 2 8
42 Small_Intestine_Terminal_Ileum... NULL
43 Spleen... NULL
44 Stomach... NULL
45 Testis... NULL
46 Thyroid... [1] 2 8
47 Uterus... NULL
48 Vagina... [1] 1 8
49 Whole_Blood... [1] 12  8
Removing NULL from GTEx = [1] 23
Merge annotations = [1] 86 11
Write TSV: 20.08-PHD3/age_bonf0.05_ann.tsv
Write RDS: 20.08-PHD3/age_bonf0.05_ann.rds
Job done: 2020-08-21 14:32:49 for 0.9 sec
```

Run `--hist` function to draw gene number histogram by tissues:

```CMD
Rscript gtex-exe.r --hist --geneage 20.08-PHD3/age_bonf0.05_ann.rds --out 20.08-PHD3
```
```
** Function age_histo start..
Read, 20.08-PHD3/age_bonf0.05_ann.rds = [1] 86 11
Gene n = [1] 22
Preparing histogram dataset... count tissue.. [1] 23
Write PNG: 20.08-PHD3/hist_bonf0.05.png

Job done: 2020-08-21 14:52:41 for 1.2 sec
```

Run `--heat` function to draw slope heatmap by tissues:

`ISSUE` There is a bug to save image.. See `GTEx heatmap.ipynb` and `gtex-exe.r`

```CMD
Rscript gtex-exe.r --heat --geneage 20.08-PHD3/age_bonf0.05_ann.rds --out 20.08-PHD3
```
```
** Function age_heat start..
Read, 20.08-PHD3/age_bonf0.05_ann.rds = [1] 86 11
Tissue common/specific genes:
Organ_n Gene_n
8      10      1
7       8      1
6       6      2
5       5      4
4       4      2
3       3      7
2       2      2
1       1      3
Write TSV: 20.08-PHD3/age_heatmap_bonf0.05.tsv

Count Gene-Tissue numbers = [1] 86 12
Gene N = 22

Organs_n = 23
Paste Gene name and Engsid... done
Spread Tissue-Age.Coef = [1] 22 25
Add organ list.. done
Write RDS: 20.08-PHD3/heatmap_bonf0.05_beta.rds

Prepare to matrix...
reorder.. row.. col.. tissue..
direction.. split.. convert.. done
heatmap dim = [1] 22 23
Draw PNG file: 20.08-PHD3/beta_organ_bonf0.05_over_1.png

Job done: 2020-08-21 16:56:59 for 1.8 sec
```


# Query with the gene list

Prepare input file `20.08-PHD3/input_22.tsv` by below format:

`<Sumbol> <Name> <Ensgid>`

mkdir data collecting folder

```bash
mkdir 20.08-PHD3
```

Run docker image for gene search in gwas & phewas database

```bash
docker run --rm -v '/ukb:/data' \
    kisudsoe/postgwas Rscript postgwas-exe.r \
    --utils gene \
    --base  /data/20.08-PHD3/input_22.tsv \
    --trait /data/db_gwas/gwas_phewas_ensgid_rsid_trait_pval_fill.tsv \
    --out   /data/20.08-PHD3
```
```
** Run function: utils.r/bash_script... Done
Read, /ukb/20.08-PHD3/input_22.tsv = [1] 22  4
Read, /ukb/db_gwas/gwas_phewas_ensgid_rsid_trait_pval_fill.tsv = [1] 534812      6
Query 22 ensgids, found # = [1] 152   6
Write TSV file: /ukb/20.08-PHD3/input_snp_71.tsv
Job done: 2020-08-20 03:09:36 for 2.4 sec
```

Using the result snp list file, move to [[Entry - SNP Rsid list]]