## 🛠️Code Convention

Google Java Convention 을 적용하여 코드를 작성했습니다.


## 🛠️Commit Convention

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


## 🛠️ Branch Strategy & Branch Naming & Git Flow
> ### Branch Strategy 

Squash & Merge 전략을 사용한다.
![브랜치](https://user-images.githubusercontent.com/94590894/224468859-149e00ce-fc6e-45b4-ac1b-ec7999787789.png)

> ### Branch Naming

브랜치 이름은 '종류/#이슈번호'로 생성(feat/#14)한다. 아래 4가지는 주로 쓰이는 종류이다.

>> main : 테스트 서버에서 테스트가 끝나고 운영서버로 배포 할 수 있는 브랜치
>>
>> develop : 다음 버전을 출시전 테스트를 위한 브랜치
>>
>> feature : 기능을 개발하는 브랜치
>>
>> refactor  : 운영중인 버전에서 발생한 버그를 수정 하는 브랜치

- **upstream/main**
    - 배포 단계 코드의 브랜치

- **upstream/develop**
    - main 브랜치로부터 파생
    - 개발된 기능들이 merge되는 브랜치

- **origin/{type}/#이슈번호**
    - develop 브랜치로부터 파생
    - 각 기능들이 가지게 되는 브랜치


> ### Git flow
1. Issue를 생성한다. 
2. upstream repo의 develop branch에서 분기하여 작업 Branch를 생성한다.
3. Add - Commit - Push - Pull Request 의 과정을 거친다.
4. Pull Request가 작성되면 작성자 이외의 다른 팀원이 Code Review를 한다.
5. Code Review가 완료되면 Pull Request 작성자가 develop Branch로 squash & merge 한다.
6. closed Issue와 Pull Request의 Label, Project를 관리한다.
