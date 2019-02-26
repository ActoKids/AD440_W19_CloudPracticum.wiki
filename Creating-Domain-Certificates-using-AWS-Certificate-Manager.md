## Summary
When issuing certificates to a custom domain, the following tasks must be completed as well:
1) Issue certificates to the custom domain using AWS Certificate Manager
2) Configure CloudFront to HTTPS requests (which is done in two steps: the initial and the second after 4-8 hours)
3) Create CNAME records as an alternate CW route to custom domain 
4) Testing - this is what the correct configurations look like from the DevOps dashboard
5) You may wish to further configure with Route 53 (R53) to handle domain routing


### Task 1: Custom Domain Certificates
Step 1
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/1-certificate-search.png)
Step 2
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/2-provision-cert.png)
Step 3
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/3-request-cert.png)
Step 4
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/4-add-domain.png)
Step 5
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/5-dns.png)
Step 6
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/6-confirm.png)
Step 7
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/7-pending.png)
Step 7 (con't)
![](https://github.com/coultergeist/Acto-Kids/blob/master/certificates/8-pending-2.png)
Step 8

### Task 2: Configuring [CloudFront](https://aws.amazon.com/premiumsupport/knowledge-center/cloudfront-serve-static-website/)

Step 1: Search CloudFront in Services, and create Distribution
![](https://github.com/coultergeist/Acto-Kids/blob/master/01-create-cw-distribution.png)

Step 2: Select Delivery Method
![](https://github.com/coultergeist/Acto-Kids/blob/master/02-select-delivery.png)

Step 3: Create distribution methods
![](https://github.com/coultergeist/Acto-Kids/blob/master/03-create-dist-1.png)
![](https://github.com/coultergeist/Acto-Kids/blob/master/04-create-dist-2.png)
### _Here is Task 3: Create CNAME records as an alternate CW route to custom domain_
![](https://github.com/coultergeist/Acto-Kids/blob/master/05-create-dist-3.png)
![](https://github.com/coultergeist/Acto-Kids/blob/master/06-create-dist-4.png)


Step 4: CloudFront now enabled (viewable in CloudFront Dashboard)
![](https://github.com/coultergeist/Acto-Kids/blob/master/07-cf-dashboard.png)

### Task 4: Testing
R53 and CNAME configuration
![](https://github.com/coultergeist/Acto-Kids/blob/master/01-r53-cname-config.png)

CloudWatch Configuration
![](https://github.com/coultergeist/Acto-Kids/blob/master/02-cw-config-1.png)
![](https://github.com/coultergeist/Acto-Kids/blob/master/03-cw-config-2.png)

### Task 5
Configure [Route 53](https://aws.amazon.com/route53/) (R53)