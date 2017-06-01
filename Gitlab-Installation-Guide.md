* Open `Package Center`, search `gitlab`, then install
```
mkdir /volume1/docker/gitlab/certs
cd /volume1/docker/gitlab/certs
openssl genrsa -out gitlab.key 2048
openssl req -new -key gitlab.key -out gitlab.csr
openssl x509 -req -days 3650 -in gitlab.csr -signkey gitlab.key -out gitlab.crt
openssl dhparam -out dhparam.pem 2048
chmod 400 gitlab.key
```
![01](https://github.com/unclepooh/ds415plus/blob/master/wiki/images/Gitlab-Installation-Guide/001.png)
![02](https://github.com/unclepooh/ds415plus/blob/master/wiki/images/Gitlab-Installation-Guide/002.png)
![03](https://github.com/unclepooh/ds415plus/blob/master/wiki/images/Gitlab-Installation-Guide/003.png)
![04](https://github.com/unclepooh/ds415plus/blob/master/wiki/images/Gitlab-Installation-Guide/004.png)
![05](https://github.com/unclepooh/ds415plus/blob/master/wiki/images/Gitlab-Installation-Guide/005.png)