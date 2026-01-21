---
noteID: bb88b22e-5c40-4598-b3c2-d3446e8fe455
---
#aws #backend 


## lambda execution role

```json fold title:"lambda execution role"
{

"AWSTemplateFormatVersion": "2010-09-09",

"Resources": {

"LambdaExecutionRole": {

"Type": "AWS::IAM::Role",

"Properties": {

"RoleName": "LambdaExecutionRole",

"AssumeRolePolicyDocument": {

"Version": "2012-10-17",

"Statement": [

{

"Effect": "Allow",

"Principal": {

"Service": [

"lambda.amazonaws.com"

]

},

"Action": [

"sts:AssumeRole"

]

}

]

},

"Path": "/",

"Policies": [

{

"PolicyName": "ExecutionRolePolicy",

"PolicyDocument": {

"Version": "2012-10-17",

"Statement": [

{

"Effect": "Allow",

"Action": [

"logs:CreateLogGroup",

"logs:CreateLogStream",

"logs:PutLogEvents"

],

"Resource": "*"

}

]

}

}

]

}

}

}

}
```

By default, Lambda will automatically generate an execution role with default privileges to upload logs to Amazon CloudWatch Logs.


###
