# 1. Docker 

## 1. 기본 패키지 설치

- 참고 사이트 : https://docs.docker.com/engine/install/ubuntu/

```bash
sudo apt-get update -y
sudo apt-get install -y curl
sudo apt-get install -y apt-transport-https
sudo apt-get install -y ca-certificates
sudo apt-get install -y gnupg-agent
sudo apt-get install -y software-properties-common
sudo apt-get install -y gnupg2
```
![image](https://user-images.githubusercontent.com/57717799/97326964-dd8cb500-18b7-11eb-8c05-7a6c00ea3564.png)

## 2. docker 저장소 등록 및 다운로드

``` bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo apt-key fingerprint 0EBFCD88
```
![image](https://user-images.githubusercontent.com/57717799/97327105-fac18380-18b7-11eb-9987-6de0bc6fa441.png)

```
# AMD의 경우
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# ARM의 경우
sudo add-apt-repository "deb [arch=arm64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

sudo apt-get update -y
sudo apt-get install -y docker-ce 
sudo apt-get install -y docker-ce-cli 
sudo apt-get install -y containerd.io

```
![image](https://user-images.githubusercontent.com/57717799/97327433-4c6a0e00-18b8-11eb-980d-c24202efccce.png)

```bash
# cgroup을 systemd로 변경
cat > /etc/docker/daemon.json <<EOF
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF

```
![image](https://user-images.githubusercontent.com/57717799/97327579-73284480-18b8-11eb-9f95-6a24eca99b67.png)

```bash

mkdir -p /etc/systemd/system/docker.service.d

systemctl daemon-reload
systemctl restart docker
sudo systemctl enable docker

docker info | grep -i cgroup

```

## 3. docker 동작 확인

```bash
sudo docker run hello-world
```