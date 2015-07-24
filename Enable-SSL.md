## SSL

You can use an additional nginx to secure connections or you may enable SSL in Passenger. Just add the following command line arguments to the Procfile and place a SSL certificate inside the docker image within the folder `ssl`. Pay attention if you update the image! 

```
--ssl --ssl-certificate ./ssl/mammooc.pem --ssl-certificate-key ./ssl/mammooc.key
```
