 # 🟩 강의 검색 or 교수 검색 API
요청받을 주소 [get] : http://localhost:8080/api/search/{studentId}?year=2023&semester=1&search=''

### Client -> Server
```jsonc
{
  search에 교수명 or 과목 검색하면 해당 과목 정보 조회 search에 아무것도 입력 안하면 모든 강의 정보 조회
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
    "credit": 3,
    "personnel": 100,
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

# 🟩 장바구니 등록
요청받을 주소 [post] : http://localhost:8080/api/register/basket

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
   아이디나 과목 번호 잘못 넘기면 400 error
}
```
- - -

# 🟩 과목 수강신청하기
요청받을 주소 [get] : http://localhost:8080/api/basket/{studentId}

### Server -> Client
```jsonc
{
    "classes": [
        {
            "classId": 1,
            "className": "스프링 입문",
            "professor": "유해찬",
            "credit": 3, // 학점
            "personnel": 100, //수강인원
            "when": [
                {
                    "day": 1,
                    "time": [
                        1,
                        2
                    ]
                }
            ]
        },
        {
            "classId": 2,
            "className": "스프링의 정석",
            "professor": "유해찬",
            "credit": 3,
            "personnel": 100,
            "when": [
                {
                    "day": 0,
                    "time": [
                        1,
                        2
                    ]
                },
                {
                    "day": 2,
                    "time": [
                        3,
                        4
                    ]
                }
            ]
        }
    ]
}
```
- - -


# 🟩  수강신청
요청받을 주소 [post] : http://localhost:8080/api/register/subject

### Client -> Server
```jsonc
{
    "studentId": 2018202015,
    "classId": 3,
    "year": 2023,
    "semester": 1
}
```
### Server -> Client
```jsonc
{
   아이디나 과목 번호 잘못 넘기면 400 error
   22학점 초과,시간 겹치기, 정원 초과, 이미 등록된 강의 요청해도 400error

}
```
- - -

# 🟩  수강목록 삭제
요청받을 주소 [delete] : http://localhost:8080/api/delete/subject/{sudentId}/{classId}?year=2023&semester=1


### Server -> Client
```jsonc
{
   아이디나 과목 번호, 수강 학기 잘못 넘기면 400 error

}
```
- - -