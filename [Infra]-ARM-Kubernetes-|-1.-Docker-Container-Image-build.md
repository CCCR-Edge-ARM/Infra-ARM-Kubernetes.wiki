# Dockerfile로 Docker Container Image 빌드

### Dockerfile 및 실행파일
- Dockerfile : Docker Image를 만들기 위한 설정 파일. 설정된 내용대로 Docker Image를 빌드 가능

- Dockerfile
```txt
# 베이스 이미지 : Ubuntu:18.04
FROM ubuntu:18.04

# openjdk 11, gradle 6.6.1 저장소 추가
RUN apt update
RUN add-apt-repository ppa:openjdk-r/ppa -y
RUN add-apt-repository ppa:cwchien/gradle -y
RUN apt update

# openjdk 11, gradle 6.6.1 설치 (현재버전 6.7)
RUN apt install openjdk-11-jdk -y
RUN apt install gradle -y

# 작업위치 설정 : /root
WORKDIR /root/
# Spring boot 파일 추가 
ADD armtong/ /root/armtong
# 스프링부트 실행 쉘 스크립트 추가
ADD entrypoint.sh run.sh
# 스프링부트 실행 쉘 스크립트 실행파일 권한 추가
RUN chmod 775 run.sh

# 작업위치 설정 : /root/armtong/cccr_temperatureMonitoringService_2020
WORKDIR /root/armtong/cccr_temperatureMonitoringService_2020
# 웹 서비스 빌드 (6.6.1 버전으로 빌드)(오류 발생 방지를 위해 gradle build 5번 실행)
RUN ./gradlew wrapper --gradle-version 6.6.1 build
RUN ./gradlew wrapper --gradle-version 6.6.1 build
RUN ./gradlew wrapper --gradle-version 6.6.1 build
RUN ./gradlew wrapper --gradle-version 6.6.1 build
RUN ./gradlew wrapper --gradle-version 6.6.1 build

# 스프링 부트 실행 쉘 스크립트를 엔트리 포인트로 지정
ENTRYPOINT ["run.sh"]
```

- Docker Image에서 사용할 Entrypoint 쉘스크립트

- entrypoint.sh
```shell
#!/bin/bash

# 스프링 부트 실행
exec java -jar /root/armtong/cccr_temperatureMonitoringService_2020/build/libs/armtong-0.0.1-SNAPSHOT.jar
```

### Image 빌드 실행
- Image 빌드 실행
```bash
# docker build --tag 리포지토리:태그

$ docker build --tag dnjswo890/web:1.0
```
