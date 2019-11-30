# 1. VM 인스턴스 만들기
[Google Cloud Platform 가입 및 소개](https://zzsza.github.io/gcp/2018/01/01/gcp-intro/)

[[GCP] 구글 클라우드 플랫폼으로 분석 환경 무료로 만들기](https://right1203.github.io/tool/2018/09/30/gcp-datalab/)


- **[중요] 인스턴스를 켜두면 계속 요금이 과금되므로, 사용하지 않을때는 꼭 꺼주세요**
- 설치 완료 후 쥬피터 노트북에 들어가지 않는 경우에는 인스턴스에서 방화벽 체크를 설정을 바꿔주세요. HTTP 트래픽 허용/ HTTPS 트래픽 허용 체크 해제를 추천드립니다.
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

[GPUs (all regions) 상향 요청하기](https://stackoverflow.com/questions/53415180/gcp-error-quota-gpus-all-regions-exceeded-limit-0-0-globally)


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

    ssh-keygen -f ~/.ssh/[파일이름] -C "[id]"

예시

    ssh-keygen -f ~/.ssh/rsa-gcp-key -C "hyeon95y@gmail.com"

### GCP에 SSH Key 등록

    cat ~/.ssh/[파일이름].pub

예시

    cat ~/.ssh/rsa-gcp-key.pub

Google Cloud Platform -> Computer Engine -> 메타데이터 -> SSH 키에 항목 추가 -> 저장

### 접속방법
    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [메타데이터-SSH키의 '사용자 이름']@[외부ip]
- ssh키를 생성할때 사용했던 비밀번호를 입력하면 서버에 연결할 수 있습니다
- 인스턴스를 중지했다가 다시 실행할때 외부ip가 변경되는 경우가 있습니다. 접속이 안될경우 외부ip를 확인해주세요
- 외부ip : 컴퓨팅 -> Compute Engine -> VM 인스턴스


### 예시
    ssh -L 9999:localhost:9999 -i ~/.ssh/rsa-gcp-key -o ServerAliveInterval=15 -o ServerAliveCountMax=3 hyeon95y@12.34.56.789

## 2-2. Windows

### OpenSSH 설정
[윈도우10 PUTTY 대신 CMD에서 ssh 접속, OpenSSH 클라이언트 활용하기](https://extrememanual.net/12589)

### SSH Key 생성
[Manually generating your SSH key in Windows](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)

관리자 권한으로 cmd 실행

    mkdir C:\.ssh
    ssh-keygen -f C:\.ssh\[파일이름] -C "[id]"

예시

    mkdir C:\.ssh
    ssh-keygen -f C:\.ssh\rsa-gcp-key -C "hyeon95y@gmail.com"

    Enter passphrase (empty for no passphrase):

비밀번호로 사용할 키워드 입력

### GCP에 SSH Key 등록

    type C:\.ssh\[파일이름].pub

예시

    type C:\.ssh\rsa-gcp-key.pub

실행결과

    ssh-rsa AAA.....
    .......  
    ...../CLT hyeon95y@gmail.com

전체 복사해서 Google Cloud Platform -> 컴퓨팅 -> Computer Engine -> 메타데이터 -> SSH 키에 해당 내용 등록

### 접속방법

    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [메타데이터-SSH키의 '사용자 이름']@[외부ip]

### 예시

    ssh -L 9999:localhost:9999 -i C:\.ssh\rsa-gcp-key -o ServerAliveInterval=15 -o ServerAliveCountMax=3 hyeon95y@12.34.56.789



#### Error 
The authenticity of host ~~~ can't be established

<p align="center">
  <img width=800 src="https://user-images.githubusercontent.com/33321949/64519213-af07ef80-d32e-11e9-8986-e63a95cdfbb9.PNG">
</p>

위와 같은 상황이 일어났을 때는 당황하지 말고 yes를 치시면 됩니다.

<p align="center">
  <img width=800 src="https://user-images.githubusercontent.com/33321949/64519450-1756d100-d32f-11e9-99d8-aa5a6d233ba5.PNG">
</p>

Enter passphrase for key ~~~ : 에 보이지 않는 비밀번호를 치시면 됩니다.  
위의 사진에서는 비밀번호를 두 번 틀려서 저렇게 되었습니다.

#### Error
혹시 이렇게 해도 접속이 안된다면 \.ssh 폴더에 들어가서 key 파일을 날린 후,  
다시 key를 받아서 SSH키를 등록시키기 바랍니다.

#### Error  
접속은 잘 되었는데 접속 후 command를 입력할 때 sudo password를 요구하는 경우: C root directory에서 접속을 진행하면 간혹 나오는 오류입니다. 이럴때는 접속을 C root directory가 아닌 다른 directory에서 진행되면 해결됩니다.