# Setup

```smalltalk
AWSCFConfig initialize.
AWSCFConfig default accessKeyId:'AWS_ACCESS_KEY_ID'.
AWSCFConfig default secretKey:'AWS_SECRET_ACCESS_KEY'.
```

# Invalidation

```smalltalk
cf := CloudFront new distributionId:'distribution_ID'.
cfInvalidationBatch := CFInvalidationBatch new.
cfInvalidationBatch addPath:'/test1.jpg'.
cfInvalidationBatch addPath:'/test2.jpg'.
cf postInvalidation: cfInvalidationBatch.
```