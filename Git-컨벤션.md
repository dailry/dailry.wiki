## 작업 순서
projects 칸반보드에서 `issue 생성` -> `feat/fe/#23`의 형태로 branch 연결 -> 해당 branch에서 작업 후 `develop`으로 Pull Request -> 해당 파트원 모두의 승인을 받고 merge

## 브랜치 전략
- main, develop, feature, hotfix
- feature는 develop에서 파서 develop으로 merge
- hotfix는 main에서 파서 main과 develop에 merge

## merge 전략
- 기능 통합 : feature -> develop : squash and merge
- 배포 준비 : develop -> main : merge commit

## 커밋 메세지
- feat : 새로운 기능을 추가하는 경우
- fix : 버그를 고친경우
- docs : 문서를 수정한 경우
- style : 코드 포맷 변경, 세미콜론 누락, 코드 수정이 없는경우
- refactor : 코드 리펙토링
- test : 테스트 코드 추가 및 수정
- design : CSS 등 사용자가 UI 디자인을 변경했을 때
- rename : 파일명(or 폴더명) 을 수정한 경우
- remove : 코드(파일) 의 삭제가 있는 경우
- chore : 그 외 모든 업무 (디렉토리 구조 변경, 환경설정 등)
