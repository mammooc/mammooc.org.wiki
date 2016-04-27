# Setup
1. Install docker, make sure everything works correctly
2. Clone the repository
3. Switch to the root folder of the just cloned repository
4. Run `docker-compose build`
5. To be safe, run it again, because there are dependencies between the builds of two images and the order of execution is not guaranteed
6. `docker-compose run --rm web rake db:setup`