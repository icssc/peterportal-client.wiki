We use SST to deploy to AWS. peterportal.org points to a cloudfront distribution which serves our site out of an s3 bucket. The distribution also has an additional behavior set up to forward requests to `/api/*` to a lambda function with our backend. There are some other intricacies needed to make this work properly (forwarding host header, encoding query string); see more in [#442](https://github.com/icssc/peterportal-client/pull/442)

Diagram
![image](https://github.com/icssc/peterportal-client/assets/8922227/3239748a-afd1-4183-aa23-c2fa441d474b)

- CDN = cloudfront distribution
- poorly drawn bucket = s3 bucket where our site is stored
- www = www subdomain (www.peterportal.org)