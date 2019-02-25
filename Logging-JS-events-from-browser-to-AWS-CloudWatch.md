_This solution is temporary. The functions, steps, procedures here were conducted on a private AWS account due to lacking team CloudWatch permissions. Will update this Wiki when permissions are granted._

Summary:
- POST request is added to the Login Button to track when a user successfully logs in. (Login.js)
- The POST is being called on the API Gateway URL (AWS) -> triggers lambda test function
- API gateway has application/json inputs set up to be accessed in lambda, and lambda is creating a response with that data. 
- API gateway is what CloudWatch would be watching, and in the resource of the API gateway method, you would switch the Lambda function on the method request to an http request to your given API.

Home Page
![](https://github.com/coultergeist/Acto-Kids/blob/master/1-login.png)

Login 
![](https://github.com/coultergeist/Acto-Kids/blob/master/2-login.png)

Testing 
![](https://github.com/coultergeist/Acto-Kids/blob/master/testing.png)

CloudWatch Logs
![](https://github.com/coultergeist/Acto-Kids/blob/master/3-log.png)