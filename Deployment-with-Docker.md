# Setup

## Docker:

We use this docker image for deployment: https://registry.hub.docker.com/u/jprberlin/mammooc/

You have to modify the `docker-compose.yml` and include your own environment variables. Run the following commands from the same working directory in order to set up your instance of mammooc:

```
docker-compose pull jprberlin/mammooc
docker-compose run web rake db:create db:setup
docker-compose up
```

### Run as a service:

Just create a new service file located in `/etc/init/mammooc.conf` with the following content:

```
description "mammooc init script"

respawn
respawn limit 10 5
umask 022

chdir <mammooc working directory>

setuid <user name>
setgid <group name>

exec docker-compose up
```

Control this service using `service mammooc [start|stop|restart]`.

### Update your mammooc installation:

```
#!/bin/bash

docker pull jprberlin/mammooc
service mammooc restart
```

### Connect to the docker image:

`docker exec -it <docker container ID> bash`