
# 1. Jupyter Lab이 실행중일 경우 종료

    Ctrl + Shift + C

    Shutdown this notebook server (y/[n])?

    y

# 2. 패키지 설치

    pip3 install [패키지명]

예시

    pip3 install numpy

# 3. Jupyter Lab 실행

- 앞선 가이드와 같이 다시 실행하여 사용하시면 됩니다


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