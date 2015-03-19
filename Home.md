Welcome to the Build-Phpunit--Selenium-in-Docker-quickly-and-simply-at-aws wiki!

Aws free tier is your best friend.

First , i created an ami instance. 

Next is to set security group inbound rules which port = 5999 that can pass

[install docker]
yum install docker

[start docker]
service  docker start

[install docker-selenium]
docker pull vvoyer/docker-selenium-firefox-chrome <-- the image is easy to build in selenium 

ps:
//selenium/hub                         <-- the best to build distribute node in selenium

[run docker-selenium]
docker run --privileged -p 4444:4444 -p 5999:5999 -d vvoyer/docker-selenium-firefox-chrome

[check docker-selenium]
docker ps  
or 
ps aux  |grep 4444


[install phpuit-selenium driver]

yum install php-phpunit-PHPUnit-Selenium

download [webtest.php](https://github.com/hahabon/Build-Phpunit--Selenium-in-Docker-quickly-and-simply-at-aws/blob/master/webtest.php)

phpunit webtest.php


ps:
you can use vnc client to host:5999 , see the firefox and chrome situations.




ref :
[PHPUnit and Selenium](https://phpunit.de/manual/current/en/selenium.html#selenium.seleniumtestcase.examples.WebTest3.php)

[docker-selenium-firefox-chrome-beta](https://registry.hub.docker.com/u/vvoyer/docker-selenium-firefox-chrome/)

[vvoyer/docker-selenium-firefox-chrome tutorial](https://registry.hub.docker.com/u/vvoyer/docker-selenium-firefox-chrome/dockerfile/)

