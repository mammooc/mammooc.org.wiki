### This guide should help you to get started with our cronjobs on your localhost in a few seconds:

Make sure you have redis installed. 

Start the task scheduler:
``` bash
Foreman start
```

Fetch course data right now:
```rake
rake 'mammooc:update_course_data'
```

After you changed the config/schedule.rb file, make sure to update the crontab file as well:
``` bash
whenever --update-crontab
```
This command have to be executed when setting up the cronjobs for the first time.