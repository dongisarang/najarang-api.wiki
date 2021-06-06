# API [/api]

## 응답 형식
<br>

### - List Data (extends Common Data)
<br>

#### 요청파라미터 (/api/...?size=1&page=2)

|항목|타입|설명|
|:---|:---|:---|
|size|integer|목록 조회시 가져올 데이터 개수(defulat: 10)|
|page|integer|시작 페이지(defulat: 1)|

#### 응답데이터

|항목|타입|설명|
|:---|:---|:---|
|list|array|데이터|
|totalPage|integer|총 페이지수|
|currPage|integer|현재 페이지|
|totalElements|integer|전체 데이터 개수|
|limit|integer|한 페이지에 가져오는 개수|
-------------
### - Single Data <T> (extends Common Data)
<br>

#### 응답데이터

|항목|타입|설명|
|:---|:---|:---|
|result|T|리턴 값|
<br>

### - Common Data
<br>

#### 응답데이터

|항목|타입|설명|
|:---|:---|:---|
|code|integer|코드|
|msg|string|success or fail|
-------------
## 기능
<br>

### - 로그인 

<br>

    POST /signin

#### 요청데이터

|항목|타입|설명|
|:---|:---|:---|
|email|string|이메일|
|provider|string|로그인 플랫폼 타입|

#### 응답데이터 (Single Data)

|항목|타입|설명|
|:---|:---|:---|
|result|string|액세스 토큰|

-------------
### - 회원가입

<br>

    POST /signup

#### 요청데이터

|항목|타입|설명|
|:---|:---|:---|
|email|string|이메일|
|provider|string|로그인 플랫폼 타입|
|nickname|string|닉네임|
|interestedTopic|string|관심있는 토픽. ex) [{"id":1, "name": "운동"}]|

#### 응답데이터 (Common Data)

-------------
### - 토픽 리스트

<br>

    GET /topics

#### 응답데이터 (List Data)

|항목|타입|설명|
|:---|:---|:---|
|id|integer|토픽 고유 id|
|name|string|토픽이름|

-------------
### - 게시물 생성

<br>

    POST /boards

#### 요청데이터

|항목|타입|설명|
|:---|:---|:---|
|title|integer|제목|
|content|string|내용|
|topicId|integer|토픽 아이디|
|files|MultipartFile[]|이미지들|

#### 응답데이터 (Single Data)

|항목|타입|설명|
|:---|:---|:---|
|result|Board|삽입된 객체|

-------------
### - 게시물 리스트 조회

<br>

    GET /boards

#### 파라미터

|항목|타입|설명|필수|
|:---|:---|:---|:---|
|topicId|long|토픽 아이디|x|

#### 응답데이터 (List Data)

|항목|타입|설명|
|:---|:---|:---|
|created|string|생성일|
|modified|string|수정일|
|id|integer|board 고유 id|
|title|string|제목|
|content|string|내용|
|user|User|유저 정보|
|topic|Topic|토픽 정보|
|likeCount|integer|좋아요 숫자|
|hitCount|integer|조회수 숫자|
|imageUrls|string[]|이미지 문자열 배열|
-------------
### - 게시물 단건 조회

<br>

    GET /boards/{board_id}

#### 응답데이터 (Single Data)

|항목|타입|설명|
|:---|:---|:---|
|created|string|생성일|
|modified|string|수정일|
|id|integer|board 고유 id|
|title|string|제목|
|content|string|내용|
|user|User|유저 정보|
|topic|Topic|토픽 정보|
|likeCount|integer|좋아요 숫자|
|hitCount|integer|조회수 숫자|
|imageUrls|string[]|이미지 문자열 배열|
-------------
### - 게시물 수정

<br>

    PUT /boards/{board_id}

#### 요청데이터

|항목|타입|설명|
|:---|:---|:---|
|title|string|제목|
|content|string|내용|
|topicId|integer|토픽 아이디|

#### 응답데이터 (Single Data)

|항목|타입|설명|
|:---|:---|:---|
|created|string|생성일|
|modified|string|수정일|
|id|integer|board 고유 id|
|title|string|제목|
|content|string|내용|
|user|User|유저 정보|
|topic|Topic|토픽 정보|
|likeCount|integer|좋아요 숫자|
|hitCount|integer|조회수 숫자|
|imageUrls|string[]|이미지 문자열 배열|

<br>
※ 수정시 이미지 수정은 안됨 TODO

-------------
### - 게시물 삭제

<br>

    DELETE /boards/{board_id}

#### 응답데이터 (Common Data)

-------------
### - 댓글 생성

<br>

    POST /comments

#### 요청데이터

|항목|타입|설명|
|:---|:---|:---|
|content|string|내용|
|boardId|integer|게시글 아이디|

#### 응답데이터 (Single Data)

|항목|타입|설명|
|:---|:---|:---|
|result|Comment|삽입된 객체|

-------------
### - 댓글 리스트 조회

<br>

    GET /comments

#### 파라미터

|항목|타입|설명|필수|
|:---|:---|:---|:---|
|boardId|long|게시글 아이디|x|

#### 응답데이터 (List Data)

|항목|타입|설명|
|:---|:---|:---|
|created|string|생성일|
|modified|string|수정일|
|id|integer|comment 고유 id|
|content|string|내용|
|user|User|유저 정보|
|boardId|long|게시글 아이디|

-------------
### - 댓글 수정

<br>

    PUT /comments/{comment_id}

#### 요청데이터

|항목|타입|설명|
|:---|:---|:---|
|content|string|내용|

#### 응답데이터 (Single Data)

|항목|타입|설명|
|:---|:---|:---|
|created|string|생성일|
|modified|string|수정일|
|id|integer|board 고유 id|
|content|string|내용|
|user|User|유저 정보|
|boardId|long|게시글 아이디|

-------------
### - 댓글 삭제

<br>

    DELETE /comments/{comment_id}

#### 응답데이터 (Common Data)
