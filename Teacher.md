#Teacher
### List ###
* description:列出老師資料
* method: POST
* api: /teacher/list
* option: locale(en|zh-tw)
* payload: 
```json
{
  "locale": "zh-tw"
}
```

* response:
```json
[  
   {  
      "id":1,
      "name":"方鄒昭聰",
      "office":"商學院 812",
      "domain":"資訊系統發展與轉型、資料庫設計與管理、智慧型系統",
      "degree":"淡江大學 管理科學博士",
      "title":"副教授",
      "title_priority":1,
      "is_chair":false,
      "email":"ctfang@gmail.com",
      "tel":"(02)8674-1111",
      "extension":"66873",
      "employ_type":1
   },
   {  
      "id":2,
      "name":"江義平",
      "office":"人文學院 715",
      "domain":"網路市場調查研究、網路消費行為、網路行銷、電子商務",
      "degree":"國立中興大學 企業管理博士",
      "title":"教授",
      "title_priority":1,
      "is_chair":false,
      "email":"ipchiang@mail.ntpu.edu.tw",
      "tel":"(02)8674-1111",
      "extension":"66673",
      "employ_type":1
   }
]
```
