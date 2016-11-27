**To get started, add HHVM repository and its key to your server and install it from there. First run the commands below to add HHVM repository key to your server**

> sudo wget -O - http://dl.hhvm.com/conf/hhvm.gpg.key | sudo apt-key add -

Then run the commands below to add HHVM repository to your system

`sudo echo deb http://dl.hhvm.com/ubuntu vivid main | sudo tee /etc/apt/sources.list.d/hhvm.list`

Finally, run the commands below to update your system and install HHVM on Ubuntu 15.04.

`sudo apt-get update && sudo apt-get install hhvm`

After installing it, you’ll see a message that tells you HHVM is installed.

* HHVM is installed.
*
* Running PHP web scripts with HHVM is done by having your
* webserver talk to HHVM over FastCGI. Install nginx or Apache,
* and then:
* $ sudo /usr/share/hhvm/install_fastcgi.sh
* $ sudo /etc/init.d/hhvm restart
* (if using nginx) $ sudo /etc/init.d/nginx restart
* (if using apache) $ sudo /etc/init.d/apache restart
*
* Detailed FastCGI directions are online at:
*  https://github.com/facebook/hhvm/wiki/FastCGI
*
* If you’re using HHVM to run web scripts, you probably want it
* to start at boot:
* $ sudo update-rc.d hhvm defaults
*
* Running command-line scripts with HHVM requires no special setup:
* $hhvm whatever.php
*
* You can use HHVM for /usr/bin/php even if you have php-cli
* installed but I NOT RECOMEND THAT WITH BlablaNet Social Network:
* $ sudo /usr/bin/update-alternatives \
* –install /usr/bin/php php /usr/bin/hhvm 60
********************************************************************

To allow Apache2 or Nginx web server to use HHVM, run the commands below.

`sudo /usr/share/hhvm/install_fastcgi.sh`

After running the above command, HHVM searches your systems for available web server. It first looks for Apache2 and if Apache2 isn’t found, then it looks for Nginx. So the best method is to install the web server first before installing HHVM.

So, install Nginx, then run the commands above to enable HHVM module for Nginx.

If you want HHVM to automatically startup everytime your server starts, run the commands below.

`sudo update-rc.d hhvm defaults`
`systemctl start hhvm`


To test HHVM, create a test page in the root directory and type these lines in the file and save it.

sudo nano /var/www/html/hhvminfo.php

Type these lines in the file and save it.

<?php
phpinfo();
?>

Next, browse to the server /hhvminfo.php and you’ll see the test page below.

now In your BlaBlaNet Apache2 VHOST add this Lines

`ServerSignature Off`
`ProxyRequests Off`
`ProxyPassMatch "^/(.*\.php(/.*)?)$" "unix:/var/run/hhvm/hhvm.sock|fcgi://localhost/var/www/YOUR_BlaBlaNet_FOLDER"`

**Now we have a mechanism in place that will fill in for HHVM. But since we have better things to do than check what service is serving our visitors, we’ll make sure HHVM is restarted automatically when it goes away.**

ps-watcher is a tool that watches which processes are running and executes an action on defined circumstances. Let’s install it:

$ apt-get install ps-watcher
Edit /etc/ps-watcher.conf (you might have to create it) and add the following lines:

`[hhvm]`
`occurs = none`
`action = service hhvm restart`


Enable ps-watcher to start:

$ `sed -i -e 's/# startup=1/startup=1/g' /etc/default/ps-watcher`
By default ps-watcher will run every 5 minutes (or whatever is set in your /etc/default/ps-watcher – which on Ubuntu by default is set to 150 seconds). According to our config, the action service hhvm restart will be run if the regex hhvm cause no matches in the ps command output.

Start ps-watcher:

$ service ps-watcher start
If you now kill HHVM manually, you should see it back up before 150 seconds have passed by.
BlaBlaNet Social Network