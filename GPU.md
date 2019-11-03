## Specification
- 서버 : Ubuntu 18.04, nvidia-driver-410
- 도커 이미지 : Ubuntu 18.04, CUDA 10.1, Python 3.6.8, Pytorch 1.3.0
- 아래 명령어를 서버에 접속한뒤 실행하시면 됩니다

## Install Dependencies
```
$ sudo apt-get update
$ sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

(Nov 2 2019, 삭제 : $ sudo apt-get -y upgrade )

## Install Docker

```
$ sudo apt-get update
$ sudo apt-get -y install docker-ce
```

### docker를 sudo 권한 없이 사용하기 위해 권한 설정
```
$ sudo usermod -aG docker [Username]
```
### 예시
```
$ sudo usermod -aG docker hyeon95y
```


```
$ curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \
 sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
 sudo tee /etc/apt/sources.list.d/nvidia-docker.list
$ sudo apt-get update
$ sudo apt-get install -y nvidia-docker2
$ sudo pkill -SIGHUP dockerd
```

## Instal NVIDIA Driver
```
$ sudo add-apt-repository ppa:graphics-drivers/ppa
$ sudo apt update
$ sudo apt install -y nvidia-driver-410
```
- nvidia driver가 설치되고 나면 서버를 reboot 해줍니다

## Run Docker Image (hyeon95y/kubig:gpu10.1)
```
$ sudo docker run --runtime=nvidia -it --rm -p 9999:9999 -v ~:/home hyeon95y/kubig:gpu10.1
```

## Get Original Image to set manually
```
$ sudo docker run --runtime=nvidia -it --rm -p 9999:9999 -v ~:/home nvidia/cuda:10.1-base
```

## References

- [nvidia-docker 설치](https://cnvrg.io/how-to-setup-docker-and-nvidia-docker-2-0-on-ubuntu-18-04/)
- [nvidia-410 설치 (396 설치하면 안됨)](https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-18-04-bionic-beaver-linux)
- [cuda 10.1](https://github.com/NVIDIA/nvidia-docker/wiki/CUDA)
