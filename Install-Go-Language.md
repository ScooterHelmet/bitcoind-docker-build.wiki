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
## Install Go (any linux-amd64 distro, or intel64-bit processor). 

Select a version stable binary version of Go and copy link address: https://go.dev/dl/
- In this example, `https://go.dev/dl/go1.18.2.linux-amd64.tar.gz`. 
```shell
curl -LO https://go.dev/dl/go1.18.2.linux-amd64.tar.gz && \
tar -xvf https://go.dev/dl/go1.18.2.linux-amd64.tar.gz && \
sudo mv go /usr/local
```  
-----
## Removing Go installed from binary file
```shell
sudo rm -rf /usr/local/go
```