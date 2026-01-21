---
noteID: fc303cf8-ccff-4d00-828f-05d9c175a9ac
---

`~/.aws/config`
```bash
[profile localstack]
region = us-east-1
output = json
endpoint_url = http://localhost:4566

```

`~/.aws/credentials`
```bash
[localstack]
aws_access_key_id = test
aws_secret_access_key = test

```

`~/.zshrc`
```bash
alias awslocal='aws --profile localstack'

```


### Creating lambda function
``
```bash
#!/bin/bash

create_lambda() {

  local endpoint=http://localhost:4566

  local function_handler=index.handler
  local function_name=localstack_lambda_example
  local function_role=arn:aws:iam::000000000000:role/lambda-role
  local function_runtime=nodejs18.x

  aws --profile localstack lambda delete-function --function-name $function_name || true

  rm function.zip || true

  zip function.zip index.js

  aws --profile localstack lambda create-function \
    --function-name $function_name \
    --runtime $function_runtime \
    --zip-file fileb://function.zip \
    --handler $function_handler \
    --role $function_role
}

create_lambda

```


### Invoking lambda function

```bash
#!/usr/bin/env bash
# ./02_invoke_lambda.bash
set -e

function invoke_lambda() {
  # * LocalStack localhost endpoint
  local endpoint=http://localhost:4566

  # * Lambda configuration

  local function_handler=index.handler
  local function_name=localstack_lambda_example
  local function_role=arn:aws:iam::000000000000:role/lambda-role
  local function_runtime=nodejs18.x

  # * Invoke configuration
  # local invoke_payload='{ "num1": 1, "num2":2 }'
  local invoke_payload='{}'
  local invoke_to_file=response.json
  local invoke_type=RequestResponse

  # * Invoke lambda from LocalStack
  aws --profile localstack lambda invoke \
    --cli-binary-format raw-in-base64-out \
    --function-name $function_name \
    --invocation-type $invoke_type \
    --payload "$invoke_payload" \
    $invoke_to_file
}

invoke_lambda

```



### creating function url
```bash
#!/bin/bash

create_url() {

  local function_name=localstack_lambda_example

  aws --profile localstack lambda create-function-url-config \
    --function-name $function_name \
    --auth-type NONE

}

create_url

```


NOTE : The url generate in the last step won't change unless the lambda function is deleted. 
In localstack its not possible to customize the url

So at last the deployment of lambda function on local should look like this.
```bash
#!/bin/bash

echo "Zipping function...."

zip function.zip index.js

function_name=localstack_lambda_example
function_role=arn:aws:iam::000000000000:role/lambda-role
function_runtime=nodejs18.x
zip_file=fileb://function.zip

if aws --profile localstack lambda get-function --function-name $function_name >/dev/null 2>&1; then
  echo "Updating lambda function..."

  aws --profile localstack lambda update-function-code \
    --function-name $function_name \
    --zip-file fileb://function.zip
else

  echo "Creating lambda function..."

  aws --profile localstack lambda create-function \
    --function-name $function_name \
    --runtime nodejs18.x \
    --handler function_handler \
    --zip-file fileb://function.zip \
    --role function_role

  # Create Function URL (only once)
  aws --profile localstack lambda create-function-url-config \
    --function-name $function_name \
    --auth-type NONE

  # Allow public access
  aws --profile localstack lambda add-permission \
    --function-name $function_name \
    --action lambda:InvokeFunctionUrl \
    --principal "*" \
    --statement-id allow-public-url \
    --function-url-auth-type NONE
fi

```



`index.js`
```js
exports.handler = async (event) => {
  // let body = JSON.parse(event.body)
  // const product = body.num1 * body.num2;
  // const response = {
  //   statusCode: 200,
  //   body: "The product of " + body.num1 + " and " + body.num2 + " is " + product,
  // };
  // return response;
  return "Hello There"
};
```



`package.json`
```json
{
  "name": "lambda",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "dev": "nodemon index.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

### Enable hot reloading using nodemon

`nodemon.json`
```json
{
  "watch": ["index.js"],
  "ext": "js",
  "ignore": ["node_modules/**/*"],
  "delay": 1000,
  "exec": "sh ./deploy.sh "
	}

```