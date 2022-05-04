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
## [Install minikube](https://minikube.sigs.k8s.io/docs/start/)
```shell
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64 && \
sudo install minikube-linux-arm64 /usr/local/bin/minikube
```

## [Install Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)
```shell
sudo apt update && \
sudo apt install apt-transport-https ca-certificates curl software-properties-common && \
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg && \
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null && \
sudo apt update && \
apt-cache policy docker-ce && \
sudo apt install docker-ce && \
sudo systemctl status docker
```

## Executing the docker command without sudo
```shell
sudo usermod -aG docker ${USER} && \
su - ${USER}
```
**enter user's password**
```shell
groups
```

### Skaffold is ready
<img width="70%" src="https://skaffold.dev/images/architecture.png"/>