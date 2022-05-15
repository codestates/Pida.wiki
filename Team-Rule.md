# :zap: TEAM ACHIEVEMENT 
#### 프로젝트를 통해 이루고자 하는 목표
- **윈윈**: 팀 전원 적절한 **역할 수행**을 통해, 취업을 위한 포트폴리오 만들기 :1st_place_medal: 
- **완성**: **완성**에 목표를 두되, **완성도**도 충분히 갈고 닦을 수 있도록 하기 :medal_military:


# :scroll: TEAM RULES

## :+1: TO DO
> #### 커뮤니케이션
  * **회의**: 솔직하게, 그러나 **존중, 배려, 경청**으로 소통합니다. :)
  * **연락**: 개인 사정이나 피치 못 할 상황이 일어난다면 충분히 연락을 취합니다.
  * **질문**: 이해, 납득되지 않은 부분은 그 자리에서 소통합니다.

<BR>

> #### 진행
  * **의결**: 원칙적으로는 만장일치로 진행하지만, 이견이 좁혀지지 않는다면 다수결로 결정합니다.
  * **일정**
    * 합의된 일정을 최우선 순위에 두고 프로젝트를 진행합니다.
    * **주중** 
      * 09:00 ~ 09:30 : 스탠드 업 미팅
      * 09:30 ~ 22:00 : 프로젝트 작업 진행
      * 22:00 ~ 23:00 : 쿨다운 미팅 - 코드 리뷰 실시, 익일 액션 아이템 논의
      * 23:00 ~       : 추가 작업 -> 자유롭게 하되, 최소 수면 시간(6H) 준수
    * **휴식**
      * 12:00 ~ 13:00 : 점심 식사
      * 18:00 ~ 20:00 : 저녁 식사, 개인 활동
    * **주말**
      * 주말에는 코드 작성보단, 자료 조사 및 공부 (최대한 연락 지양)
      * 매주 금요일 쿨다운 미팅 때 할 일 공유 및 의결


<BR>

> #### 지속 가능한 개발
  * 멘탈 및 피지컬 건강 유지를 위해, 아래 원칙 준수 부탁드립니다. :)
    * 수면 보장 (6H)
    * 작업 상한 (~01:00)
  * 진행 상황 공유는 물론, 팀 구성원 각자를 위해 dev-log 작성

<BR>

> #### 모두를 위해
  * 'TO DO'를 준수합니다.
  * 미합의 PUSH, MERGE 는 지양합니다.
  * 사전 연락 없이 지각, 불참은 지양합니다.
  * '지속 가능한 개발' 을 위해 노력합시다. :)

<BR><BR>

## :computer: DEV RULES
> #### COMMIT RULES

1. 한 줄로 설명이 가능하다면 제목 작성만으로도 OK
2. 제목과 본문은 개행으로 구분합니다.
3. 제목은 영문 기준 50자 이내로 작성하되, 첫 글자는 대문자로 작성합니다.
4. 제목 끝에 `.` 는 X
5. 제목은 명령법(imperative mood)으로 작성합니다.
6. 본문은 `무엇`을, `왜` 변경했는지에 주안을 두고 작성합니다.
7. Commit Type (표)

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
|DELETE    |폴더 삭제    |

<BR>

> #### CODE STYLE

1. 탭 사용(간격 2칸), space X
2. 오직 single quote만 사용합니다.
3. 템플릿 리터럴(``)을 사용합니다. 표현식 삽입법은 사용하지 않습니다.
3. var 는 사용하지 않습니다.
4. 키워드 다음엔 스페이스 하나를 띄웁니다.
5. 코드 스타일 프리티어 설정은 아래 코드 스니펫과 같습니다.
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
|feature|feature/branch-name|dev에 병합|
|hotfix|hotfix/error-name*|메인에 병합|
* error-name 에는 수정한 에러 사항을 간략히 기재

![image](https://user-images.githubusercontent.com/93461412/161895871-c673bf1b-e63f-4991-b6e5-2f2c299edfd9.png)

<BR>


<BR>

> #### 변수 이름 - Camel-case

- clientLogin

<BR>

> #### 파일 & 생성자 이름 - Pascal-case

- ClientSide

<BR>

> #### 스택 버전
- 토글 확인 :)
- 스택 버전은 모두 통일하기

<details>
<summary>back-end</summary>
<div markdown="1">       

|스택    |버전    |
|:--|:--|
|Node   |16.14.2    |
|NPM    |8.5.0      |
|axios  |0.22.0|
|bcrypt |5.0.1|
|cookie-parser|1.4.4|
|cors|2.8.5|
|dotenv|16.0.0|
|express|4.18.0|
|pm2|5.2.0|
|helmet|5.0.2|
|jsonwebtoken|8.5.1|
|morgan|1.9.1|
|mysql2|2.3.3|
|nodemon|2.0.15|
|prettier|2.6.2|
|sequelize|6.19.0|
|sequelize-cli|6.4.1|
|aws-sdk|2.1125.0|
|multer|1.4.4|
|multer-s3|2.10.0|
|nanoid|3.3.4|
|ejs|3.1.7|
|nodemailer|6.7.5|
|emoji-regex|10.1.0|

</div>
</details>


<details>
<summary>front-end</summary>
<div markdown="1">       

|스택    |버전    |
|:--|:--|
|axios|0.22.0|
|react|18.0.0|
|react-dom|18.0.0|
|react-router-dom|5.3.0|
|react-scripts|5.0.1|
|web-vitals|2.1.4|
|styled-components|5.3.1|

</div>
</details>


