# Install Docker

* [Docker for Windows Pro/Mac OS/Linux](https://docs.docker.com/get-docker/)
* [Docker toolbox for Windows Home](https://docs.docker.com/toolbox/toolbox_install_windows/)

## Setting a Share folder on Docker toolbox

`ISSUE` Docker toolbox - Mount local volume to container, Ref: https://headsigned.com/posts/mounting-docker-volumes-with-docker-toolbox-for-windows/

In Oracle VM Virtual Box Manager -> Settings (default machine) -> Shared Folders -> Add new shared folder.

* Don't forget to check `Auto-mount` and `Make Permanent` options

Example: Transient Folders `C:\Users\kisud\OneDrive\Suh's Lab\Postgwas_v3` path named as `Postgwas_v3`

```CMD
docker-machine restart # Run first time only

# option 1: Run postgwas-env image
docker run -it -v "C:\Users\kisud\OneDrive\Suh's Lab\Postgwas_v3:/postgwas/data" ^
  kisudsoe/postgwas-env:latest ^
  /bin/bash

# option 2: Run postgwas image
docker run -it -v "C:\Users\kisud\OneDrive\Suh's Lab\Postgwas_v3:/postgwas/data" ^
  kisudsoe/postgwas:latest ^
  /bin/bash
```


## Check Docker version

```bash
dockerd
docker version
```

`ISSUE` If you got a message, `Is the docker daemon running?`, run these codes in bash:
```bash
sudo systemctl start docker
sudo service docker start
```


# Download Docker image

```Bash
docker pull kisudsoe/postgwas:latest
```

## In Windows:

Download `db_gwas.zip`: DB files from google drive share point:

* [db_gwas.zip](https://drive.google.com/file/d/1D6CVKi7-83a-g6Gd8X0UhVrYHCcph-wl/view?usp=sharing): see details of [[postGWAS DBs]]
* Uncompress and place the db files into your project folder.

## In Linux:

Using pip gdown function, Ref: https://medium.com/@acpanjan/download-google-drive-files-using-wget-3c2c025a8b99

```bash
yum -y install python-pip
pip install gdown --user
gdown https://drive.google.com/uc?id=1D6CVKi7-83a-g6Gd8X0UhVrYHCcph-wl
```

Unzip the file

```bash
mkdir db_gwas
unzip -d db_gwas db_gwas.zip
```