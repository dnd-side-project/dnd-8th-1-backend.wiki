## Code Convention

Google Java Convention 을 적용하여 코드를 작성했습니다.

## Commit Convention

> [type] : [short summary] (#issueNumber)
>
> [blank line]
>
> [body]


type 은 소문자로 통일합니다.
|type|의미|비고|
|:------:|:---:|:---:|
|feat|새로운 기능 추가||
|fix|버그 수정|기능이 정상적으로 동작하지 않는 경우|
|docs|문서 수정||
|test|테스트 코드 추가||
|build|빌드 관련 파일 추가|build.gradle 에 설정 추가|
|ci|ci 설정 파일 수정|github action ci 파일 수정|
|perf|성능 개선|쿼리 최적화|
|chore|자잘한 수정||
|refactor|코드 리팩토링||
|style|코드 컨벤션에 맞게 수정|포매팅 수정, 들여쓰기 추가|
|!hotfix|치명적 버그 수정|배포 후 빠른 버그 수정이 필요한 경우|
|rename|파일 혹은 폴더명을 수정, 이동||