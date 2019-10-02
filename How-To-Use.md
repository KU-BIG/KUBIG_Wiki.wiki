# 1. Google Cloud Platform에서 인스턴스 시작

Compute Engine -> VM 인스턴스 -> 인스턴스 체크 -> 시작

# 2. SSH로 서버 접속

## a) macOS, Ubuntu

### 접속방법

    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [메타데이터-SSH키의 '사용자 이름']@[외부ip]

### 예시

    ssh -L 9999:localhost:9999 -i ~/.ssh/rsa-gcp-key -o ServerAliveInterval=15 -o ServerAliveCountMax=3 hyeon95y@12.34.56.789

## b) Windows

### 접속방법

    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [메타데이터-SSH키의 '사용자 이름']@[외부ip]

### 예시

    ssh -L 9999:localhost:9999 -i C:\.ssh\rsa-gcp-key -o ServerAliveInterval=15 -o ServerAliveCountMax=3 hyeon95y@12.34.56.789

## c) 접속이 안될 때

[How can i get rid of " WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! "](https://www.digitalocean.com/community/questions/how-can-i-get-rid-of-warning-remote-host-identification-has-changed)

# 3. Docker 실행

    
    sudo docker run -it -p 9999:9999 -v ~:/home hyeon95y/kubig:cpu

**port9999 exists와 같은 에러 메시지가 나타나면 VM 인스턴스를 끄고 재시작하세요!**

# 4. Jupyter Lab 실행

    jupyter lab --ip=0.0.0.0 --port=9999 --NotebookApp.token='' --allow-root

위 명령어 실행 후, 인터넷 브라우저에서 localhost:9999 로 접속

**[중요] 인스턴스를 켜두면 요금이 계속 과금되니, 사용후에는 인스턴스를 꼭 꺼주세요**