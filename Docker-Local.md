# 1. Docker 설치

## 1) macOS
[Docker 설치 - mac편](https://kamang-it.tistory.com/entry/Docker-설치-Mac편)

    brew install docker

[링크](https://docs.docker.com/docker-for-mac/install/)에서 로그인 후 서버 다운로드, 실행

[Direct Link](https://hub.docker.com/?overlay=onboarding)

## 2) Windows

[링크](https://docs.docker.com/docker-for-windows/install/)에서 서버 다운로드 후 실행

**'시스템 정보'에서 Windows 10 Pro, Windows 10 Home인지 확인**
   
[Install Docker Desktop on Windows (Windows 10 Pro)](https://docs.docker.com/docker-for-windows/install/)

[Direct Link](https://hub.docker.com/?overlay=onboarding)

- 'Download from Docker Hub' 클릭하여 로그인 후 다운로드

[Install Docker Toolbox on Windows (Windows 10 Home을 사용하는 경우)](https://github.com/docker/toolbox/releases)

- DockerToolbox-19.03.1.exe 클릭하여 다운로드

# 2. Docker 실행

- macOS : Docker 클릭하여 실행

- Windows 10 Pro : Docker Desktop 클릭하여 실행, 명령 프롬프트 실행

- Windows 10 Home : Docker Toolbox 클릭하여 실행

# 3. kubig:cpu container 다운받아 실행

#### macOS

    sudo docker run -it -p 9999:9999 -v /Users/hyeonwooyoo/Library/Mobile\ Documents/com~apple~CloudDocs/2.\ KU/2019-2/IEEE\ Fraud\ Detection:/home hyeon95y/kubig:cpu
    cd home

#### Windows

    docker run -it -p 9999:9999 -v C:\docker:/home hyeon95y/kubig:cpu
    cd home