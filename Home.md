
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
```

### Post List ###
* description:列出公告資料
* method: POST
* api: /posts/list
* response:
```json
[
  {
    "id": "99a3c1af-3ecd-4537-ad91-f84f48b44ebf",
    "title": "2015第18屆科際整合管理研討會",
    "description": "本次研討會以企業管理中跨功能之議題為範圍，舉辦公開徵稿之學術論文發表。\ \ 主辦單位：東吳大學企業管理學系\ \ 投稿截止日期：2015年05月04日(一)\ \ 審查結果通知：2015年05月11日(一)\ \ 定稿截止日期：2015年05月18日(一)\ \ 舉辦時間地點：2015年06月07日(日)，台北市貴陽街一段56號 東吳大學城中校區",
    "description_text": "本次研討會以企業管理中跨功能之議題為範圍，舉辦公開徵稿之學術論文發表。\ \ 主辦單位：東吳大學企業管理學系\ \ 投稿截止日期：2015年05月04日(一)\ \ 審查結果通知：2015年05月11日(一)\ \ 定稿截止日期：2015年05月18日(一)\ \ 舉辦時間地點：2015年06月07日(日)，台北市貴陽街一段56號 東吳大學城中校區",
    "post_type": "conference",
    "end_date": null,
    "download_link": "",
    "created_at": "2015/04/13"
  },
  {
    "id": "560ff9c9-7446-4b50-a0a6-d50c282c12cd",
    "title": "2015第十六屆電子化企業經營管理理論暨實務研討會",
    "description": "投稿方式 ：\ \ 1.摘要投稿，中英文不拘，至少5頁（A4紙張），內容須包含論文題目、 作者姓名、E-Mail，摘要內容請參考摘要投稿範例。\ \ 2.本會議之論文摘要集紙本將申請ISBN序號。\ \ 收件方式 ：\ \ 1.論文一律採線上投稿。\ \ 2.匿名審稿：邀請專家學者審查稿件，推薦論文至研討會宣讀。\ \ 3.最佳論文：本研討會將頒發『最佳論文獎』， 推薦至「管理與系統(TSSCI)與「電子商務學報(TSSCI)」。\ \ 重要時程 ：\ \ 1.論文全或至少 5頁摘要，截稿時間：2015年3月15日\ \ 2.論文審查結果通知：2015年4月15日\ \ 3.論文全定稿截止時間：2015年5月15日\ \ 4.研討會時間：2015年5月29日（星期五）\ \ 研討會地點：大葉大學\ \ 聯絡人：資訊管理學系 黃淑敏 小姐\ \ E-Mail: im5120@mail.dyu.edu.tw\ \ Tel：（ 04）8511888 ext. 3131 FAX：（04）8511500",
    "description_text": "投稿方式 ：\ \ 1.摘要投稿，中英文不拘，至少5頁（A4紙張），內容須包含論文題目、 作者姓名、E-Mail，摘要內容請參考摘要投稿範例。\ \ 2.本會議之論文摘要集紙本將申請ISBN序號。\ \ 收件方式 ：\ \ 1.論文一律採線上投稿。\ \ 2.匿名審稿：邀請專家學者審查稿件，推薦論文至研討會宣讀。\ \ 3.最佳論文：本研討會將頒發『最佳論文獎』， 推薦至「管理與系統(TSSCI)與「電子商務學報(TSSCI)」。\ \ 重要時程 ：\ \ 1.論文全或至少 5頁摘要，截稿時間：2015年3月15日\ \ 2.論文審查結果通知：2015年4月15日\ \ 3.論文全定稿截止時間：2015年5月15日\ \ 4.研討會時間：2015年5月29日（星期五）\ \ 研討會地點：大葉大學\ \ 聯絡人：資訊管理學系 黃淑敏 小姐\ \ E-Mail: im5120@mail.dyu.edu.tw\ \ Tel：（ 04）8511888 ext. 3131 FAX：（04）8511500",
    "post_type": "conference",
    "end_date": null,
    "download_link": "",
    "created_at": "2015/04/13"
  }
]
```

### Event List ###
* description:列出活動資料
* method: POST
* api: /events/list
* response:
```json
[
 {
    "id": "908cb690-63c6-423b-80d1-f73dfcf08f1b",
    "title": "資訊管理系列演講",
    "description": "永豐銀行資訊處張瑞庭先生",
    "event_type": "專題演講",
    "start_time": "2015/06/09 21:00",
    "end_time": "2015/06/09 23:00",
    "start": "2015/06/09 21:00",
    "end": "2015/06/09 23:00",
    "created_at": "2015/04/14",
    "location": "商學大樓3樓3F06院會議室"
  },
  {
    "id": "d1147e64-61a7-49d2-9350-a4968e91a0bd",
    "title": "提升學生全球視野能力行動報告",
    "description": "碩一同學全球視野報告",
    "event_type": "所上活動",
    "start_time": "2015/04/28 21:00",
    "end_time": "2015/04/29 01:00",
    "start": "2015/04/28 21:00",
    "end": "2015/04/29 01:00",
    "created_at": "2015/04/13",
    "location": "商學大樓8樓8F40會議室"
  }
]
```

### Download List ###
* description:列出下載連結資料
* method: POST
* api: /downloads/list
* response:
```json
[
 "enrollment": [
    {
      "id": "e9dacbd5-c79f-4205-ae2c-666e9d6f1fa0",
      "file_type": "enrollment",
      "title": "104學年度碩博士班研究所招生簡章",
      "link": "http://ntpumis-files2015.ddns.net/files/admissions/regulations2_104.pdf",
      "created_at": "2015-04-16T17:30:13.000+08:00",
      "updated_at": "2015-04-16T17:30:13.000+08:00",
      "isShow": true
    },
    {
      "id": "f420d862-510b-44ca-bb0b-27ea4d8c9f38",
      "file_type": "enrollment",
      "title": "104學年度碩博士班研究所甄試簡章",
      "link": "http://ntpumis-files2015.ddns.net/files/admissions/regulations1_104.pdf",
      "created_at": "2015-04-16T17:29:51.000+08:00",
      "updated_at": "2015-04-20T20:55:46.000+08:00",
      "isShow": true
    }
  ],
  "newspaper": [
    {
      "id": "b4bc66fb-9736-4e3b-8c60-f53fcb5bfb09",
      "file_type": "newspaper",
      "title": "2015 年 3 月",
      "link": "http://ntpumis-files2015.ddns.net/newspaper/2015_03.pdf",
      "created_at": "2015-04-18T02:11:19.000+08:00",
      "updated_at": "2015-04-18T02:11:19.000+08:00",
      "isShow": true
    },
    {
      "id": "441c4631-3536-417e-880c-99dafb9f0d7a",
      "file_type": "newspaper",
      "title": "2015 年 2 月",
      "link": "http://ntpumis-files2015.ddns.net/newspaper/2015_02.pdf",
      "created_at": "2015-04-18T02:11:01.000+08:00",
      "updated_at": "2015-04-18T02:11:01.000+08:00",
      "isShow": true
    }
  ],
  "examination": [
    {
      "id": "e0fe66dd-c3b6-4abe-8a2b-2014633bda4b",
      "file_type": "examination",
      "title": "台北大學資訊管理所 104 年試題",
      "link": "http://ntpumis-files2015.ddns.net/files/examinations/104.zip",
      "created_at": "2015-04-16T17:05:13.000+08:00",
      "updated_at": "2015-04-16T17:05:13.000+08:00",
      "isShow": true
    }
  ],
  "domestic": [
    {
      "id": "23123",
      "file_type": "domestic",
      "title": "測試連結1",
      "link": "312",
      "created_at": "2015-04-07T17:44:44.000+08:00",
      "updated_at": "2015-04-07T17:44:44.000+08:00",
      "isShow": true
    }
  ],
  "course": [
    {
      "id": "b11e7d9d-c0da-41cc-a2dc-46f6069583af",
      "file_type": "course",
      "title": "103 年課程規科目規劃表",
      "link": "http://ntpumis-files2015.ddns.net/files/course/syllabus_103.pdf",
      "created_at": "2015-04-20T18:28:55.000+08:00",
      "updated_at": "2015-04-20T20:48:41.000+08:00",
      "isShow": true
    }
  ]
]
```