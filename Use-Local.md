# 1. Docker 실행
    
**서버를 사용하지 않고 macOS/Windows에서 도커를 사용하고자 할 경우에는 Docker 서버를 직접 켜야합니다**

## a. macOS

Docker 클릭하여 실행

## b. Windows 10 Pro

- Docker Desktop 클릭하여 실행
- 작업표시줄에서에 Settings 클릭
- 좌측 하단 Docker is Running 확인한 후
- 명령 프롬프트 관리자 권한으로 실행

## c. Windows 10 Home

- Docker Toolbox 관리자 권한으로 실행



# 2. kubig:cpu Container 실행

실행방법


    docker run -it -p 9999:9999 -v [접속하려는 폴더]:/home hyeon95y/kubig:cpu
    cd home

예시 (Windows)

    docker run -it -p 9999:9999 -v C:\docker:/home hyeon95y/kubig:cpu
    cd home

예시 (macOS)

    sudo docker run -it -p 9999:9999 -v /Users:/home hyeon95y/kubig:cpu
    cd home


# 3. Jupyter Lab 실행

    jupyter lab --ip=0.0.0.0 --port=9999 --NotebookApp.token='' --allow-root

위 명령어 실행 후, 인터넷 브라우저에서 localhost:9999 로 접속

    localhost:9999

**[중요] 인스턴스를 켜두면 요금이 계속 과금되니, 사용후에는 인스턴스를 꼭 꺼주세요**