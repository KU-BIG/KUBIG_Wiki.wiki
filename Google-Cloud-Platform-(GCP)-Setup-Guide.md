# 1. VM 인스턴스 만들기
[Google Cloud Platform 가입 및 소개](https://zzsza.github.io/gcp/2018/01/01/gcp-intro/)

[[GCP] 구글 클라우드 플랫폼으로 분석 환경 무료로 만들기](https://right1203.github.io/tool/2018/09/30/gcp-datalab/)


- **[중요] 인스턴스를 켜두면 계속 요금이 과금되므로, 사용하지 않을때는 꼭 꺼주세요**
- 처음 GPU 자원을 요청하고 난 뒤에 시간이 걸리기 때문에, 요청한 직후에는 GPU 서버가 만들어지지 않습니다. 
- 처음 생성할때는 CPU 서버 세팅으로 해주세요

## 1-1. 스펙
- 부팅디스크 : Ubuntu 18.04, 10GB
- CPU : 멀티프로세싱을 사용하지 않을거면 CPU 1개로 선택, 사용할거면 필요한 만큼
- 메모리 : 4 ~ 16GB (필요한 만큼)
- 머신유형 '커스텀'으로 설정해야 위와 같이 임의로 설정 가능합니다.
- 포스트 따라하실때 리젼, 영역 잘 확인해주세요. 해당 항목에 따라 무언가가 없거나 요금이 다른듯 합니다


## 1-2. GPU 요청
- 포스트에서 나오는 
    - 계정 업그레이드
    - NVIDA K80 GPUs

이외에도 추가로 

- 측정항목 : GPUs (all regions)

을 1로 상향 요청해야합니다. 저걸 올리지 않으면 K80의 할당량이 1이어도 GPU 인스턴스가 만들어지지 않습니다.


## a) CPU 서버
- VM 인스턴트를 만들때 GPU 부분을 건너뛰어도 됩니다
- CUDA, CuDNN 관련된 부분을 건너뛰어도 됩니다
- **'3. Compute Engine VM 생성'** 을 완료한 뒤 아래 'SSH로 서버 접속'으로 넘어가시면 됩니다

## b) GPU 서버
- 내용 

# 2. SSH로 서버 접속
[생성된 GCP를 SSH로 접속하기](https://ruuci.tistory.com/6)

## 2-1. macOS, Ubuntu

### SSH Key 생성

    ssh-keygen -t rsa -f ~/.ssh/[파일이름] -C "[id]"

예시

    ssh-keygen -t rsa -f ~/.ssh/rsa-gcp-key -C "hyeon95y@gmail.com"

### GCP에 SSH Key 등록

    cat ~/.ssh/[파일이름].pub

예시

    cat ~/.ssh/rsa-gcp-key.pub

Google Cloud Platform -> Computer Engine -> 메타데이터 -> SSH 키에 해당 내용 등록

### 접속방법
    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [id]@[외부ip]
- ssh키를 생성할때 사용했던 비밀번호를 입력하면 서버에 연결할 수 있습니다
- 인스턴스를 중지했다가 다시 실행할때 외부ip가 변경되는 경우가 있습니다. 접속이 안될경우 외부ip를 확인해주세요


### 예시
    ssh -L 9999:localhost:9999 -i ~/.ssh/rsa-gcp-key -o ServerAliveInterval=15 -o ServerAliveCountMax=3 hyeon95y@12.34.56.789

## 2-2. Windows

### OpenSSH 설정
[윈도우10 PUTTY 대신 CMD에서 ssh 접속, OpenSSH 클라이언트 활용하기](https://extrememanual.net/12589)

### SSH Key 생성
[Manually generating your SSH key in Windows](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)

    cd C:\.ssh\
    ssh-keygen -f C:\.ssh\

### GCP에 SSH Key 등록

    text [파일이름].pub

예시

    text rsa-gcp-key.pub

### 접속방법

    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [id]@[외부ip]

### 예시

    ssh -L 9999:localhost:9999 -i C:\.ssh\rsa-gcp-key -o ServerAliveInterval=15 -o ServerAliveCountMax=3 hyeon95y@12.34.56.789

----

## 2-2. Windows (Draft)
### 접속방법





    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [id]@[외부ip]

- [Manually generating your SSH key in Windows](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)에서 'Generating SSH Keys' 섹션을 참고하시면 됩니다.
- ssh키 위치는 아래 예시에서 Enter file in which to save the key에서 입력한 위치입니다.
- 즉, 예시에서 6번째줄과 같이 하시면 됩니다.
- 괄호를 제외한 채로 [id]에는 google cloud platform 왼쪽 목록의 메타데이터에서 SSH키 항목 추가 후 확인되는 사용자 이름을 적어 
  주시고 외부ip는 google cloud platform왼쪽 목록의 VM인스턴스에서 확인하실 수 있습니다.

## 계정 명이 영문일 경우 : 
### 예시
    cd.ssh
    ssh-keygen.exe
    Enter file in which to save the key (C:\~):rsa_key
    Enter passpharase(empty for no passphrase):~
    Enter same passphrase again:~
    ssh -L 9999:localhost:9999 -i C:\~\rsa_key [id]@[외부ip]
    passphrase for key 'C:\~':~

    $ sudo apt-get update
    $ sudo apt-get install python3-pip
    Do you want to continue?[Y/n] y
    $ sudo pip3 install jupyterlab    
    $ jupyter lab --ip=127.0.0.1 --port=9999 --NotebookApp.token=' '

- passphrase 이후에 ~ 표시는 사용자가 지정하는 값이지만 타이핑할 때 표시되지 않으니 당황하지 마시고 표시된다 생각하며 
  입력하시면 됩니다.
## 계정 명이 한글일 경우:
### 예시 
- .ssh 폴더를 C library 안에 생성
- 관리자 권한으로 cmd 실행      
    ssh-keygen -f C:\.ssh\ssh    
    Enter file in which to save the key (C:\~):rsa_key    
    Enter passpharase(empty for no passphrase):~     
    Enter same passphrase again:~     
- 그러면 C\.ssh에 ssh라는 pub 파일이 생성되어있을 것이다. 
- 생성된 ssh 파일을 메모장으로 읽고 Google Cloud Platform -> Computer Engine -> 메타데이터 -> SSH 키에 ssh 정보 등록.     
    ssh -i C:\.ssh\ssh [userid]@외부ip     
로 접속하면 성공적으로 접속할 수 있다. 이후 과정은 위와 동일하게 진행하면 된다. 