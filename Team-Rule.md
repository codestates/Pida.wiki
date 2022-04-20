# :zap: TEAM ACHIEVEMENT 
#### 프로젝트를 통해 이루고자 하는 목표
- **윈윈**: 팀 전원 적절한 **역할 수행**을 통해, 취업을 위한 포트폴리오 만들기 :1st_place_medal: 
- **완성**: **완성**에 목표를 두되, **완성도**도 충분히 갈고 닦을 수 있도록 하기 :medal_military:


# :scroll: TEAM RULES

## :+1: TO DO
> #### 커뮤니케이션
  * **회의**: 솔직하게, 그러나 **존중, 배려, 경청**으로 소통
  * **연락**: 
    * 특정 사실, 혹은 문제 발생 시 해당 사안에 대한 공유는 사전에 충분히 연락
    * 부득불 한(건강, 피치 못 할 사정 등) 상황 발생 시 즉각 연락
  * **질문**: 이해, 납득되지 않은 부분은 그 자리에서 소통

<BR>

> #### 진행
  * **의결**: 원칙적으로는 만장일치로 하되, 의결 난망 시 다수결 선택
  * **일정**: 
    * 합의된 일정 내용을 최우선 순위에 두고 프로젝트를 진행
    * **주중**
      * 09:00 브레인스토밍 및 미팅 (~09:30) → 개인/분과별 역할 수행
      * 18:00 개인 활동 (~20:00)
      * 22:00 팀 코드 리뷰, 익일 활동 의결
    * **주말**
      * 합의 후 이행


<BR>

> #### 지속 가능한 개발
  * 멘탈 및 피지컬 건강 유지를 위해, 하기 원칙 준수 희망
    * 수면 보장 (6H), 작업 상한 (~03:00)
  * 진행 상황 공유와 팀 구성원 각자를 위해 dev-log 작성 권고

<BR>

> #### 모두를 위해
  * 'TO DO' 준수
  * 미합의 PUSH, MERGE 는 지양
  * 사전 연락 없이 지각, 불참 지양
  * '지속 가능한 개발' 염두

<BR><BR>

## :computer: DEV RULES
> #### COMMIT RULES

1. 한 줄로 설명이 가능하다면 제목 작성만으로도 충분.
2. 개행을 통해 제목, 본문 구분.
3. 제목은 영문 기준 50자 이내로 작성하되, 첫 글자는 대문자.
4. 제목 끝에 `.` 는 금지.
5. 제목은 명령법(imperative mood)으로 작성.
6. 본문은 `무엇`을, `왜` 변경했는지에 주안.
7. Commit Type 

|Type    |Description    |Note    |
|:--|:--|:--|
|FIX    |올바르지 않은 동작을 수정    |
|ADD    |코드나 테스트, 예제, 문서 등의 추가    |대규모 수정이라면 IMPLEMENT    |
|REMOVE    |코드의 삭제|
|USE    |특별히 무언가를 사용해 구현    |
|REFACTOR    |코드 리팩터링    |
|IMPROVE    |호환성, 테스트 커버리지, 성능, 검증 기능, 접근성 등 향상    |
|REVISE    |문서의 개정    |
|RENAME    |폴더, 파일, 함수, 변수 이름 변경||

<BR>

> #### Lint RULES

- [semistandard 준수 (링크)](https://standardjs.com/rules.html)

>> 주요 규칙

1. 탭 사용(간격 2칸), space X
2. 오직 single quote만 사용, 템플릿 리터럴(``)을 사용합니다. 표현식 삽입법은 사용하지 않습니다.
3. var 는 사용하지 않습니다.
4. 키워드 다음엔 스페이스 하나를 띄워주세요. 
5. 코드 스타일 프리티어 설정
```prettier
{
  "tabWidth": 2,
  "endOfLine": "lf",
  "arrowParens": "avoid",
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "printWidth": 80
}
```

<br>

> #### BRANCH NAMING

|종류|사용패턴|특징|
|---|---|---|
|main|main|프로덕션 스냅샷 가장 최신의 배포된 버전|
|dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|feature|feature/이슈번호-이름 feature/1-branch-name|dev에 병합|
|hotfix|hotfix/이슈번호 hotfix/#911|메인에 병합|

![image](https://user-images.githubusercontent.com/93461412/161895871-c673bf1b-e63f-4991-b6e5-2f2c299edfd9.png)

<BR>


<BR>

> #### 변수 이름 - Camel-case

- clientLogin

<BR>

> #### 파일 & 생성자 이름 - Pascal-case

- ClientSide

<BR>

> #### node & npm 버전 통일
- Node v16.14.2
- NPM v8.5.0