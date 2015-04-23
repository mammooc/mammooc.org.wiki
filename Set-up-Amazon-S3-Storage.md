# Setup Amazon S3 Storage

## Setup IAM (Identity and Access Managment) to manage user access
* create a new group (in our case mammooc-devs) with specified policy (S3 full permissions)
* create a new user (in our case Manfred_Mammooc)
* save password and access-keys
* add user to group

## install gem
* https://github.com/aws/aws-sdk-ruby
* put credentials into environment variables or a shared credentials ini file (don't forget heroku)
  * we decided to set environment variables, so set AWS_REGION, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY (you can find the values in the downloaded access-key file and the exact value for the region in http://docs.aws.amazon.com/general/latest/gr/rande.html)  