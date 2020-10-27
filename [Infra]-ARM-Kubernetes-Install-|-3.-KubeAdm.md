# 3. KubeAdm


## 1. 스왑 설정 변경

```bash
sudo swapoff –a
```
![image](https://user-images.githubusercontent.com/57717799/97329021-f1d1b180-18b9-11eb-86a3-9efc81d7e8a2.png)

## 2. 노드의 호스트 설정
```
# 마스터 노드
sudo hostnamectl set-hostname master

# 워커 노드
sudo hostnamectl set-hostname worker
```

## 3. Master 등록

```bash

# flannel의 경우
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# Calico의 경우
sudo kubeadm init --pod-network-cidr=192.168.0.0/16

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# 마스터에서도 pod 생성 가능하게 설정
kubectl taint nodes --all node-role.kubernetes.io/master-
```

## 3. 동작 확인
```bash
kubectl get nodes
```

## 4. Deploy Pod Network to Cluster

```bash

# flannel의 경우
sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

# Calico 경우
curl https://docs.projectcalico.org/manifests/canal.yaml -O
kubectl apply -f canal.yaml

kubectl get pods --all-namespaces
kubectl get nodes -o wide
```

## 5. Metallb
-  참고 https://metallb.universe.tf/installation/

```bash
kubectl edit configmap -n kube-system kube-proxy

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.4/manifests/namespace.yaml

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.4/manifests/metallb.yaml

kubectl create secret generic -n metallb-system memberlist --from-literal=secretkey="$(openssl rand -base64 128)"

kubectl get pods -n metallb-system
kubectl get pods -n metallb-system -o wide

vi metallb-config.yaml
>
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: metallb-system
  name: config
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 192.168.72.102-192.168.72.103

kubectl apply -f metallb-config.yaml

kubectl get services

```


## 6. Worker 등록
```bash
kubeadm join 10.0.10.51:6443 --token gww8r6.r4nbpaz9hv7y3hj1 --discovery-token-ca-cert-hash sha256:53b634202f296fd2244c94f92821a9bf3fe6d2ec926df3c1da123248f33a6adf

kubectl get nodes
```
