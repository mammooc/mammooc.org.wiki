# Redis, Cronjobs

This guide should help you to get started with our cronjobs on your localhost in a few seconds:

## Setting up

### Installation

**OS X:**
``` bash 
brew install redis
```

**Ubuntu:**
``` bash
wget http://download.redis.io/redis-stable.tar.gz
tar xvzf redis-stable.tar.gz
cd redis-stable
make
sudo make install
```

### Run Configuration

Please ensure to have the following launch configuration:

```
Webserver:        Unicorn
Server arguments: -c ./config/unicorn.rb
```

## Regular usage

_Notice: Please execute the following tasks from within our project folder_

Start the reds server before starting the web server:
``` bash
redis-server
```

Fetch course data right now (optional):
```rake
rake 'mammooc:update_course_data'
```

After you changed the config/schedule.rb file, make sure to update the crontab file as well:
``` bash
whenever --update-crontab
```
This command has to be executed when setting up the cronjobs for the first time in order to start the timer.