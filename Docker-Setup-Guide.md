# 1. Docker 설명
[초보를 위한 도커 안내서 - 도커란 무엇인가?](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)  

# 2. 설치하고 컨테이너 실행하기
[초보를 위한 도커 안내서 - 설치하고 컨테이너 실행하기](https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html)  
[Pytorch/Tensorflow를 위한 Docker 시작하기](https://www.quantumdl.com/entry/PyTorchTensorflow를-위한-Docker-시작하기)

## a) Docker 설치
    curl -fsSL https://get.docker.com/ | sudo sh


## b) Docker 버전 확인
    docker version
    sudo docker version

- 이유는 모르겠지만 superuser 권한으로 실행하지 않으면 connect할때 permission denied 됩니다
- 단순 버전 확인이라 꼭 할 필요는 없지만, 그래도 굳이 version이 궁금하다면 sudo로 실행해주세요.

## c) Tensorflow Container 설치
    sudo docker run -d -p 8888:8888 -p 6006:6006 teamlab/pydata-tensorflow:0.1. 

- 시간이 좀 걸립니다. 정상입니다.