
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
