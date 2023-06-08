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
      "semester" : "2023학년도 1학기",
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
요청받을 주소 [get] : http://localhost:8080/api/assignment/{studentId}/{classId}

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

# 🟩 해당 과목 자료실 리스트 받기
요청받을 주소 [get] : http://localhost:8080/api/data/{studentId}/{classId}

### Server -> Client
```jsonc
{
    "data": [
        {
            "title": "자료2 ",
            "time": "2023-06-12",
            "writer": "임강호",
            "id": 7
        },
        {
            "title": "자료3 ",
            "time": "2023-06-11",
            "writer": "임강호",
            "id": 8
        },
        {
            "title": "자료1 ",
            "time": "2023-06-10",
            "writer": "임강호",
            "id": 6
        }
    ]
}
```
- - -

# 🟩 해당 과목 자료실 조회
요청받을 주소 [get] : http://localhost:8080/api/data/detail/{postId}

### Server -> Client
```jsonc
{
    "title": "과제1 ",
    "content": "입니다",
    "writer": "임강호",
    "time": "2023-06-10",
    "result": 1,
    "link": "http://localhost:8080/file/download/10",
    "fileName": "07_Design_and_Implementation.pptx"
}
```
- - -
