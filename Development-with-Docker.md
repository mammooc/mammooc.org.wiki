## Setup
1. Install docker, make sure everything works correctly
2. Clone the repository
3. Switch to the root folder of the just cloned repository
4. Run `docker-compose build`
5. To be safe, run it again, because there are dependencies between the builds of two images and the order of execution is not guaranteed
6. `docker-compose run --rm web rake db:create db:setup`
7. `docker-compose up`

## Running Tests
To run tests, you are recommended to use the separate `test-compose.yml` as your docker-compose-file.   
Setup the database:   
`docker-compose -f test-compose.yml run --rm web rake db:create db:setup`

To run all the tests `docker-compose -f test-compose.yml up` is sufficient.  
To run some tests like all the model tests, rake tasks exist. You can look at them by running   
`docker-compose -f test-compose.yml run --rm web rake -T`

To run a specific spec run   
`docker-compose -f test-compose.yml run --rm web rspec spec/models/user_spec.rb`   
and obviously substitute the path to the spec you want to run.