# 🟩 수강학기 및 수강과목 데이터 받기
요청받을 주소 [get] : http://localhost:8080/api/lecture/{studentId}
### Client -> Server
```jsonc
{
  ex : http://localhost:8080/api/lecture/2018202015
}
```
### Server -> Client
```jsonc
{
  "semesters" : [
    {
      "semesterName" : "2023학년도 1학기",
      "classes" : [
        {
          "className" : "운영체제",
          "classId" : 8458
        },
        // ...
      ]
    },
    // ...
  ];
}
```
- - -

# 🟩 해당 과목 공지사항 리스트 받기
요청받을 주소 [get] : http://localhost:8080/api/notice/{studentId}/{classId}

### Client -> Server
```jsonc
{
  위와 동일
}
```
### Server -> Client
```jsonc
{
  "notices" : [
    {
      "title": "오늘 휴강",
      "time": "2023-05-12",
      "writer" : "writer",
      "id" : "1"
    },
    // ...
  ]
}
```
- - -

# 🟩 해당 과목 과제 리스트 받기
요청받을 주소 [get] : http://localhost:8080/api/notice/{studentId}/{classId}

### Client -> Server
```jsonc
{

}
```
### Server -> Client
```jsonc
{
  "subjects" : [
    {
      "title": "오늘 휴강",
      "time": "2023-05-12",
      "deadline" : "2023-06-10",
      "id" : "1"
    },
    // ...
  ]
}
```
- - -
# 🟩 해당 과목 교수님 정보 받기
요청받을 주소 [get] :

### Client -> Server
```jsonc
{
  "classId" : 8458
}
```
### Server -> Client
```jsonc
{
  "professor" : 
    {
      "name": "이기훈"
    },
}
```
- - -
# 🟩 공지사항 작성
요청받을 주소 [get] :

### Client -> Server
```jsonc
{
  "classid" : 8348,
  "title" : "hi",
  "content" : "안녕하세요"
}
```
### Server -> Client
```jsonc
{
  
}
```
- - -
# 🟩 수강중인 학생 데이터 받기
요청받을 주소 [get] :

### Client -> Server
```jsonc
{
  "classid" : 8348
}
```
### Server -> Client
```jsonc
{
  "students" = [
  {
    "studentId": 2018202048,
    "studentName": "이민재",
    "score": '' // 부여됐으면 값이 있고 아님 없음
  },
  {
    "studentId": 2018202043,
    "studentName": "이민재2",
    "score": 'A+'
  },
  // ...
];
}
```
- - -
# 🟩 수강중인 학생 성적 부여
요청받을 주소 [put] :

### Client -> Server
```jsonc
{
  "scores" : [
    {
      "studentId" : 2018202048,
      "score" : "A+"
    },
    // ...
  ]
}
```
### Server -> Client
```jsonc
{
  "result" : true
}
```
- - -