# Create Kubernetes Resource

### 데이터 베이스 리소스 생성
- DB 운용을 위한 레플리카셋 생성 파일
- db-rs.yml
```yaml
apiVersion: apps/v1

# ReplicaSet으로 Pod 생성
# Label - app: db
kind: ReplicaSet
metadata:
  name: db
  labels:
    app: db
spec:
  replicas: 1
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
      - name: db

        # 컨테이너 이미지 : mariadb:10.5
        image: mariadb:10.5

        # 환경변수 입력
        env:
        - name: MYSQL_ALLOW_EMPTY_PASSWORD
          value: "1"
        - name: MYSQL_DATABASE
          value: "armtong_proj"
        - name: MYSQL_USER
          value: "stack"
        - name: MYSQL_PASSWORD
          value: "stack"

        # 컨테이너 포트 지정
        ports:
        - name: dbport
          containerPort: 3306

        # 컨테이너 리소스 지정 (Openstack과 비교를 위해 리소스를 동일하게 반영)
        resources:
          requests:
            # CPU : 4
            cpu: "4"
            # 4096MB = 3906.25MiB
            memory: "3906.25Mi"

        # db내용 저장을 위한 볼륨 생성
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
          subPath: mysql
          
      # db볼륨이 저장될 장소 (worker node : /root/data)
      volumes:
      - name: data
        hostPath:
          path: /root/data
```

- DB 연결을 위한 서비스(로드밸런서) 생성 파일
- db-lb.yml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-lb
  labels:
    app: db
spec:

  # 서비스 타입 : LoadBalancer
  type: LoadBalancer

  # 매치할 파드 Label 선택
  selector:
    app: db

  # 포트 설정
  ports:
  - port: 3306
    targetPort: 3306
```

- 리소스 생성
```bash
# 레플리카셋 생성
$ kubectl create -f db-rs.yml

# 서비스(로드밸런서) 생성
$ kubectl create -f db-lb.yml
```

### 데이터 베이스 리소스 생성
- Web 운용을 위한 레플리카셋 생성 파일
- web-rs.yml
```yaml
apiVersion: apps/v1

# ReplicaSet으로 Pod 생성
# Label - app: web
kind: ReplicaSet
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web

        # 컨테이너 이미지 : mariadb:10.5
        image: dnjswo890/web:2.0

        # 컨테이너 포트 지정
        ports:
        - name: webport
          containerPort: 8080

        # 컨테이너 리소스 지정 (Openstack과 비교를 위해 리소스를 동일하게 반영)
        resources:
          requests:
            # CPU : 4
            cpu: "4"
            # 4096MB = 3906.25MiB
            memory: "3906.25Mi"
```

- Web 연결을 위한 서비스(로드밸런서) 생성 파일
- web-lb.yml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
  labels:
    app: web
spec:

  # 서비스 타입 : LoadBalancer
  type: LoadBalancer

  # 매치할 파드 Label 선택
  selector:
    app: web
    
  # 포트 설정
  ports:
  - port: 8080
    targetPort: 8080
```

- 리소스 생성
```bash
# 레플리카셋 생성
$ kubectl create -f web-rs.yml

# 서비스(로드밸런서) 생성
$ kubectl create -f web-lb.yml
```
