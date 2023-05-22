요청받을 주소 [get] : ( 적어주세요 )

### Client -> Server
```jsonc
{
  "userId" : 2018202048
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
      // 추가로 이 공지를 눌렀을 때 해당 과목의 공지사항 data를 가져올 수 있게, 식별할 수 있는 data가 필요함
      // ex) id: 1
      // 필요한거 적어주세요
    },
    // ...
  ]
}
```