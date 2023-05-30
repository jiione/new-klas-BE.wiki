# 🟩 수강학기 데이터 받기
요청받을 주소 [get] : /main/semesters?

### Client -> Server
```jsonc
{
  "studentId" : 2018202048
}
```
### Server -> Client
```jsonc
{
  "semesters" : ['2023년도 1학기', '2023년도 2학기', '2022년도 1학기', '2022년도 2학기'];
}
```
- - -

# 🟩 최근 5개 공지사항 받기
요청받을 주소 [get] : /main/notice?

### Client -> Server
```jsonc
{
  "studentId" : 2018202048
}
```
### Server -> Client
```jsonc
{
  "notices" : [
    {
      "title": "오늘 휴강",
      "name": "소프트웨어공학",
      "time": "2023-05-12",
      "writer" : "writer",
      "id" : "1"
      // 추가로 이 공지를 눌렀을 때 해당 과목의 공지사항 data를 가져올 수 있게, 식별할 수 있는 data가 필요함
      // ex) id: 1
      // 필요한거 적어주세요
    },
    // ...
  ]
}
```
- - -

# 🟩 수강 시간표 데이터 받기
요청받을 주소 [get] : ( 적어주세요 )

### Client -> Server
```jsonc
{
  "studentId" : 2018202048,
  "semester" : "2023학년도 1학기"
}
```
### Server -> Client
```jsonc
{
  "classes" : [
    {
      classId: 8458,
      className: '소프트웨어공학',
      professor: '이기훈',
      when: [
        {
          day: 0, // 월 0 화 1 수 2 ...
          time: [0, 1] // 0교시 1교시
        },
        {
          day: 0,
          time: [0, 1]
        }
      ]
    },
    // ...
  ];
}
```
- - -