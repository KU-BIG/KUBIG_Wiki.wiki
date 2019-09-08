# 1. Docker 설명
[초보를 위한 도커 안내서 - 도커란 무엇인가?](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)
  
[이상수님 슬라이드 : 이제는, 딥러닝 개발환경도 Docker로 올려보자!!](http://moducon.kr/2018/wp-content/uploads/sites/2/2018/12/leesangsoo_slide.pdf)

[Docker를 활용한 deep learning 개발 환경 구축](http://haanjack.github.io/docker/2017/12/01/nvidia-docker-ngc.html)

# 2. Docker 설치

[초보를 위한 도커 안내서 - 설치하고 컨테이너 실행하기](https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html)  

[Pytorch/Tensorflow를 위한 Docker 시작하기](https://www.quantumdl.com/entry/PyTorchTensorflow를-위한-Docker-시작하기)

## 1) macOS
[Docker 설치 - mac편](https://kamang-it.tistory.com/entry/Docker-설치-Mac편)

    brew install docker

[링크](https://docs.docker.com/docker-for-mac/install/)에서 로그인 후 서버 다운로드, 실행

[Direct Link](https://hub.docker.com/?overlay=onboarding)

## 2) Windows

**'시스템 정보'에서 Windows 10 Pro, Windows 10 Home인지 확인**

### a. Windows 10 Pro, Enterprise, or Education

[Install Docker Desktop on Windows](https://docs.docker.com/docker-for-windows/install/)

[Direct Link](https://hub.docker.com/?overlay=onboarding)

- 'Download from Docker Hub' 클릭하여 로그인 후 다운로드

### b. Windows 10 Home

[Install Docker Toolbox on Windows](https://github.com/docker/toolbox/releases)

- DockerToolbox-19.03.1.exe 클릭하여 다운로드

# 3. Docker 실행

### a. macOS 

- Docker 클릭하여 실행

### b. Windows 10 Pro 

- Docker Desktop 클릭하여 실행
- 작업표시줄에서에 Settings 클릭
- 좌측 하단 Docker is Running 확인한 후 
- 명령 프롬프트 관리자 권한으로 실행

추가로 설정해야하는 내용이 있습니다

- Setting 클릭후, Shared Drives 클릭
- C 클릭하여 Apply

문제가 생겼어요

- Reset, Restart Docker Desktop으로 재시작
- Rest, Reset to Factory Defaults로 도커 초기화

### c. Windows 10 Home 

-  Docker Toolbox 관리자 권한으로 실행

# 4. kubig:cpu container 다운받아 실행

#### macOS

    sudo docker run -it -p 9999:9999 -v [도커에 마운트하려는 폴더]:/home hyeon95y/kubig:cpu
    cd home

예시

    sudo docker run -it -p 9999:9999 -v /Users/hyeonwooyoo:/home hyeon95y/kubig:cpu
    cd home

#### Windows

실행방법

    docker run -it -p 9999:9999 -v. [도커를 실행하려는 폴더]:/home hyeon95y/kubig:cpu
    cd home

예시

    docker run -it -p 9999:9999 -v C:\docker:/home hyeon95y/kubig:cpu
    cd home


**명령 프롬프트를 끄면 안돼요!!**