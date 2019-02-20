# Post Event: Connect forms to corresponding API endpoints: Create>POST/events
## 1. Install JSON Server
## Get a full fake REST API for the test purpose
### install server--    npm install -g json-server
### create a json file with default value--   json-server --watch event.json
### start JSON server at localhost:3000
![](https://user-images.githubusercontent.com/34496812/53069674-a97db180-3491-11e9-970c-34879c63001b.png)
## 2. Run Add Event Project
### Then run the add event project on localhost:3001. And enter the event information in the text area
![](https://user-images.githubusercontent.com/34496812/53069776-ff525980-3491-11e9-85b2-a5f5e735ba64.png)
## 3. Review Information
### Click continue button and jump to the review page, review all the information
![](https://user-images.githubusercontent.com/34496812/53069827-2e68cb00-3492-11e9-84d4-ee3879d265dc.png)
![](https://user-images.githubusercontent.com/34496812/53069848-36c10600-3492-11e9-8cb4-0fee5dfbd9b2.png)
Click the "Confirm & Continue" button after review, jump to the success page. The information data will be generated to JSON format.
![](https://user-images.githubusercontent.com/34496812/53069906-62dc8700-3492-11e9-906b-ba97a309d146.png)
## 4. Refresh JSON Server
### Then back to the localhost:3000 (json server). All the information data has been updated to the server.
![](https://user-images.githubusercontent.com/34496812/53069998-a33c0500-3492-11e9-85f7-ee514ff6998d.png)