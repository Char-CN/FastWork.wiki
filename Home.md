English | [中文] (https://github.com/Char-CN/FastWork/wiki/%E9%A6%96%E9%A1%B5)

### Preface: Usually you need to enter a password when logging in to the server or database using the command line. How to log in quickly?
     
* 1.install Fastwork
* 2.config ~/.go and ~/.db
* 3.use go hyy

### dependence
* expect5.x or expect4.x
* SSH

### manual

---

#### 1. Install【go、goscp、db】

>By default installed to /usr/local/bin you can change the installation directory or add the bin directory to the environment variable

`sudo sh install.sh /usr/local/bin`

---

#### 2. Edit config file（~/.go）

>config paramter : alias_name -h host_name -u user_name [-P password] [-p port]
>
>config exsample : hyy -h 192.168.0.110 -u root -P root -p 222

`vi ~/.go`

---

#### 3. Use the go command

`go hyy`

---

#### 4. Use the goscp command

>Copy all ~~test/* files of this machine to the ~/ directory of the target machine (hyy)

`goscp hyy ~/test/*:~`

---

#### 5. Edit config file（~/.db）

>config paramter : alias_name -h host_name -u user_name -P password [-p port] [-D database]
>
>config exsample : my -h 192.168.0.110 -u root -p root -P 3306 -D test

`vi ~/.db`

---

#### 6. Use the db command

`db my`

---
