# Requirements
- Ubuntu Server 22.04 LTS (64-bit server OS for arm64 architectures)
- Raspberry Pi
-----
## [Install Skaffold for Linux ARMv8 (arm64)](https://skaffold.dev/docs/install/)
```shell
curl -Lo skaffold https://storage.googleapis.com/skaffold/releases/latest/skaffold-linux-arm64 && \
sudo install skaffold /usr/local/bin/
```
-----
## [Install kubectl](https://linux-packages.com/ubuntu-jammy-jellyfish/package/kubernetes)   
## [Install docker](https://linux-packages.com/ubuntu-jammy-jellyfish/package/docker)  
-----
[Install minikube](https://minikube.sigs.k8s.io/docs/start/)
```shell
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64 && \
sudo install minikube-linux-arm64 /usr/local/bin/minikube
```