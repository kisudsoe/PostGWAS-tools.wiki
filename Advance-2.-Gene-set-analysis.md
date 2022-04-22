Before you start enrichment analysis, you should check your results are produced from the latest `run-analysis.sh` bash file.

# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```


# 2-1. GTEx/DICE gene expression data 

## Prepare gene list from eQTL data

* From postgwas program generated `genome_tsv/gtex-signif_#.tsv` file, you can extract Ensgid list.
* Prepare a tab delimited text file including `<Ensgid>` column with/without annotation(s).

## Heatmap for GTEx/DICE TPM data

To select high-expressed genes from gene expression patterns, you can draw a heatmap by running the below command function:

* If the **--Ensgid** file has annotations, you can set **--annotate** as `TRUE`. Default is `FALSE`.
* Select DBs at **--db_name** option between `gtex` / `dice`.
* For heatmap colors, set **--col_range** option. For example, `-1,1,3,5` for black, cornflowerblue, yellow, and red colors, respectively.
* For hClust criteria, set **--clust_cut** option. For example, `7,7` for row cluster cut and column cluster cut, respectively.
* For plot width and height, set **--wh_size** option. For example, `15,15` for width and height sizes (inches), respectively.
* For plot format, set **--file_ext** option between `png` / `svg`.

```{bash}
Rscript src/gene_analysis.r --heatmap \
    --ensgid    data/eqtl_genes_58.txt \
    --db_name   gtex \
    --db_path   db_gwas/gene_tpm \
    --col_range -1,1,3,5 \
    --clust_cut 7,7 \
    --wh_size   15,15 \
    --file_ext  svg \
    --out       data/heatmap
```
```
** Run heatmap function in gene_analysis.r **

Input genes = 58
Read TPM data: gtex = [1] 56200    56
Extract TPM data = [1] 57 54
* Heatmap will not include genes, ENSG00000264198
Set columns -> done
After remove NA from TPM = [1] 57 54
Annot data = [1] 57  1
* Set configurations -> done
* Draw heatmap: data/genes/eqtl_genes_58-gtex.svg

Job done for 11.8 sec
```

![](https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/eqtl_genes_58-gtex.svg)


Generate heatmap for DICE 

```{bash}
Rscript src/gene_analysis.r --heatmap \
    --ensgid    data/hic_eqtl_gene_80.tsv \
    --annotate  FALSE \
    --db_name   dice \
    --db_path   db_gwas/gene_tpm \
    --col_range -1,1,2,3 \
    --clust_cut 4,9.5 \
    --wh_size   8,18 \
    --file_ext  png \
    --out       data/heatmap
```
```
** Run heatmap function in gene_analysis.r **

  Input genes = 80
  Read TPM data: dice = [1] 57773    17
  Extract TPM data = [1] 79 15
  * Heatmap will not include gene(s), ENSG00000276778
  Set columns -> done
  After remove NA from TPM = [1] 77 15
  * Genes have NA values, ENSG00000225765_AC068535.3
  * Genes have NA values, ENSG00000230971_AC005703.3
  Annot data = [1] 77  2
  * Show annotations = FALSE
  * Set configurations -> done
  * Draw heatmap: h1 -> done
  * data/hic_eqtl_gene_80-dice.svg
```

<img src="https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/hic_eqtl_gene_80-dice.png" width="50%;" />


# 2-2. Heatmap for eQTL slope table

From the `genome_tsv/summary_bed_gtex_slope_pivot.tsv`, you can draw a heatmap by running below command function:

* `Optional` For filter genes by Ensgid, add **--filt_gene** option with path of tab delimited text file including `<Engsid>` column.

