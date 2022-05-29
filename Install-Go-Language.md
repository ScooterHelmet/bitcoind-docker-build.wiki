# Ubuntu Server 22.05 LTS

## Install Go (getting started on localhost). 
```shell
sudo apt install golang-go
```
-----
## Install Go (recommended for linux containers). 
```shell
wget https://golang.org/dl/go1.18.linux-amd64.tar.gz && \
sudo tar -xf go1.18.1.linux-amd64.tar.gz -C /usr/local && \
sudo vim /etc/profile
```  
Edit the file and add: `export PATH=$PATH:/home/go`