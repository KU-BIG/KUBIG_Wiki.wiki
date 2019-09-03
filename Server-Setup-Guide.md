[Google Cloud Platform에서 Tensorflow, Jupyter Notebook 설치 및 startup script 설정](https://zzsza.github.io/gcp/2018/06/14/install-tensorflow-jupyter-in-gcp/)

# 1. pip3 설치
    sudo apt-get update
    sudo apt-get install python3-pip

- **pip란?** Python Package 설치, 버전 관리를 도와주는 툴
- Ubuntu 18.04에 기본적으로 Python 3.6.8이 설치되어있는 것으로 보입니다

# 2. Jupyter Lab 설치
    sudo pip3 install jupyterlab

# 3. 그 외 많이 쓰는 패키지들
    sudo pip3 install numpy
    sudo pip3 install pandas
    sudo pip3 install matplotlib
    sudo pip3 install seaborn
    sudo pip3 install sklearn
    sudo pip3 install xgboost
    sudo pip3 install catboost
    sudo pip3 install lightgbm
    ...
    sudo pip3 install [패키지명]

# 4 GPU Support

## 4-1 CPU 빌드
[Pytorch](https://pytorch.org/get-started/locally/)  

    pip3 install torch==1.2.0+cpu torchvision==0.4.0+cpu -f https://download.pytorch.org/whl/torch_stable.html

## 4-2. GPU 빌드
- 서버 GPU로 세팅해보고 업데이트할게요

# 5. Jupyter Lab 실행
    jupyter lab --ip=127.0.0.1 --port=9999 --NotebookApp.token=''

위 명령어 실행 후, 인터넷 브라우저에서 localhost:9999 로 접속

**[중요] 인스턴스를 켜두면 요금이 계속 과금되니, 사용후에는 인스턴스를 꼭 꺼주세요**

# Issues

## Q. 뭔가가 잘 안돌아가요 + 설치하다 빨간 줄을 보았어요

삭제  


    sudo pip3 uninstall [패키지명]


상위 버전으로 업그레이드


    sudo pip3 install [패키지명] --upgrade


재설치


    sudo pip3 install [패키지명] --force-reinstall


여기서는 그렇지 않겠지만, 다른 환경에서 sudo권한이 없을 경우

    pip3 install [패키지명] --user

**컴퓨터에 문제가 생기면 컴퓨터를 때리거나, 지우고 다시 까는게 제일 현명한 방법입니다**