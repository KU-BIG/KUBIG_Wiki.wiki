앞의 가이드를 순서대로 따라오셨다면, 아래 내용은 GCP Server에 접속한 뒤에 이루어지는 내용입니다.

GCP Server는 Ubuntu 18.04이므로, **a) Docker 설치 - 1) Ubuntu 18.04** 의 내용을 따라가시면 됩니다 :)

# 1. Docker 설명
[초보를 위한 도커 안내서 - 도커란 무엇인가?](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)  

# 2. 설치하고 컨테이너 실행하기
[초보를 위한 도커 안내서 - 설치하고 컨테이너 실행하기](https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html)  
[Pytorch/Tensorflow를 위한 Docker 시작하기](https://www.quantumdl.com/entry/PyTorchTensorflow를-위한-Docker-시작하기)

- 앞의 GCP 세팅을 따라오셨다면 해당 운영체제는 Ubuntu 18.04 입니다

## a) Docker 설치

### 1) Ubuntu 18.04
    curl -fsSL https://get.docker.com/ | sudo sh

### 2) macOS
[Docker 설치 - mac편](https://kamang-it.tistory.com/entry/Docker-설치-Mac편)

    brew install docker

[링크](https://docs.docker.com/docker-for-mac/install/)에서 로그인 후 서버 다운로드, 실행

### 3) Windows

[링크](https://docs.docker.com/docker-for-windows/install/)에서 서버 다운로드 후 실행
   
[Get Started with Docker for Windows](https://docs.docker.com/docker-for-windows/)

    따로 커맨드라인으로 실행해야 할 건 없는듯

## b) KUBIG CPU Container 설치/실행

    sudo docker run -it -p 9999:9999 -v [도커를 실행하고자 하는 폴더]:/home hyeon95y/kubig:4
    cd home

예시

    sudo docker run -it -p 9999:9999 -v ~:/home hyeon95y/kubig:4
    cd home

- 저희가 주로 사용하는 패키지를 모두 셋업해둔 이미지입니다
- 따로 환경설정을 할 필요없이, 도커를 실행하면 바로 데이터분석을 할 수 있게 준비해두었습니다
- 처음 쓰시는 분도 이해하기 쉽게 도커를 실행하고자 하는 폴더라고 써두었는데, 실제로는 마운트하는 것입니다

### 예시

서버에서 실행할 때

    sudo docker run -it -p 9999:9999 -v ~:/home hyeon95y/kubig:4
    cd home

로컬에서 실행할 때 

    sudo docker run -it -p 9999:9999 -v /Users/hyeonwooyoo/Library/Mobile\ Documents/com~apple~CloudDocs/2.\ KU/2019-2/IEEE\ Fraud\ Detection:/home hyeon95y/kubig:4

# 3. 팀을 위한 Docker Image 생성/배포

[이미지 만들고 배포하기](https://subicura.com/2017/02/10/docker-guide-for-beginners-create-image-and-deploy.html)

- 팀원을 위해 이미지를 만들어서 배포할수 있습니다

## a) 이미지 만들기

### 스크립트 생성

    vim Dockerfile


### 편집모드 진입

    i


### 스크립트 작성 (예시를 위해 주석을 포함하여 작성하였습니다)

    # 1. Install Ubuntu
    FROM        ubuntu:18.04
    MAINTAINER  hyeon95y@gmail.com
    RUN         apt-get -y update

    # 2. Install pip3, Jupyter, unzip, kaggle
    RUN         apt-get -y install python3-pip
    RUN         apt-get install unzip
    RUN         apt-get install git
    RUN         apt-get install screen
    RUN         pip3 install kaggle
    RUN         pip3 install jupyterlab
    RUN         pip3 install jupyter

    # 3. Install Packages for Data Science
    RUN         pip3 install numpy
    RUN         pip3 install pandas
    RUN         pip3 install sklearn
    RUN         pip3 install matplotlib
    RUN         pip3 install seaborn
    RUN         pip3 install GPyOpt

    # 4. Install Packages (CPU Build)
    RUN         pip3 install xgboost
    RUN         pip3 install catboost
    RUN         pip3 install lightgbm
    RUN         pip3 install torch==1.2.0+cpu torchvision==0.4.0+cpu -f https://download.pytorch.org/whl/torch_stable.html

    # 5. Install Packages (GPU Build)

    # 6. Copy Source
    COPY . /usr/src/kubig


모두 작성한 후 esc 눌러 커맨드 모드로 변경한 뒤에, 저장 후 종료

    !wq



### 이미지 빌드

    sudo docker build -t kubig .

## b) 이미지 배포

### 로그인

    docker login

### 이미지 태그

    docker tag [SOURCE_IMAGE:TAG] [TARGET_IMAGE:TAG]

### 예시

    docker tag kubig hyeon95y/kubig:3

### 업로드

    docker push [TARGET_IMAGE:TAG]
    
### 예시

    docker push hyeon95y/kubig:3
    