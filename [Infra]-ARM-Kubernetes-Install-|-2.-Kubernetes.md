# 2. Kubernetes

## 1. Kubernetes 저장소 등록 및 설치

- 참고 사이트 : https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

sudo sysctl --system
```
![image](https://user-images.githubusercontent.com/57717799/97327579-73284480-18b8-11eb-9f95-6a24eca99b67.png)


_- kubeadm : the command to bootstrap the cluster._

_- kubelet : the component that runs on all of the machines in your cluster and does things like starting pods and containers._

_- kubectl : the command line util to talk to your cluster._


```bash
sudo apt-get update -y 

curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

apt-get update -y

apt-get install -y kubelet 
apt-get install -y kubeadm 
apt-get install -y kubectl

sudo apt-mark hold kubelet kubeadm kubectl

kubeadm version
```

![image](https://user-images.githubusercontent.com/57717799/97328578-81c32b80-18b9-11eb-875d-e7aa09f2be6c.png)
