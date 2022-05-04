# Requirements
- Ubuntu Server 22.04 LTS (64-bit server OS for arm64 architectures)

-----
## [Install Skaffold for Linux ARMv8 (arm64)](https://skaffold.dev/docs/install/)
```shell
curl -Lo skaffold https://storage.googleapis.com/skaffold/releases/latest/skaffold-linux-arm64 && \
sudo install skaffold /usr/local/bin/
```
-----
## [Install kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)
```shell
sudo apt-get update && \
sudo apt-get install -y apt-transport-https ca-certificates curl && \
sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg && \
echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list && \
sudo apt-get update && \
sudo apt-get install -y kubectl
```
----- 
## [Install docker](https://linux-packages.com/ubuntu-jammy-jellyfish/package/docker)  
-----
## [Install minikube](https://minikube.sigs.k8s.io/docs/start/)
```shell
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64 && \
sudo install minikube-linux-arm64 /usr/local/bin/minikube
```