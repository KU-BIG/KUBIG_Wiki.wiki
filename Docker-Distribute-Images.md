# 1. 팀을 위한 Docker Image 생성/배포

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

    # 2. Install pip3, unzip, kaggle
    RUN         apt-get -y install python3-pip
    RUN         apt-get -y install unzip
    RUN         apt-get -y install git
    RUN         apt-get -y install screen
    RUN         apt-get -y install htop
    RUN         pip3 install kaggle
    
    # 2. Install Jupyter Extensions
    RUN         pip3 install jupyter
    RUN         pip3 install jupyterlab
    RUN         pip3 install ipywidgets
    RUN         jupyter nbextension enable --py widgetsnbextension   
    RUN         apt-get -y install nodejs npm
    RUN         jupyter labextension install @jupyter-widgets/jupyterlab-manager
    RUN         jupyter labextension install @jupyterlab/toc

    # 3. Install Packages for Data Science
    RUN         pip3 install numpy
    RUN         pip3 install pandas
    RUN         pip3 install statsmodels
    RUN         pip3 install sklearn
    RUN         pip3 install matplotlib
    RUN         pip3 install seaborn
    RUN         pip3 install GPyOpt
    RUN         pip3 install vecstack

    # 4. Install Packages (CPU Build)
    RUN         pip3 install xgboost
    RUN         pip3 install catboost
    RUN         pip3 install lightgbm
    RUN         pip3 install torch==1.2.0+cpu torchvision==0.4.0+cpu -f https://download.pytorch.org/whl/torch_stable.html
    RUN         pip3 install keras
    RUN         pip3 install tensorflow

    # 5. Install Packages (GPU Build)

    # 6. Copy Source
    COPY . /usr/src/kubig


모두 작성한 후 esc 눌러 커맨드 모드로 변경한 뒤에, 저장 후 종료

    :wq!



### 이미지 빌드

    sudo docker build -t kubig .

## b) 이미지 배포

### 로그인

    sudo docker login

### 이미지 태그

    sudo docker tag [SOURCE_IMAGE:TAG] [TARGET_IMAGE:TAG]

### 예시

    sudo docker tag kubig hyeon95y/kubig:3

### 업로드

    sudo docker push [TARGET_IMAGE:TAG]
    
### 예시

    sudo docker push hyeon95y/kubig:3

### 컨테이너의 변경사항 이미지에 반영

    sudo docker commit [container id] [image name]
    
# 3. 그 외 (Docker 이미지 확인, 삭제 등)

[링크](https://brunch.co.kr/@hopeless/10)




    ## For converting notebook to pdf
    RUN         apt-get -y install pandoc
    RUN         apt-get -y install texlive-xetex