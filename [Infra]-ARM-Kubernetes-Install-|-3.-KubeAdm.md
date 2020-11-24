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

# 고가용성을 위해 master node를 여러개 생성 할 시
녀애 kubeadm init --pod-network-cidr "10.244.0.0/16" \
--control-plane-endpoint="<kubeadm init을 실행하는 마스터 노드 ip>" --upload-certs
```
![image](https://user-images.githubusercontent.com/57717799/97329184-247baa00-18ba-11eb-8e70-f153e47301b7.png)

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
![image](https://user-images.githubusercontent.com/57717799/97329444-6147a100-18ba-11eb-8ecf-222a17d3b269.png)


## 3. 마스터에서도 pod 생성 가능하게 설정
```bash
kubectl taint nodes --all node-role.kubernetes.io/master-
```
![image](https://user-images.githubusercontent.com/57717799/97329548-820ff680-18ba-11eb-9ee4-bb04829dd0dd.png)


## 4. Deploy Pod Network to Cluster

```bash

# flannel의 경우
sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml

# Calico 경우
curl https://docs.projectcalico.org/manifests/canal.yaml -O
kubectl apply -f canal.yaml
```
![image](https://user-images.githubusercontent.com/57717799/97329661-a1a71f00-18ba-11eb-87de-ca88bc5a9a08.png)

```bash
kubectl get pods --all-namespaces
kubectl get nodes -o wide
```
![image](https://user-images.githubusercontent.com/57717799/97329753-c00d1a80-18ba-11eb-81a1-271a17165cec.png)


## 5. Metallb
-  참고 https://metallb.universe.tf/installation/

```bash
kubectl edit configmap -n kube-system kube-proxy

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.4/manifests/namespace.yaml

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.9.4/manifests/metallb.yaml

kubectl create secret generic -n metallb-system memberlist --from-literal=secretkey="$(openssl rand -base64 128)"

kubectl get pods -n metallb-system
kubectl get pods -n metallb-system -o wide
```
![image](https://user-images.githubusercontent.com/57717799/97329818-d31fea80-18ba-11eb-95f0-bc8702b2717f.png)

```bash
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
![image](https://user-images.githubusercontent.com/57717799/97329908-eb900500-18ba-11eb-89bb-4c6268fb3cc3.png)


## 6. Worker 등록
```bash
# flannel의 경우
kubeadm join 10.0.10.51:6443 --token gww8r6.r4nbpaz9hv7y3hj1 --discovery-token-ca-cert-hash sha256:53b634202f296fd2244c94f92821a9bf3fe6d2ec926df3c1da123248f33a6adf

# Calico
kubeadm join 192.168.0.25:6443 --token xddbd3.cjvxy7kzeq6pwumg \
    --discovery-token-ca-cert-hash sha256:672d63ac6d41612b83cb9731d399d345d005acea0bed338dc80d668d56443772
```
![image](https://user-images.githubusercontent.com/57717799/97330022-0f534b00-18bb-11eb-818e-d5f80a7ca659.png)

## 7. 확인
```bash
kubectl get nodes
```

![image](https://user-images.githubusercontent.com/57717799/97330261-5ccfb800-18bb-11eb-8e72-6f535a597cf6.png)