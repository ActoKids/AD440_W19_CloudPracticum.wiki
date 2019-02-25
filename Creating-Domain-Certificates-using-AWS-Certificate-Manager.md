## Summary
When issuing certificates to a custom domain, the following tasks must be completed as well:
1) Issue certificates to the custom domain using AWS Certificate Manager
2) Configure CloudFront to HTTPS requests
3) Create CNAME records as an alternate CW route to custom domain 
4) Configure Route 53 (R53) to handle domain routing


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
_The endpoint for this tutorial is http://www.js-to-aws.com.s3-website.us-east-2.amazonaws.com_

Step 1: Search CloudWatch in Services, and create Distribution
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


Later, you must return to attach the certificates to the domain using [CloudFront](https://aws.amazon.com/premiumsupport/knowledge-center/cloudfront-https-requests-s3/) (~48 hours later)