# 🟩 수강학기 및 수강과목 데이터 받기
요청받을 주소 [get] : (적어주세요)

### Client -> Server
```jsonc
{
  "studentId" : 2018202048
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
요청받을 주소 [get] : ( 적어주세요 )

### Client -> Server
```jsonc
{
  "userId" : 2018202048,
  "classId" : 8458
}
```
### Server -> Client
```jsonc
{
  "notices" : [
    {
      "title": "오늘 휴강",
      "time": "2023-05-12 10:00",
      "writer" : "writer",
      "id" : "1"
    },
    // ...
  ]
}
```
- - -

# 🟩 해당 과목 과제 리스트 받기
요청받을 주소 [get] : ( 적어주세요 )

### Client -> Server
```jsonc
{
  "userId" : 2018202048,
  "classId" : 8458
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