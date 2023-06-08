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