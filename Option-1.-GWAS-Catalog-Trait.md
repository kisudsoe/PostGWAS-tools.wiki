# For example

GWAS Catalog download files:
1. EFO_0003917-premature_birth.tsv
2. EFO_0006917-spontaneous_preterm_birth.tsv
3. MONDO_0012511-preterm_premature_rupture_of_the_membranes.tsv

`Note` Remove spaces in the file name.

# Run docker container

Run the latest "kisudsoe/postgwas" docker container. You will work on this environment for this analysis.

```CMD
docker pull kisudsoe/postgwas:latest # Update to latest image
docker run -it --rm -v "your\project\folder\path:/data" kisudsoe/postgwas
```

# Generating pivot tables

[Scenario 1] Generating summary tables for EFO_0003917.

```bash
Rscript postgwas-exe.r \
  --gwas trait snp study \
  --base /data/20.08-Preterm_birth/gwascatalog/EFO_0003917-premature_birth.tsv \
  --out  /data/20.08-Preterm_birth/gwascatalog
```
```text
** Run function generate_pivot in gwas_catalog.r:
.] = [1] 330  38   

** Run trait_pivot:
`summarise()` has grouped output by 'SNPS', 'MAPPED_GENE'. You can override using the `.groups` argument.
`summarise()` has grouped output by 'SNPS'. You can override using the `.groups` argument.
Write study pivot: /data/gwas/EFO_0003917-premature_birth_trait.tsv

** Run snp_pivot:
`summarise()` has grouped output by 'SNPS'. You can override using the `.groups` argument.
Write snp pivot: /data/gwas/EFO_0003917-premature_birth_snp.tsv

** Run study_pivot:
Write traits pivot: /data/gwas/EFO_0003917-premature_birth_study.tsv
Job done: 2021-06-10 18:03:28 for 0.5 sec
```

[Scenario 2] Generating summary tables for multiple traits at `/data/20.08-Preterm_birth/gwascatalog` folder.

```bash
Rscript postgwas-exe.r \
  --gwas trait snp study \
  --base /data/20.08-Preterm_birth/gwascatalog \
  --out  /data/20.08-Preterm_birth/gwascatalog
```

Move to [[Entry - SNP Rsid list]]