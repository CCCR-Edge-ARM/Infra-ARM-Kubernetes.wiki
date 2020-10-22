# 3. KubeAdm


## 1. 스왑 설정 변경

```bash
sudo swapoff –a

# 마스터 노드
sudo hostnamectl set-hostname master

# 워커 노드
sudo hostnamectl set-hostname worker
```

## 2. kubeadm을 통한 마스터 등록

```bash
# 마스터에서 동작
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## 3. kubeadm을 통한 워커 등록
```bash
kubeadm join 10.0.10.51:6443 --token gww8r6.r4nbpaz9hv7y3hj1 --discovery-token-ca-cert-hash sha256:53b634202f296fd2244c94f92821a9bf3fe6d2ec926df3c1da123248f33a6adf
```

## 4. 동작 확인
```bash
kubectl get nodes
```

## 4. Deploy Pod Network to Cluster

```bash
sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

kubectl get pods --all-namespaces
```



