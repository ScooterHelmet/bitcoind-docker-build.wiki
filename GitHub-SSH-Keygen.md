## GitHub
With the public key copied, log into GitHub and go to your account settings. A link exists for SSH and GPG keys. Click on this link, add a GitHub SSH key, paste the value of the public key into the appropriate field, and give your key a creative name. After this step is performed, you will be able to perform a GitHub clone with SSH keys in Git.
```shell
ssh-keygen -o -t rsa -C “ssh@github.com” && \
cat ~/.ssh/id_rsa.pub
```