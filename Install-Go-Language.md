# Ubuntu Server 22.05 LTS

## Install Go (getting started on localhost). 
```shell
sudo apt install golang-go
```

## Removing Go installed from Ubuntu 22.04
```shell
sudo apt remove --autoremove golang-go
```
-----
## Install Go (recommended for linux containers). 
```shell
wget https://golang.org/dl/go1.18.linux-amd64.tar.gz && \
sudo tar -xf go1.18.1.linux-amd64.tar.gz -C /usr/local && \
sudo vim /etc/profile
```  
Edit this file (advanced tip: use `sed`)
- Replace: `export PATH=$PATH:/home/go` with `export PATH=$PATH:/usr/local.go/bin`  
Save the file and execute the commands 
```shell
source.profile && \
go version
```
-----
## Removing Go installed from binary file
```shell
sudo rm -rf /usr/local/go
```