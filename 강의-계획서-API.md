# 🟩 강의 계획서 받기
요청받을 주소 [get] : /syllabus/read?
### Client -> Server
```jsonc
{
  subjectId : 1
}
```
### Server -> Client
```jsonc
{
    "name": "소프트웨어공학",
    "credit": 3,
    "code": "H020-4-0846-01",
    "content": null,
    "professor": "이기훈",
    "personnel": 50,
    "when": [
        {
            "day": 0,
            "time": [
                5
            ]
        },
        {
            "day": 2,
            "time": [
                6
            ]
        }
    ]
}
```

- - -

# 🟩 강의 계획서 쓰기
요청받을 주소 [POST] : /syllabus/write
### Client -> Server
```jsonc
{
  //body
  subjectId : 1,
  content = "이 과목은 소프트웨어공학입니다." 
}
```
### Server -> Client
```jsonc
{
   1 //subjectId
}
```