```{bash}
Rscript src/gene_analysis.r --slope \
    --slope_table data/genome_tsv/summary_bed_gtex_slope_pivot.tsv \
    --wh_size     11,14 \
    --file_ext    png \
    --out         data/heatmap

Rscript src/gene_analysis.r --slope \
    --slope_table $WORKDIR/test_summary_bed_gtex_slope_pivot.tsv \
    --filt_gene   $WORKDIR/hic_eqtl_gene_30.tsv \
    --wh_size     11,7 \
    --file_ext    png \
    --out         $WORKDIR
```
```
** Run gtex_slope function in gene_analysis.r **

  Input data/genome_tsv/test_summary_bed_gtex_slope_pivot.tsv = [1] 63 48
  Input data/hic_eqtl_gene_30.tsv = [1] 30
  Filter by ensgid = [1] 30 48
  Extract slopes -> Set row names -> done
  Arrange: rows -> columns -> done
  Set heatmap configures -> done
  Draw heatmp: data/heatmap/test_summary_bed_gtex_slope_pivot-test_summary_bed_gtex_slope_pivot-slope.png

Job done: 2022-02-15 04:15:31 for 3 sec
```

<img src="https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/summary_bed_gtex_slope_pivot-gene_30-slope.png" width="75%;" />


# 2-3. Gene overrepresentation test

Prepare Entrez Gene IDs from Ensgid/Symbol/RefGeneID.

* `--f_ids Input_ids.txt` includes ids without column name.
* `--id_type`: Choose among [ensembl_gene_id/gene_symbol/refseq_id].
* `--out`: out_dir/filename_without_extension

```bash
Rscript src/gene_analysis.r --conv2Entrez \
    --f_ids dir_path/Input_ids.txt \
    --id_type ensembl_gene_id \
    --out out_dir/filename_without_extension
```

Run gene overrepresentation tests on GO/KEGG/MsigDB/Mesh

* `--f_entrez EntrezGeneID.txt` includes Entrez Gene IDs without column name.
* `--pvalCut`: Set p-value cutoff threshold.
* `--padjust`: Choose among [fdr/bonferroni/...].
* `--out`: out_dir/filename_without_extension

```bash
Rscript src/gene_analysis.r --run_overrep \
    --f_entrez dir_path/EntrezGeneID.txt \
    --pvalCut 0.05 \
    --padjust fdr \
    --out out_dir/filename_without_extension
```


# 2-4. LocusZoom plot for GTEx eQTL

Once you selected the best candidates, You can draw a locusZoom plot for GTEx eQTL(s).

* `--db_path`: You need to download [gtex_eqtl_metal.db.gz](https://seungsoo.s3.amazonaws.com/Public/gtex_eqtl_metal.db.gz), unzip, and put the path at this option, required.
* `--lz_path`: Path for locusZoom program.
* `--ensgid`: Ensgid for extracting METAL data from GTEx eQTL, required.
* `--refsnp`: Rsid for reference SNP, required.
* `--add_refsnps`: [Rsid1,Rsid2,...] Additional Rsid(s) for locusZoom plot, optional.
* `--tissue`: GTEx tissue name, required.
* `--pop`: Population for LD data, default: EUR. See the list at https://genome.sph.umich.edu/wiki/LocusZoom_Standalone#Specifying%20LD%20source/population/build
* `--source`: Folder name for LD data, default: 1000G_March2012. See the list at https://genome.sph.umich.edu/wiki/LocusZoom_Standalone#Specifying%20LD%20source/population/build
* `--out`: Target directory for output files, required. This function will generate tissue folder.

```bash
Rscript gene_analysis.r --locuszoom \
    --db_path data/GTEx_Analysis_v8_eQTL \
    --lz_path data/locuszoom/bin \
    --ensgid ENSG00000117245 \
    --refsnp rs646786 \
    --add_refsnps rs609880,rs10916855 \
    --tissue Brain_Caudate_basal_ganglia \
    --pop EUR \
    --source 1000G_March2012 \
    --out data/lzplot
```

If you want to change lz plot options (e.g., --flank, etc.) in manual, run below code.

* See details at https://genome.sph.umich.edu/wiki/LocusZoom_Standalone

```bash
cd data/lzplot # You should locate at working directory
python2 data/lz_path/locuszoom \
    --metal data/lzplot/gtex_ENSG00000122477_Brain_Cerebellum.metal \
    --refgene LRRC39 \
    --refsnp rs11166389 \
    --flank 200kb \
    --pop EUR \
    --build hg19 \
    --source 1000G_March2012
```

<img src="https://github.com/kisudsoe/PostGWAS-tools/blob/master/img/lz-rs646786.png" width="85%;" />
