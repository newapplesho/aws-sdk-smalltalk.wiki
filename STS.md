This guide focuses on the AWS SDK for Smalltalk for [AWS Security Token Service](http://docs.aws.amazon.com/STS/latest/APIReference/Welcome.html).

# Setup

```Smalltalk
AWSSTSConfig default accessKeyId:'AWS_ACCESS_KEY_ID'.
AWSSTSConfig default secretKey:'AWS_SECRET_ACCESS_KEY'.
```


# AssumeRole

```Smalltalk
STS new assumeRoleRoleArn: 'arn:aws:iam::123456789012:role/demo' roleSessionName: 'Bob'.
```

# GetSessionToken

```Smalltalk
STS new getSessionToken.
```