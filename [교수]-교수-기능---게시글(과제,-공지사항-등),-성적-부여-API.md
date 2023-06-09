# 🟩 게시글 쓰기(공지사항 : 0, 자료실 : 1, 과제 : 3)
요청받을 주소 [POST] : /write/post
### Client -> Server
```jsonc
{
  subjectId = 1,
  code = 0,
  writer = "이기훈", //본인으로 수정 예정
  title = "title",
  content = "content"
  deadline = "2023-12-12 12:12:12" //과제 아니면 null
}
```
### Server -> Client
```jsonc
{
   1 //postId  
}
```
- - -

# 🟩 게시글 수정
요청받을 주소 [DELETE] : /delete/post?
### Client -> Server
```jsonc
{
  "postId" :1
}
```
- - -

# 🟩 게시글 삭제
요청받을 주소 [PATCH] : /update/post
### Client -> Server
```jsonc
{
  "postId" : 1,
  "title" : "title",
  "content" : "content",
  "deadline" : "2020-12-12 12:12:12"

}
```
### Server -> Client
```jsonc
{
  1//post_id
 }
```


---

# 🟩 성적 부여
요청받을 주소 [POST] : /give/grade
### Client -> Server
```jsonc
{
  studentId = 2018202014,
  score = "A+",
  subjectId = 1
}
```
### Server -> Client
```jsonc
{
   1 //courseId  
}
```
- - -

# 🟩 수강 학생 조회
요청받을 주소 [GET] : /course/list
### Client -> Server
```jsonc
{
  "classId" : 12
}
```
### Server -> Client
```jsonc
{
   "students":[
    { 
      "studentName": "이민재",
      "studentId" : 2018202048
      "studentScore": ""
    },
  // ...
  ]
}
```

---

# 🟩 과제 게시판 조회
요청받을 주소 [GET] : professor/read/assignment?
### Client -> Server
```jsonc
{
  postId = 4,
  }
```
### Server -> Client
```jsonc
{
    "id": 4,
    "title": "소프공 1차 프로젝트",
    "content": "제출바랍니다.",
    "writer": "이기훈",
    "time": "2023-06-08 00:00:00",
    "deadline": "2023-07-01 00:00:00",
    "files": [
        {
            "title": "Example Title",
            "studentId": 2018202014,
            "fileName": "01_Introduction.pdf",
            "link": "http://localhost:8080/file/download/3"
        },
        {
            "title": "Example Title",
            "studentId": 2018202014,
            "fileName": "2차_프로젝트.pdf",
            "link": "http://localhost:8080/file/download/4"
        }
    ]
}
```

---


