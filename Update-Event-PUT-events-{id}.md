we gonna install JSON Server
Getting started
Install JSON Server

npm install -g json-server
Create a db.json file with some data

{
  "data": {
            "id": "1",
            "user_name": "phu dinh",
            "title": "Sport",
            "activity_type": "Sport",		
            "description": "hello",
            "org_name": "zphu",
            "location_name": "seattle",
            "location_address": "6473 holly",
            "contact_name": "phu dinh",
            "contact_phone": "394-343-3943",
            "contact_email": "dinhxuan_4393@yahoo.com",
            "start_date_time": "",
            "end_date_time": "",
            "frequency": "",
            "cost": "",
            "picture_url": "",
            "min_age": "",
            "max_age": "", 
            "disability_types": "",
            "approver": ""
           
           }
          }
Start JSON Server

json-server --watch db.json

input the into the field 👍 
![](https://user-images.githubusercontent.com/38090459/53325971-4f1d9000-3899-11e9-807f-c46810e4255a.JPG)
json file 👍 
![](https://user-images.githubusercontent.com/38090459/53326064-855b0f80-3899-11e9-9251-fe7dac6de0be.JPG)
