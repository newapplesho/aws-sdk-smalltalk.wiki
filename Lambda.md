This guide focuses on the AWS SDK for Smalltalk for [Amazon Lambda Service](https://docs.aws.amazon.com/lambda/latest/dg/API_Operations.html).

# Setup

```smalltalk
AWSLambdaConfig default 
  accessKeyId:'AWS_ACCESS_KEY_ID';
  secretKey:'AWS_SECRET_ACCESS_KEY';
  regionName: 'AWS_REGION'.
```

# Invoke Lambda

```smalltalk
client := AWSLambda new.
client invokeLambda: 'LambdaName' withPayload: '["json payload"]'
```
