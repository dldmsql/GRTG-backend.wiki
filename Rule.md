
## 회의 진행 방식
### 요일
* 월 - Demo DAY
* 목 - Backend 모각코 및 회의
* 토 - 전체회의

### 방식
* 월 - 오프라인 ( 강의실 )
* 목 - 오프라인 ( 상황에 따라 변경 )
* 토 - 온 / 오프라인 ( 상황에 따라 변경 )

## ⚒️ 커밋 컨벤션

### Structure
```` bash
   type: Short (50 chars or less) summary of changes (#issue)
   ex. feat: Summarize changes in around 50 characters or less (#1)
````

* 반드시 **영어**로 작성하고 **50자**를 넘기지 말 것
* 첫 글자는 **대문자**로 작성할 것
* 문장의 끝에는 **마침표**를 적지 말 것
* 문장을 **동사 원형**으로 시작하는 **명령문** 형태로 작성할 것

|type|usage|
|------|---|
|feat|새로운 기능 추가|
|fix|버그 수정|
|docs|문서 수정|
|style|코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우|
|refactor|코드 리펙토링|
|test|테스트 코드, 리펙토링 테스트 코드 추가|
|chore|빌드 업무 수정, 패키지 매니저 수정|
|comment|주석 추가|

## 🌵 브랜치 관리

1. main & develop branch
* `main`
제품으로 출시될 수 있는 branch

* `develop`
다음 출시 버전을 개발하는 branch

2. feature branch
* `feature`
새로운 기능 개발 및 버그 수정이 필요할 때마다 develop branch로부터 분기한다.

3. release branch
* `release`
이번 출시 버전을 준비하는 branch

4. hotfix branch
* `hotfix`
출시 버전에서 발생한 버그를 수정하는 branch