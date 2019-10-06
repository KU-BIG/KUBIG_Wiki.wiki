# 0. Jupyter Lab에서 바로 설치하는 방법

- [link](https://oolaf.tistory.com/115)


# 1. Jupyter Lab이 실행중일 경우 종료

    Ctrl + Shift + C

    Shutdown this notebook server (y/[n])? y


명령 프롬프트를 사용하는 데에 익숙하지 않은 분들이 계실까봐 하나의 콘솔로 하게끔 가이드를 작성하였습니다.

주피터를 끄지않고 터미널 여러개를 쓰면서 도커에 접속만 하여 설치하는 방법으로는 [링크](https://bluese05.tistory.com/21)를 참고해주세요

# 2. 패키지 설치

    pip3 install [패키지명]

예시

    pip3 install numpy

# 3. 다시 Jupyter Lab 실행하여 사용

패키지 설치후 다시 주피터랩을 실행하여 사용하시면 됩니다

    jupyter lab --ip=0.0.0.0 --port=9999 --NotebookApp.token='' --allow-root

위 명령어 실행 후, 인터넷 브라우저에서 localhost:9999 로 접속

    localhost:9999

# 4. 변경사항 이미지에 반영하기

[How to update a docker image with new changes](https://www.crybit.com/how-to-update-a-docker-image-with-new-changes/)

새 터미널(명령프롬프트)을 열고, 

현재 Container의 ID 확인

    sudo docker ps -a

업데이트

    sudo docker commit [CONTAINER_ID] [REPOSITORY[:TAG]]

예시

    sudo docker commit 782ce39021a0 hyeon95y/kubig:cpu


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