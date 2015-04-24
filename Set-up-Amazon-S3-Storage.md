# Setup Amazon S3 Storage

## Setup IAM (Identity and Access Managment) to manage user access
* create a new group (in our case mammooc-devs) with specified policy (S3 full permissions)
* create a new user (in our case Manfred_Mammooc)
* save password and access-keys
* add user to group

## install gem
* https://github.com/aws/aws-sdk-ruby
* put credentials into environment variables or a shared credentials ini file (don't forget heroku)
  * set environment variables: ENV[AWS_ACCESS_KEY_ID] and ENV[AWS_SECRET_ACCESS_KEY] to the values from the downloaded access-key file
  * set environment variable: ENV[AWS_REGION] to the value you can find the in http://docs.aws.amazon.com/general/latest/gr/rande.html for your region

## declare new class
* Sample Code:
* [Code]
* you can choose name of your class freely
* for other methods and variables have a look at: http://docs.aws.amazon.com/sdkforruby/api/Aws/S3/Object.html 
