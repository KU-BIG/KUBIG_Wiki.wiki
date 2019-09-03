
## 2-2. Windows (Draft)
### 접속방법





    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [id]@[외부ip]

- [Manually generating your SSH key in Windows](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)에서 'Generating SSH Keys' 섹션을 참고하시면 됩니다.
- ssh키 위치는 아래 예시에서 Enter file in which to save the key에서 입력한 위치입니다.
- 즉, 예시에서 6번째줄과 같이 하시면 됩니다.
- 괄호를 제외한 채로 [id]에는 google cloud platform 왼쪽 목록의 메타데이터에서 SSH키 항목 추가 후 확인되는 사용자 이름을 적어 
  주시고 외부ip는 google cloud platform왼쪽 목록의 VM인스턴스에서 확인하실 수 있습니다.

## 계정 명이 영문일 경우 : 
### 예시
    cd.ssh
    ssh-keygen.exe
    Enter file in which to save the key (C:\~):rsa_key
    Enter passpharase(empty for no passphrase):~
    Enter same passphrase again:~
    ssh -L 9999:localhost:9999 -i C:\~\rsa_key [id]@[외부ip]
    passphrase for key 'C:\~':~

    $ sudo apt-get update
    $ sudo apt-get install python3-pip
    Do you want to continue?[Y/n] y
    $ sudo pip3 install jupyterlab    
    $ jupyter lab --ip=127.0.0.1 --port=9999 --NotebookApp.token=' '

- passphrase 이후에 ~ 표시는 사용자가 지정하는 값이지만 타이핑할 때 표시되지 않으니 당황하지 마시고 표시된다 생각하며 
  입력하시면 됩니다.
## 계정 명이 한글일 경우:
### 예시 
- .ssh 폴더를 C library 안에 생성
- 관리자 권한으로 cmd 실행      
    ssh-keygen -f C:\.ssh\ssh    
    Enter file in which to save the key (C:\~):rsa_key    
    Enter passpharase(empty for no passphrase):~     
    Enter same passphrase again:~     
- 그러면 C\.ssh에 ssh라는 pub 파일이 생성되어있을 것이다. 
- 생성된 ssh 파일을 메모장으로 읽고 Google Cloud Platform -> Computer Engine -> 메타데이터 -> SSH 키에 ssh 정보 등록.     
    ssh -i C:\.ssh\ssh [userid]@외부ip     
로 접속하면 성공적으로 접속할 수 있다. 이후 과정은 위와 동일하게 진행하면 된다. 