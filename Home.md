
#API
### Thesis List ###
* description:列出論文資料
* method: POST
* api: /thesis/list
* option: type("thesis"|"publication")
* payload: 
```json
{
  "thesis_type":"thesis" 
}
```
* response:
```json
[
 {
   "id": 1,
   "name": "消防災害現場通報輔助管制系統 -以新北市火警救災為例",
   "year": 103,
   "student_id": "高靜蘭",
   "teacher_name": "方鄒昭聰 ",
   "conference": ""
 },
 {
   "id": 2,
   "name": "產品類型、認知價值、認知風險對通路選擇之影響",
   "year": 102,
   "student_id": "毛昱翔",
   "teacher_name": "何政勳 ",
   "conference": ""
 },
]
```

### Teacher List ###
* description:列出老師資料
* method: POST
* api: /teacher/list
* option: locale("tw"|null)
* payload: 
```json
{
  "locale":"tw"
}
```
* response:
```json
[
{
"id": 1,
    "name": "溫演福",
    "office": "法律學院8樓29室",
    "domain": "雲端運算、行動商務技術、RFID整合應用、無線通訊網路",
    "degree": "國立臺灣大學資管博士",
    "title": "副教授",
    "title_priority": 1,
    "is_chair": true,
    "email": "yeanfu@mail.ntpu.edu.tw",
    "tel": "02-86741111",
    "extension": "66897",
    "employ_type": 0,
    "image_url": "http://ntpumis-files2015.ddns.net/images/faculty/wef.jpg"
  },
  {
    "id": 2,
    "name": "汪志堅",
    "office": "商學大樓6樓12室",
    "domain": "資訊網路行銷、網路行為、電子商務、知識管理",
    "degree": "國立中興大學企業管理博士",
    "title": "教授",
    "title_priority": 0,
    "is_chair": false,
    "email": "wangson@mail.ntpu.edu.tw",
    "tel": "(02)8674-1111",
    "extension": "66673",
    "employ_type": 0,
    "image_url": "http://ntpumis-files2015.ddns.net/images/faculty/wangson.jpg"
  }
]