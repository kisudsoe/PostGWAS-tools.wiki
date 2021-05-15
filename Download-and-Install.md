# 1. Install Docker

* [Docker desktop for Windows/Mac OS/Linux](https://docs.docker.com/get-docker/)

## Check Docker version

```bash
dockerd
docker version
```

`ISSUE` If you got a message, `Is the docker daemon running?`, run docker in windows/mac or run these codes in linux bash:
```bash
sudo systemctl start docker
sudo service docker start
```


# 2. Download Docker image

```Bash
docker pull kisudsoe/postgwas:latest
```


# 3. Download database files

## In Windows/Mac:

Download `db_gwas.zip`: DB files from google drive share point.

* [db_gwas.zip](https://seungsoo.s3.amazonaws.com/Public/db_gwas.zip): see details of [[db_gwas]]
* Uncompress and place the db files into your project folder.

## In Linux:

Download ZIP compressed file

```bash
cd /your/working/directory
wget https://drive.google.com/uc?id=1zXA5oZ5FJus2SKATgQXMMrmAesfaaiyY
```

Unzip the file

```bash
mkdir db_gwas
unzip -d db_gwas db_gwas.zip
```