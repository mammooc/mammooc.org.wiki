## Setup
1. Install docker, make sure everything works correctly
2. Clone the repository
3. Switch to the root folder of the just cloned repository
4. run the `install_phantomjs.sh` script
4. Run `docker-compose build`
5. To be safe, run it again, because there are dependencies between the builds of two images and the order of execution is not guaranteed
6. `docker-compose run --rm web rake db:create db:setup`
7. `docker-compose up`

## Running Tests
To run tests, you are recommended to use the separate `test-compose.yml` as your docker-compose-file.   
Setup the database:   
`docker-compose -f test-compose.yml run --rm web rake db:create db:setup`

To run all the tests `docker-compose -f test-compose.yml up` is sufficient. However this will not produce any output whle running the tests. If you want output, use this:   
`docker-compose -f test-compose.yml run --rm web rspec`   
To run some tests like all the model tests, rake tasks exist. You can look at them by running   
`docker-compose -f test-compose.yml run --rm web rake -T`

To run a specific spec run   
`docker-compose -f test-compose.yml run --rm web rspec spec/models/user_spec.rb`   
and obviously substitute the path to the spec you want to run.

## Code updates
If you have changed code, usually you do not need to rebuild the images. There is a volume which maps the application root directory within the container to the root directory of the repository on your filesystem. The code reload of rails works the same as if you were executing the application locally.

The images will need to be rebuilt if you made changes to the Dockerfile and you want them to take effect. Another scenario is that you updated or added a gem that is required. In this case the images also need to be rebuilt.
