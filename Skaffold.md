# Requirements
- Ubuntu Server 22.04 LTS (64-bit server OS for arm64 architectures)
- Raspberry Pi
-----
Install Skaffold for Linux ARMv8 (arm64)
```shell
curl -Lo skaffold https://storage.googleapis.com/skaffold/releases/latest/skaffold-linux-arm64 && \
sudo install skaffold /usr/local/bin/
```
-----
Download the latest stable release of kubectl and respective checksum file, then validate
```shell
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" && \
curl -LO "https://dl.k8s.io/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256" && \
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```
Install kubectl 
```shell
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`
```
-----
https://minikube.sigs.k8s.io/docs/start/