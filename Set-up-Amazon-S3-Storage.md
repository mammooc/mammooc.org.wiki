# Setup Amazon S3 Storage

## Setup IAM (Identity and Access Managment) to manage user access
* create a new group (in our case mammooc-devs) with specified policy (S3 full permissions)
* create a new user (in our case Manfred_Mammooc)
* save password and access-keys
* add user to group
* to login with our user: https://344148666807.signin.aws.amazon.com/console

## install gem
* https://github.com/aws/aws-sdk-ruby
* put credentials into environment variables or a shared credentials ini file (don't forget heroku)
  * set environment variables: ENV[AWS_ACCESS_KEY_ID] and ENV[AWS_SECRET_ACCESS_KEY] to the values from the downloaded access-key file
  * set environment variable: ENV[AWS_REGION] to the value you can find the in http://docs.aws.amazon.com/general/latest/gr/rande.html for your region

## declare new class
* Sample Code:
    ``` Ruby 
    require 'aws-sdk'
    require 'singleton'

    class AmazonS3
      include Singleton

      BUCKET_NAME = 'mammooc'

      def initialize
        s3 = Aws::S3::Resource.new
        @bucket = s3.bucket(BUCKET_NAME)
      end

      def get_object(key)
        @bucket.object(key)
      end

      def get_data(key)
        @bucket.object(key).get.body.read
      end

      def put_data(key, file, options_hash={})
        object = get_object(key)

        unless options_hash.has_key?(:cache_control_time_in_seconds)
          options_hash[:cache_control_time_in_seconds] = 1296000
        end

        object.put(body: file, content_encoding: options_hash[:content_encoding], content_type: options_hash[:content_type], cache_control: "max-age=#{options_hash[:cache_control_time_in_seconds]}", storage_class: 'REDUCED_REDUNDANCY')
      end

    end
    ```

* you can choose name of your class freely
* for other methods and variables have a look at: http://docs.aws.amazon.com/sdkforruby/api/Aws/S3/Object.html 
* the storage class is set to 'REDUCED_REDUNDANCY' because it is cheaper
* if you don't set the storage class it is set to STANDARD
* more infos about reduced redundacy storage (RRS): http://aws.amazon.com/de/about-aws/whats-new/2010/05/19/announcing-amazon-s3-reduced-redundancy-storage/

