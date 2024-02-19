# 백엔드 배포 프로세스

## GithubAction

다일리는 CI/CD 도구로 깃허브액션을 사용합니다. [(워크플로우 확인하기)](https://github.com/dailry/dailry/blob/develop/.github/workflows/backend-dev-cicd.yml)

깃허브액션 워크플로우에서는 다음과 일들이 이루어 집니다. 

1. jar 파일 빌드
2. jar 파일으로 도커 이미지를 빌드하고 도커 허브에 push
3. self-hosted runner로 EC2 인스턴스에 접근해서 배포 스크립트 (deploy.sh) 실행

도커 허브에 푸쉬한 이미지는 private repository에 저장되며, 태그를 이용해서 dev버전과 prod버전을 구분합니다. 

이 외에 태그에는 해당 이미지 버전을 구분하기 쉽도록 timestamp 값을 추가해서 관리합니다.

추가로 배포 스크립트를 실행할 때 끌어올 이미지 정보를 알아내기 위해 dockrhub_username 과 태그에서 사용한 timestamp 값을 주입합니다.

(도커 registry를 이용해 별도의 private registry를 구축한다면 좋겠지만, 그럴 여력이 되지않아 도커 허브의 private repo를 이용합니다.)

## 무중단 배포와 nginx

간단하고 **저렴하게** 무중단 배포를 하기 위해 nginx를 사용해서 블루 그린 배포를 구현했습니다.

![image](https://github.com/dailry/backend-deploy/assets/129571789/8536e301-3a9d-4619-95dd-86bc4d9f2153)

![image](https://github.com/dailry/backend-deploy/assets/129571789/beeaa418-e537-42e0-8f01-0117d51a2ec0)

![image](https://github.com/dailry/backend-deploy/assets/129571789/756c8ccb-eea9-48a2-a521-5b364f408732)

무중단 배포는 위의 그림과 같이 진행이 됩니다. 정리하면 아래와 같습니다.

1. 기존 버전은 호스트의 8081 포트와 연결되어 있고, NGINX는 들어오는 요청을 8081 포트로 보냅니다.
2. 새로운 버전의 컨테이너를 호스트의 8082 포트와 연결합니다.
3. 새로운 버전의 컨테이너가 완전히 실행되면 NGINX는 들어오는 요청을 8082 포트로 보냅니다.
4. 구 버전을 중지시킵니다.

## docker-compose.yml

도커 컨테이너의 실행을 보다 깔끔하게 관리하기 위해 도커 컴포즈를 이용하였습니다. 

Docker Compose는 보통 한 번에 여러 개의 도커 컨테이너를 띄워야 할 때 사용하는데, 

이 외에도 **YML파일 안에서 컨테이너의 여러 설정들을 추가로 관리할 수 있어서 편리**합니다. 

저희는 컨테이너를 여러개 띄워서 관리하는 것은 아니지만,

위의 **블루-그린-배포 에서 블루 컨테이너와 그린 컨테이너를 구분하기 위해서 사용**합니다.

추가로 노출되어선 안되는 **민감한 보안 정보들을 컨테이너 안의 환경 변수로 등록하는 용도**로도 사용됩니다.

