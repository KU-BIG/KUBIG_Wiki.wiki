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

    docker run -it -p 9999:9999 -v C:/home hyeon95y/kubig:cpu
    cd home

예시 (macOS)

    sudo docker run -it -p 9999:9999 -v /Users:/home hyeon95y/kubig:cpu
    cd home

- 도커 컨테이너 내의 /home directory가 C 드라이브에 연결됩니다

**도커 컨테이너를 실행할때, 자원을 제어해주지 않으면 도커가 머신의 자원을 100% 활용하지 않는 것이 디폴트로 되어있는 것 같습니다. 머신의 자원을 100% 활용하고 싶다면 cpu 코어수, 메모리를 직접 지정해줘야 하는것 같습니다**
[관련 링크](https://www.youtube.com/watch?v=OBbUrspC4YU)

**Preferences에서 할당량을 업데이트주면 자동으로 100%를 당겨 쓰는것 같습니다**

# 3. Jupyter Lab 실행

    jupyter lab --ip=0.0.0.0 --port=9999 --NotebookApp.token='' --allow-root

위 명령어 실행 후, 인터넷 브라우저에서 localhost:9999 로 접속

    localhost:9999