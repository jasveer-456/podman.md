#Instruction for build image 
```
FROM ubi9
RUN yum install httpd  zip unzip -y
ADD https://templated.live/roadtrip/download/roadtrip.zip /var/www/html/
WORKDIR /var/www/html
RUN unzip roadtrip.zip
EXPOSE 80
CMD "/usr/sbin/httpd" -D "FOREGROUND"
```
