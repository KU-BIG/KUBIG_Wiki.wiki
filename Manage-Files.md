# 1. SCP 이용하여 파일 전송/수신

[SCP 파일 전송, 수신 사용법](https://jink1982.tistory.com/58)

## a) 로컬에서 서버로 전송
    scp -r -i [ssh키 위치] [보낼 폴더] [id]@[ip]:[받을 폴더]

### 예시

#### macOS, Ubuntu

    scp -r -i /.ssh/rsa-gcp-key /Users/File_To_Send hyeon95y@12.34.56.789:~

#### Windows

    scp -r -i C:\.ssh\rsa-gcp-key C:\Dir_To_Send hyeon95y@12.34.56.789:~

로컬에서 실행

## b) 서버에서 로컬로 전송
    scp -r -i [ssh키 위치] [id]@[ip]:[보낼 폴더] [받을 폴더]

### 예시

#### macOS, Ubuntu

    scp -r -i /.ssh/rsa-gcp-key hyeon95y@12.34.56.789:~/Dir_To_Send /Users/Dir_To_Receive

#### Windows

    scp -r -i C:\.ssh\rsa-gcp-key hyeon95y@12.34.56.789:~/Dir_To_Send C:\Dir_To_Receive

로컬에서 실행

# 2. rsync 이용하여 폴더 동기화