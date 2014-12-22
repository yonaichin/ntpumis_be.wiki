#Thesis
### List ###
* description:列出論文資料
* method: POST
* api: /thesis/list
* response:
```json
[  
   {  
      "id":1,
      "name_c":"論文一",
      "name_e":"thesis1",
      "year":101,
      "student_id":1,
      "teacher_id":2,
      "conference":"2"
   },
   {  
      "id":2,
      "name_c":"論文2",
      "name_e":"thesis2",
      "year":100,
      "student_id":2,
      "teacher_id":3,
      "conference":null
   }
]
```
### create ###
* description:建立論文資料
* method: POST
* api: /thesis/create
* payload: 
```json
{
  "id": 1,
  "name_c": "論文一",
  "name_e": "thesis1",
  "year": 101,
  "student_id": 1,
  "teacher_id": 2,
  "conference": "咧拎刀"
}
```

* response:
```json
{
  "status": "success",
  "id": 8,
  "createTime": "2014-12-22T06:23:22.227Z"
}
```
### detail ###
* description:單筆論文資料
* method: POST
* api: /thesis/detail/:thesisId
* response:
```json
{
  "id": 1,
  "name_c": "論文一",
  "name_e": "thesis1",
  "year": 101,
  "student_id": 1,
  "teacher_id": 2,
  "conference": "很猛DER研討會"
}
```