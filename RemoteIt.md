# Requirements
- Ubuntu Server 22.04 LTS (64-bit server OS for arm64 architectures)
-----
## [Install RemoteIt](https://docs.remote.it/software/cli/overview)
- Note: remote.it is always free for non-commercial use and prototyping. Paid plans start as low as $2 per device per month. AWS pricing includes a 30-day free trial.
```shell
wget https://downloads.remote.it/cli/v1.8.0/remoteit_linux_armv6 && \
sudo mv remoteit_linux_armv6 /usr/bin/remoteit && \
chmod +x /usr/bin/remoteit && \
sudo remoteit agent install
```
