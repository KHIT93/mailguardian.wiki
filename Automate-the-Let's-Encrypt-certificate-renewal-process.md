If you have deployed your server using the `certbot` tool and therefore have a Let's Encrypt certificate, it is a really good idea to configure it for automatic renewal

Log in to your server as `root` and run

```
crontab -e
```

Then paste in this line

```
0 0,12 * * * python -c 'import random; import time; time.sleep(random.random() * 3600)' && certbot renew --rsa-key-size 4096 > /dev/null 2>&1
```

This will run a task to renew the certificate twice a day.