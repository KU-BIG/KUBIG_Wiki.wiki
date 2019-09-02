# 1. Docker 설명
[초보를 위한 도커 안내서 - 도커란 무엇인가?](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)  

# 2. 설치하고 컨테이너 실행하기
[초보를 위한 도커 안내서 - 설치하고 컨테이너 실행하기](https://subicura.com/2017/01/19/docker-guide-for-beginners-2.html)  
[Pytorch/Tensorflow를 위한 Docker 시작하기](https://www.quantumdl.com/entry/PyTorchTensorflow를-위한-Docker-시작하기)

## a-1) Docker 설치 (Ubuntu 18.04)
    curl -fsSL https://get.docker.com/ | sudo sh

## a-2) Docker 설치 (macOS)
[Docker 설치 - mac편](https://kamang-it.tistory.com/entry/Docker-설치-Mac편)
    brew install docker

## b) Pytorch Container 설치/실행
    sudo docker run -it pytorch/pytorch

- 시간이 좀 걸립니다. 정상입니다.

실행되고 나면 다음과 같은 커맨드 상태로 변경됩니다

    root@f78ad95e8586:/workspace#

## c) KUBIG CPU Container 설치/실행

- 저희가 주로 사용하는 패키지를 모두 셋업해둔 이미지입니다
- 따로 환경설정을 할 필요없이, 도커를 실행하면 바로 데이터분석을 수행할수 있게 준비해두었습니다

# 3. 팀을 위한 Docker Image 생성/배포

[이미지 만들고 배포하기](https://subicura.com/2017/02/10/docker-guide-for-beginners-create-image-and-deploy.html)

- 팀원을 위해 이미지를 만들어서 배포할수 있습니다