#### 프로그램 설치

- Git
- Node.js v14 이상
- Yarn
- MySQL
- Docker v20 이상
- Visual Studio Code

VSCode에서 프로젝트에서 권장하는 확장 프로그램(ESLint, Prettier, npm Intellisense 등)을 설치한다. (1번에서 계속)

#### 1. 프로젝트 다운로드

```shell
> git clone https://github.com/headstartsv-icecream/icecream-backend.git
> cd icecream-backend/backend
> code .
```

프로젝트를 다운로드 받고 해당 폴더로 이동해서 VSCode를 실행한다. 

VSCode를 실행하면 오른쪽 아래에 '권장 확장 프로그램 설치' 알림이 뜬다.

#### 2. 브랜치 이동 및 의존 패키지 설치

```shell
> git checkout (브랜치 이름)
> yarn
> yarn generate
```

이동하고 싶은 브랜치로 이동한 후 프로젝트에 필요한 외부 패키지를 설치한다.

만약 `graphql` 폴더 안의 파일이 변경됐다면 `yarn generate` 명령어를 실행한다.

#### 3. 로컬 컴퓨터에서 개발 모드로 실행

```shell
> yarn dev
```

수정한 파일을 저장하면 코드 변경 사항이 자동으로 브라우저에 반영된다.

#### 3. 빌드 후 프로덕션 모드로 실행

```shell
> yarn build
> yarn start
```

코드 변경 사항이 자동으로 반영되진 않지만 Node로 JavaScript를 네이티브하게 실행하기 때문에 실행 속도가 빠르다.

#### 3. 이미지 생성 및 컨테이너 실행

```shell
> yarn build
> docker build --tag icecream-backend .
> docker run -it --detach --publish 4000:4000 icecream-backend
```

컨테이너 이미지를 생성하기 전에 프로젝트를 빌드한다. 

도커를 이용해 컨테이너 이미지 생성 시 여기서 `icecream-backend`는 원하는 이름으로 입력할 수 있다.

`docker build`로 생성된 이미지를 도커를 통해 컨테이너로 실행할 수 있다.

#### 4. 브라우저 실행

```
http://localhost:4000
```

브라우저에서 위 주소로 접속하면 개발 중인 사이트를 볼 수 있다.



