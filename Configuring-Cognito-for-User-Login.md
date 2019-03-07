### There are three steps when configuring AWS Cognito. 
1) "Manage User Pools" which creates new User Pools
2) "Manage Identity Pools"
3) Add AWS Cognito info to your `config` file

### Step 1: Manage User Pools
1.1) Create name for User Pool
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/01-cognito.png)

1.2)Choose sign in methods and attributes
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/02-cognito.png)

1.3) Password requirements
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/03-cognito.png)

1.4) MFA (Multi-Factor Authentication)
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/04-cognito.png)

1.5) Email verification Messages
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/05-cognito.png)

1.6) Tags
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/06-cognito.png)

1.7) Tags (con't)
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/07-cognito-tags-cont.png)

1.8) "Remembered" devices
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/08-cognito.png)

1.9) App Clients (select Add an app client)
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/09-cognito.png)

1.10) Give name, and select 2nd and 4th options, then `Create App Client`
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/10-create-app-client.png)

1.11) Confirm using the App Client (just created)
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/11-choose-app-client.png)

1.12) Triggers
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/12-leave-default.png)

1.13) Confirm (Step 1 complete)
![](https://github.com/coultergeist/Acto-Kids/blob/master/cognito-manage/13.0-create-pool.png)

### Step 2: Manage Identity Pools
2.1) Select Manage Identity Pool
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/01-identity.png)

2.2) Create New Identity Pool
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/02-identity.png)

2.3) Name Pool and identify Authentication rules
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/03-identity.png)

2.4) Set IAM Role and Role Name 
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/04-identity.png)

2.5) The screen will appear next. Do NOT Download. Select Dashboard
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/05-identity.png)

2.6) Once in Dashboard, Select "Edit Identity Pool"
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/06-identity.png)

2.7) Set Roles and Pool IDs
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/07-identity.png)

2.8) Confirm
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/08-identity.png)

2.9) Success!
![](https://github.com/coultergeist/Acto-Kids/blob/master/cog-identity/09-identity.png)


### Step 3: Update `config` file
In `config.js` add the following Cognito User Pool Credentials: 

`/* This is the UI Team Cognito Info. Remove above cognito info an uncomment this out`

`cognito: {`

`REGION: 'us-east-2',`

`USER_POOL_ID: 'us-east-2_otpHbMxKi',`

`APP_CLIENT_ID: '7l7q1utlnmg3qnmlffc5n4otin',`

`IDENTITY_POOL_ID: '' //this will be created once Cognito Perms are corrected`

	`} */`