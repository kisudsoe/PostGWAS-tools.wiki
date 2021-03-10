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

* [db_gwas.zip](https://drive.google.com/file/d/1zXA5oZ5FJus2SKATgQXMMrmAesfaaiyY/view?usp=sharing): see details of [[db_gwas]]
* Uncompress and place the db files into your project folder.

## In Linux:

Using pip gdown function, [See post](https://medium.com/@acpanjan/download-google-drive-files-using-wget-3c2c025a8b99)

```bash
yum -y install python-pip
pip install gdown --user
gdown https://drive.google.com/uc?id=1zXA5oZ5FJus2SKATgQXMMrmAesfaaiyY
```

Unzip the file

```bash
mkdir db_gwas
unzip -d db_gwas db_gwas.zip
```