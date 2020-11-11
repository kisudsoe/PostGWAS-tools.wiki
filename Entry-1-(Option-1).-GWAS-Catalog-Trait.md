# For example

GWAS Catalog download files:
1. EFO_0003917-premature_birth.tsv
2. EFO_0006917-spontaneous_preterm_birth.tsv
3. MONDO_0012511-preterm_premature_rupture_of_the_membranes.tsv

`Note` Remove spaces in the file name.


# Generating pivot tables

Generating summary tables for EFO_0003917.

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas ^
  Rscript postgwas-exe.r ^
  --gwas trait gene study ^
  --base /data/20.08-Preterm_birth/gwascatalog/EFO_0003917-premature_birth.tsv ^
  --out  /data/20.08-Preterm_birth/gwascatalog
```

Generating summary tables for EFO_0006917.

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas ^
  Rscript postgwas-exe.r ^
  --gwas trait gene study ^
  --base /data/20.08-Preterm_birth/gwascatalog/EFO_0006917-spontaneous_preterm_birth.tsv ^
  --out  /data/20.08-Preterm_birth/gwascatalog
```

Generating summary tables for MONDO_0012511.

```CMD
docker run --rm -v "your\project\folder\path:/data" ^
  kisudsoe/postgwas ^
  Rscript postgwas-exe.r ^
  --gwas trait gene study ^
  --base /data/20.08-Preterm_birth/gwascatalog/MONDO_0012511-preterm_premature_rupture_of_the_membranes.tsv ^
  --out  /data/20.08-Preterm_birth/gwascatalog
```

Move to [[Entry 3. SNP Rsid list]]