+ ⭕: 토큰 필수
+ ❌: 토큰 필수 아님

+ `auth`
  1. ❌ `POST` - `/api/signup`: 회원가입
  1. ❌ `POST` - `/api/login`: 로그인
  1. ⭕ `POST` - `/api/logout`: 로그아웃

// 전용로그인 만들지 생각

+ `user`
  
  1. ⭕ `GET` - `/api/user/{userId}`: 마이페이지 조회
  1. ⭕ `PATCH` - `/api/user/{userId}`: 마이페이지 수정
  1. ⭕ `DELETE` - `/api/user/{userId}`:  회원탈퇴 

// 무한 스크롤 방식 생각

//question 하고 conversation 이 같이 있을 필요가있나 싶어서 일단 주석처리함

 + `question`
  1. ⭕ `POST` - `/api/question`: 질문 등록
  1. ⭕ `DELETE` - `/api/question/{questionId}`: 특정 질문 삭제


+ `conversation`
  1. ⭕ `POST` - `/api/conversation`: 대화글 생성
  1. ⭕ `PATCH` - `/api/conversation/{conversationId}`: 대화글 타이틀 수정
  1. ⭕ `GET` - `/api/conversation`: 대화글 리스트 조회
  1. ⭕ `GET` - `/api/conversation/{conversationId}`: 특정 대화글 조회
  1. ⭕ `DELETE` - `/api/conversation/{conversationId}`: 특정 대화글 삭제
  

+ `bookMark`
  1. ⭕ `POST` - `/api/bookMark`: 특정 질문 북마크 
  1. ⭕ `PATCH` - `/api/bookMark`: 특정 북마크한 질문 카테고리로 등록 // 바디에 북마크 아이디
  1. ⭕ `GET` - `/api/bookMark`: 북마크 리스트 조회
  1. ⭕ `DELETE` - `/api/bookMark/{bookMarkId}`: 특정 북마크 해제
  

+ `tag`
  1. ⭕ `POST` - `/api/tag`: 사용자가 tag 등록
  1. ⭕ `GET` - `/api/tag`: tag 목록 조회
  1. ⭕ `PATCH` - `/api/tag/{tagId}`: tag 이름 수정
  1. ⭕ `DELETE` - `/api/user/{tagId}`:  tag 삭제 




// 최신순으로 정렬
+ `history`
  
  1. ⭕ `GET` - `/api/history`: 히스토리 리스트 조회
  1. ⭕ `DELETE` - `/api/history/{historyId}`: 특정 히스토리 삭제
  
## Auth
인증 관련된 처리

### 0️⃣ 회원가입 ❌
`POST` - `/api/signup`

+ `Status Code`
  1. `201`: 유저 생성
  1. `409`: `name` or `email` 중복
  1. `500`: 서버 에러

+ `request`

```json
{
  "email": "a@naver.com",
  "password": "keyboard-cat",
  "name": "cookie"
}
```

+ `response`

```json
{
  "message": "회원가입에 성공했습니다.\n로그인 페이지로 이동됩니다."
}
```


 ### 2️⃣ 로그아웃 ⭕
`POST` - `/api/logout`

+ `Status Code`
  1. `200`: 로그아웃 성공
  1. `401`: 로그인 안하고 로그아웃 요청
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{}
```

+ `response`

```json
{
  "message": "로그아웃되었습니다.\n메인 페이지로 이동됩니다."
}
```


### 1️⃣ 특정 유저 조회 ❌

`GET` - `/api/user/{userId}`

+ `Status Code`
  1. `200`: 특정 유저 조회
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  "userId": 1
}
```

+ `response`

```json
{
  "message": "'이름1'님의 정보를 조회했습니다.",
  "user": {
    "id": 1,
    "name": "이름1"
    // 만약 본인이라면 "password"를 제외한 전체 정보 응답 ( email )
    // "email": "a@naver.com"
  }
}
```

### 2️⃣ 특정 유저 정보 수정 ⭕

`PATCH` - `/api/user/{userId}`

+ `Status Code`
  1. `200`: 특정 유저 정보 수정
  1. `403`: `email` | `name` 이 겹치는 경우
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  "userId": 1
}
```

+ `response`

```json
{
  "message": "'유저1'님의 정보를 수정했습니다.",
  "user": {
    "name": "유저1"
  }
}
```

### 3️⃣ 유저 삭제 ⭕

`DELETE` - `/api/user/{userId}`

+ `Status Code`
  1. `204`: 특정 유저 수정
  1. `403`: 권한이 없는 경우
  1. `404`: 삭제할 유저가 없는 경우
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  "userId": 1
}
```

+ `response`

```json
{
  "message": "'이름1'님의 회원탈퇴에 성공했습니다."
}
```


### 0️⃣ 질문 등록 ⭕

`POST` - `/api/question`

+ `Status Code`
  1. `201`: 질문 등록
  1. `403`: 등록 권한 없음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  "content": "<h1>대충</h1>\n<p>질문이 있어요</p>\n<code>const v = 10;</code>"
}
```

+ `response`

```json
{
  "message" : "질문을 등록했습니다."
}
```



### 4️⃣ 특정 질문 삭제 ⭕

`DELETE` - `/api/question/{questionId}`

+ `Status Code`
  1. `204`: 특정 질문 삭제
  1. `403`: 삭제 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  "questionId": 1
}
```

+ `response`

```json
{
  "message": "질문을 삭제했습니다."
}
```





### 0️⃣ 대화글 등록 ⭕

