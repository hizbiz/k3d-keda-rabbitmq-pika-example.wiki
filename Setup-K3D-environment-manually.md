## Preconditon
Assuming we have an [Ubuntu](https://ubuntu.com/) 20.04+ environment as our starting point. If you don't have, you will have to install it manually or use our multipass template to create it automatically.

## Steps to setup [K3D](https://k3d.io/) environment
### 1. Install required packages
```bash
sudo apt update && sudo apt install -y ca-certificates curl gnupg lsb-release software-properties-common
```

### 2. Install [Docker and Docker Compose](https://docs.docker.com/get-started/overview/)
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
# It is recommened to add your user name to docker group so you don't have to prefix sudo to each docker command you enter
sudo usermod -aG docker <your-user-name>
```

### 3. Install [kubectl](https://kubernetes.io/docs/reference/kubectl/kubectl/)
```bash
sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update && sudo apt install -y kubectl
# auto-completion
kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl
```

### 4. Install [Helm](https://helm.sh/)
```bash
curl https://baltocdn.com/helm/signing.asc | sudo gpg --dearmor -o /usr/share/keyrings/helm.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt update && sudo apt install -y helm
# auto-completion
helm completion bash | sudo tee /etc/bash_completion.d/helm
```
Add a couple of [Helm](https://helm.sh/) repositories we will use later.
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add kedacore https://kedacore.github.io/charts
helm repo update
```

### 5. Install [K3D](https://k3d.io/)
```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
# auto-completion
k3d completion bash | sudo tee /etc/bash_completion.d/k3d
```

### 6. Verify the environment
Now it is time we try out the tools we have installed and play with our [K3D](https://k3d.io/) [kubernetes](https://kubernetes.io/) development/test environment.

- Try out [docker](https://www.docker.com/)
```bash
docker
```
check the output to see how to use the tool.

- Try out [docker compose](https://docs.docker.com/compose/)
```bash
docker compose
```
check the output to see how to use the tool.

- Try out [kubectl](https://kubernetes.io/docs/reference/kubectl/kubectl/)
```bash
kubectl
```
check the output to see how to use the tool.

- Try out [Helm](https://helm.sh/)
```bash
helm
```
check the output to see how to use the tool.


- Try out [K3D](https://k3d.io/)
```bash
k3d
```
check the output to see how to use the tool.

- Create a [K3D](https://k3d.io/) [kubernetes](https://kubernetes.io/) cluster
```bash
k3d cluster create test
```
Check the output to see cluster *test* is created.

```bash
k3d cluster ls
```
Check the output to see cluster *test* is listed.
Let's use [kubectl](https://kubernetes.io/docs/reference/kubectl/kubectl/) to verify the newly created cluster
```bash
kubectl cluster-info
```

delete the cluster *test*.
```bash
k3d cluster delete test
```
Check the output to see cluster *test* is deleted.

Congratulation! if you have come so far, you have a [K3D](https://k3d.io/) [kubernetes](https://kubernetes.io/) develop/test environment.