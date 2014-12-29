#Thesis
### list ###
* description:列出論文資料
* method: POST
* api: /thesis/list
* option: type("thesis"|"publication")
* payload: 
```json
{
  "type":"thesis" 
}
```
* response:
```json
[
  {
    "id": 1,
    "name_c": "論文2222222",
    "name_e": "thesi23123s1",
    "year": 101,
    "student_id": "王大明",
    "teacher_name": "江義平",
    "conference": "研討會1"
  },
  {
    "id": 3,
    "name_c": "論文3",
    "name_e": "thesis3",
    "year": 100,
    "student_id": "陳氏念",
    "teacher_name": "汪志堅",
    "conference": "研討會4"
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
  "name_c": "論文2222222",
  "name_e": "thesi23123s1",
  "year": 101,
  "student_name": "王大明",
  "teacher_name": "江義平",
  "conference": "研討會1"
}
```

### update ###
* description:更新論文資料
* method: POST
* api: /thesis/update/:thesisId
* payload: 
```json
{
  "name_c": "論文2222223",
  "name_e": "thesi23123s1",
  "year": 101,
  "student_id": "2",
  "teacher_id": "1",
  "conference": "研討會2"
}
```
* response:
```json
{
  "id": 1,
  "status": "successfully updated"
}
```
### delete ###
* description:刪除論文資料
* method: POST
* api: /thesis/delete/:thesisId
* response:
```json
{
  "status": "successfully deleted"
}
```