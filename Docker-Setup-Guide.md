앞의 가이드를 순서대로 따라오셨다면, 아래 내용은 GCP Server에 접속한 뒤에 이루어지는 내용입니다.

GCP Server는 Ubuntu 18.04이므로, **a) Docker 설치 - 1) Ubuntu 18.04** 의 내용을 따라가시면 됩니다 :)


# 1. Docker 설명
[초보를 위한 도커 안내서 - 도커란 무엇인가?](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)
  
[이상수님 슬라이드 : 이제는, 딥러닝 개발환경도 Docker로 올려보자!!](http://moducon.kr/2018/wp-content/uploads/sites/2/2018/12/leesangsoo_slide.pdf)

[Docker를 활용한 deep learning 개발 환경 구축](http://haanjack.github.io/docker/2017/12/01/nvidia-docker-ngc.html)

# 2. 설치하고 컨테이너 실행하기
[초보를 위한 도커 안내서 - 설치하고 컨테이너 실행하기](https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html)  
[Pytorch/Tensorflow를 위한 Docker 시작하기](https://www.quantumdl.com/entry/PyTorchTensorflow를-위한-Docker-시작하기)

- 앞의 GCP 세팅을 따라오셨다면 해당 운영체제는 Ubuntu 18.04 입니다

## a) Docker 설치

### 1) Ubuntu 18.04
    curl -fsSL https://get.docker.com/ | sudo sh


## b) KUBIG CPU Container 설치/실행

    sudo docker run -it -p 9999:9999 -v [도커를 실행하고자 하는 폴더]:/home hyeon95y/kubig:cpu
    cd home

- 저희가 주로 사용하는 패키지를 모두 셋업해둔 이미지입니다.
    - 셋업된 패키지 목록은 [도커 이미지 생성하여 배포](https://github.com/KU-BIG/KUBIG_Wiki/wiki/Docker-Distribute-Images)의 스크립트 작성에 있습니다.
- 따로 환경설정을 할 필요없이, 도커를 실행하면 바로 데이터분석을 할 수 있게 준비해두었습니다.
- 처음 쓰시는 분도 이해하기 쉽게 도커를 실행하고자 하는 폴더라고 써두었는데, 실제로는 마운트하는 것입니다.

### 예시

#### 서버(Ubuntu)에서 실행할 때

    sudo docker run -it -p 9999:9999 -v ~:/home hyeon95y/kubig:cpu
    cd home

**hyeon95y/kubig:cpu는 이미지 이름이므로, 본인이 사용중인 아이디와 관계없이 hyeon95y/kubig:cpu로 넣어주셔야 합니다.**

**도커 컨테이너를 실행할때, 자원을 제어해주지 않으면 도커가 머신의 자원을 100% 활용하지 않는 것이 디폴트로 되어있는 것 같습니다. 머신의 자원을 100% 활용하고 싶다면 cpu 코어수, 메모리를 직접 지정해줘야 하는것 같습니다**
[관련 링크](https://www.youtube.com/watch?v=OBbUrspC4YU)

--------------------------------------------

#### Error : port is already allocated.  
Docker 설치 도중 네트워크가 끊겨져 docker 설치에 오류가 나게 되면서 다음과 같은 문제가 발생했습니다.  
<p align="center">
  <img width=800 src="https://user-images.githubusercontent.com/33321949/64486126-1442de80-d264-11e9-87fb-198fb97a57f6.png">
</p>  

#### 컨테이너 리스트 확인

    sudo docker ps -a

<p align="center">
  <img width=800 src="https://user-images.githubusercontent.com/33321949/64486204-05106080-d265-11e9-9f8c-1f04be492319.png">
</p> 

#### 문제있는 컨테이너 삭제

    sudo docker rm [컨테이너 id]

#### 모든 컨테이너 삭제

    sudo docker rm 'docker ps -a -q'

위의 커맨드로 컨테이너가 삭제가 안 된다면 아래와 같이 하세요.  

#### 이미지 리스트 확인

    sudo docker images

<p align="center">
  <img width=800 src="https://user-images.githubusercontent.com/33321949/64486211-122d4f80-d265-11e9-830b-45b74584ce11.png">
</p> 

#### 문제있는 이미지 삭제

    sudo docker rmi -f [이미지 id]

#### 위의 상황에서는 다음과 같이 하시면 됩니다.  

    sudo docker rmi -f 2bca4a7dbd7e

이후 Container 설치를 실행하시면 됩니다.
