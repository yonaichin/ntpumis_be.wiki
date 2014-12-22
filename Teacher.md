#Teacher
### Sign In ###
* method: POST
* api: host/members/sign_in
* payload: 
```
#!json
{
  "app": "LS_SERVICE_INS_NET",
  "member": {
    "email": "a1@a.com",
    "password": "11111111"
  }
}
```

* response:
```
#!json
{"token": "XXXXXXX"}
```

### Sign Out ###
* method: DELETE
* api: host/members/sign_out
* payload:
```
#!json
{"token": "XXXXXXX"}
```
* response: {}
* create