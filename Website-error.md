## Possible errors with the website
* Pictures doesn't show up
  1.  Connect with ssh to wm@wm.etsmtl.ca
  2.  sudo service nginx restart

* Certificate is expired
  1. sudo service nginx stop
  2. sudo certbot-auto renew
  3. sudo service nginx start