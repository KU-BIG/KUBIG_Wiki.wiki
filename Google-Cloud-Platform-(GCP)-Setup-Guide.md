# 1. VM 인스턴스 만들기
[[GCP] 구글 클라우드 플랫폼으로 분석 환경 무료로 만들기](https://right1203.github.io/tool/2018/09/30/gcp-datalab/)
- Ubuntu 18.04 선택
- **[중요] 인스턴스를 켜두면 계속 요금이 과금되므로, 사용하지 않을때는 꼭 꺼주세요**

## GPU를 사용하지 않는 경우
- VM 인스턴트를 만들때 GPU 부분을 건너뛰어도 됩니다
- CUDA, CuDNN 관련된 부분을 건너뛰어도 됩니다
- **'3. Compute Engine VM 생성'** 까지만 진행하고 아래 'SSH로 서버 접속'으로 넘어가시면 됩니다

# 2. SSH로 서버 접속
[생성된 GCP를 SSH로 접속하기](https://ruuci.tistory.com/6)
- 윈도우는 테스트해보지 않았습니다. 누가 해보시고 코멘트 부탁드려요.  
- window putty 없이 ssh 사용 : https://extrememanual.net/12589

## 접속방법
    ssh -L 9999:localhost:9999 -i [ssh키 위치] -o ServerAliveInterval=15 -o ServerAliveCountMax=3 [id]@[외부ip]
- ssh키를 생성할때 사용했던 비밀번호를 입력하면 서버에 연결할 수 있습니다

## 예시
    ssh -L 9999:localhost:9999 -i ~/.ssh/rsa-gcp-key -o ServerAliveInterval=15 -o ServerAliveCountMax=3 hyeon95y@12.34.56.789