`POST` - `/api/conversation`

+ `Status Code`
  1. `201`: 질문 등록
  1. `403`: 등록 권한 없음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  "title" : "대화글의 제목",
  "content": "<h1>대충</h1>\n<p>질문이 있어요</p>\n<code>const v = 10;</code>"
}
```

+ `response`

```json
{
  "message" : "대화글을 등록했습니다."
}
```




### 1️⃣ 특정 대화글 조회 ⭕

`GET` - `/api/{conversationId}/conversation`

+ `Status Code`
  1. `200`: 질문들 조회
  1. `500`: 서버 에러

+ `request`

```json
{
"conversationId" : 1
}
```

+ `response`

```json
{
  "message" : "특정 대화글을 불러왔습니다.",
  "title" : 대화글 제목
  "questions": [
    {
      "id": 1,
      "content": "<h1>대충</h1>\n<p>질문이 있어요 - 1</p>\n<code>const v = 10;</code>",
      "createdAt": "시간값",
      "user": {
        "id": 1,
        "name": "유저 1"
      },
      "answerCount": 5
    },
    {
      "id": 1,
      "content": "<h1>대충</h1>\n<p>질문이 있어요 - 2</p>\n<code>const v = 20;</code>",
      "createdAt": "시간값",
      "user": {
        "id": 1,
        "name": "유저 1"
      },
      "answerCount": 5
    }
    // ...
  ]
}
```



### 4️⃣ 특정 대화글 삭제 ⭕

`DELETE` - `/api/conversation/{conversationId}`

+ `Status Code`
  1. `204`: 특정 질문 삭제
  1. `403`: 삭제 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  "conversationId": 1
}
```

+ `response`

```json
{
  "message": "특정 대화글을 삭제했습니다."
}
```



### 0️⃣ 대화글 전체 북마크 추가 ⭕

// 대화글 전체 등록
`POST` - `/api/{conversationId}/bookMark`


+ `Status Code`
  1. `201`: 특정 질문/답변 평가 성공
  1. `403`: 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  // 둘 중 하나
  "conversationId": 1,
}
```

+ `response`

```json
{
  "message" : "특정 대화글을 북마크로 등록했습니다."
}
```

### 0️⃣ 단일 질문 북마크 추가 ⭕

// 질문만 북마크 등록
`POST` - `/api/bookMark`


+ `Status Code`
  1. `201`: 특정 질문/답변 평가 성공
  1. `403`: 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  // 둘 중 하나
  "questionId": 1,
}
```

+ `response`

```json
{
  "message" : "북마크를 등록했습니다."
}
```





### 1️⃣ 북마크 삭제 ⭕

`DELETE` - `/api/bookMark`


+ `Status Code`
  1. `200`: 특정 질문/답변 평가 성공
  1. `403`: 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  // 둘 중 하나
  "bookMarkId": 1,

}
```

+ `response`

```json
{
  "message" : "북마크를 취소했습니다."
}
```




### 1️⃣ 히스토리 목록 조회 ⭕

`GET` - `/api/history`

+ `Status Code`
  1. `200`: 히스토리목록 조회
  1. `500`: 서버 에러

+ `request`

```json
{
  "memberId" : 1
}
```

+ `response`

```json
{
  "message" : "히스토리 목록을 불러왔습니다.",
  "conversation": [
    {
    "id" : 1
    "title" : "1대화글 제목"
    "question" : 대충 질문
    }
    {
    "id" : 2
    "title" : "2대화글 제목"
    "question" : 대충 질문
    }
    // ...
  ]
}
```



### 4️⃣ 히스토리의 특정 대화글 삭제 ⭕

`DELETE` - `/api/history/{conversationId}`

+ `Status Code`
  1. `204`: 특정 히스토리 삭제
  1. `403`: 삭제 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
}
```


### 0️⃣ 태그 추가 ⭕

// 대화글에 태크 추가
`POST` - `/api/{conversationId}/tag`


+ `Status Code`
  1. `201`: 특정 태그 등록 성공
  1. `403`: 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  // 둘 중 하나
  "conversationId": 1,
}
```

+ `response`

```json
{
  "message" : "특정 대화글에 태그를 등록했습니다."
}
```


### 1️⃣ 태그들 조회 ⭕

`GET` - `/api/tag`

+ `Status Code`
  1. `200`: 태그들 조회
  1. `500`: 서버 에러

+ `request`

```json
{
"memberId" : 1
}
```

+ `response`

```json
{
  "message": "태그들 2개를 불러왔습니다.",
  "questions": [
    {
      "id": 1,
      "title": "태그 제목 1",
      "user": {
        "id": 1,
        "name": "유저 1"
      },
      "tagCount": 5
    },
    {
      "id": 1,
      "title": "질문 제목 2",
      "content": "<h1>대충</h1>\n<p>질문이 있어요 - 2</p>\n<code>const v = 20;</code>",
      "user": {
        "id": 1,
        "name": "유저 1"
      },
      "tagCount": 5
    }
    // ...
  ]
}
```


### 1️⃣ 태그 삭제 ⭕

`DELETE` - `/api/{tagId}/tag`


+ `Status Code`
  1. `200`: 태그 삭제 성공
  1. `403`: 권한 없음
  1. `404`: 존재하지 않음
  1. `500`: 서버 에러

+ `request`

```json
// Header: { Authorization: <token> }

{
  // 둘 중 하나
  "tagId": 1,

}
```

+ `response`

```json
{
  "message" : "태그를 취소했습니다."
}
```
