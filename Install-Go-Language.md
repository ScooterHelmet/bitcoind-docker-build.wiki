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
## Install Go (potential use-case w/linux containers). 

Select a version stable binary version of Go and copy link address: https://go.dev/dl/
- In this example, `https://go.dev/dl/go1.18.2.src.tar.gz`. 
```shell
curl -LO https://go.dev/dl/go1.18.2.src.tar.gz && \
sudo tar -C /usr/local -xzf go1.18.2.src.tar.gz && \
export GOROOT=/usr/local/go && \
export GOPATH=$HOME/go && \
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH && \
source ~/.bashrc && \
go version
```  
-----
## Removing Go installed from binary file
```shell
sudo rm -rf /usr/local/go
```