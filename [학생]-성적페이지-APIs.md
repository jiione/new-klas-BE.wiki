# 🟩 성적 데이터 받기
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
  "gradeAverages" : [
    {
      "semesterName" : "2023학년도 1학기",
      "totalGrade" : 19,
      "gradeAverage" : 4.2
    },
    // ...
  ],
  "grades" : [
    {
      "semesterName" : "2018학년도 1학기",
      "classes" : [
        {
          "className" : "소프트웨어공학1",
          "credit" : 3,
          "score" : "A+"
        },
        // ...
      ]
    },
    // ...
  ]
}
```
- - -

