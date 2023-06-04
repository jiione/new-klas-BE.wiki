 # 🟩 강의 검색 or 교수 검색 API
요청받을 주소 [get] : http://localhost:8080/api/search/{studentId}?year=2023&semester=1&search=''

### Client -> Server
```jsonc
{
  search에 교수명 or 과목 검색하면 해당 과목 정보 조회 search에 아무것도 입력 안하면 모든 강의 정보 조
}
```
### Server -> Client
```jsonc
{
  "classes" : [
  {
    "classId": 8458,
    "className": '소프트웨어공학',
    "professor": '이기훈',
    "when": [
        { 
            "day": 0, // 월 0 화 1 수 2 ...
            "time": [0, 1] // 0교시 1교시
        },
        { 
            "day": 0, 
            "time": [0, 1] 
        },
        // ...
    ],
  },
  // ...
  ]
}
```
- - -
# 🟩 강의 데이터 받기
요청받을 주소 [get] : (적어주세요)

### Client -> Server
```jsonc
{
  
}
```
### Server -> Client
```jsonc
{
  "classes" : [
  {
    "classId": 8458,
    "className": '소프트웨어공학',
    "professor": '이기훈',
    "when": [
        { 
            "day": 0, // 월 0 화 1 수 2 ...
            "time": [0, 1] // 0교시 1교시
        },
        { 
            "day": 0, 
            "time": [0, 1] 
        },
        // ...
    ],
  },
  // ...
  ]
}
```
- - -

# 🟩 과목 수강신청하기
요청받을 주소 [get] : (적어주세요)

### Client -> Server
```jsonc
{
  "studentId" : 2018202048
  "classId" : 8458
}
```
### Server -> Client
```jsonc
{
  "result" : false, // 신청 결과
  "msg" : "수강인원 정원 다 찼음" 
}
```
- - -
