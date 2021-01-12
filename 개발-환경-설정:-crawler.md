#### 프로그램 설치

- Git
- Python 3.9 이상
- Docker v20 이상
- Visual Studio Code

VSCode에서 프로젝트에서 권장하는 확장 프로그램(Python, npm Intellisense 등)을 설치한다. (1번에서 계속)

#### 1. 프로젝트 다운로드

```shell
> git clone https://github.com/headstartsv-icecream/icecream-backend.git
> cd icecream-backend/crawler
> code .
```

프로젝트를 다운로드 받고 해당 폴더로 이동해서 VSCode를 실행한다. 

VSCode를 실행하면 오른쪽 아래에 '권장 확장 프로그램 설치' 알림이 뜬다.

#### 2. 브랜치 이동 및 의존 패키지 설치

```shell
> git checkout (브랜치 이름)
> python3 -m pip install -r requirements.txt
```

이동하고 싶은 브랜치로 이동한 후 프로젝트에 필요한 외부 패키지를 설치한다.

#### 3. 크롬 드라이버 설치

자신의 브라우저 버전에 해당하는 크롬 드라이버를 다운받아서 `crawler` 폴더에 넣는다.

#### 4. 크롤러 실행

```shell
> python3 youtube.py
```

해당 사이트로부터 댓글 등을 수집해서 데이터베이스에 저장한다.

#### WIP: 4. 이미지 생성 및 컨테이너 실행

```shell
> yarn build
> docker build --tag icecream-backend .
> docker run -it --detach --publish 4000:4000 icecream-backend
```

컨테이너 이미지를 생성하기 전에 프로젝트를 빌드한다. 

도커를 이용해 컨테이너 이미지 생성 시 여기서 `icecream-backend`는 원하는 이름으로 입력할 수 있다.

`docker build`로 생성된 이미지를 도커를 통해 컨테이너로 실행할 수 있다.





