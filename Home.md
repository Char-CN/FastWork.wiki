English | [中文] (https://github.com/Char-CN/FastWork/wiki/%E9%A6%96%E9%A1%B5)

### 前言: 通常在使用命令行登录服务器、数据库时需要输入密码，如何快速登录？
     
* 1.安装Fastwork
* 2.配置 ~/.go 或 ~/.db
* 3.使用 go hyy

### 依赖
* expect5.x or expect4.x
* SSH

### 操作手册

---

#### 1. 安装【go、goscp、db】命令

>默认安装到 /usr/local/bin 你可以更改安装目录 或者将bin目录添加到环境变量

`sudo sh install.sh /usr/local/bin`

---

#### 2. 编辑配置文件（~/.go）

>参数说明 : 短链名称 -h 主机名 -u 用户名 [-P 密码] [-p 端口]
>
>配置示例 : hyy -h 192.168.0.110 -u root -P root -p 222

`vi ~/.go`

---

#### 3. 使用go命令

`go hyy`

---

#### 4. 使用goscp命令

>将本机 ~/test/* 文件全部拷贝到目标机器(hyy)的 ~/ 目录下

`goscp hyy ~/test/*:~`

---

#### 5. 编辑配置文件（~/.db）

>参数说明 : 短链名称 -h 主机名 -u 用户名 -P 密码 [-p 端口] [-D 数据库]
>
>配置示例 : my -h 192.168.0.110 -u root -p root -P 3306 -D test

`vi ~/.db`

---

#### 6. 使用db命令

`db my`

---











preface : When you login to the machine, you can use the go command to simplify the operation of the password each time you need to enter the password.

condition : You must install expect5.45 (version compatible 4.x) and SSH

remark : If you install command, you can use command [go hyy] login you machine, the 'hyy' is alias name, you must config ~/.go file, must mapping hyy to host、username、password、port.

1.How to install [go goscp db] command?
> sh install.sh -f

Mac Os install:
> sudo sh install.sh -f /bin

2.How to edit ~/.go file?

    config paramter : alias_name -h host_name -u user_name [-P password] [-p port]

    config exsample : hyy -h 192.168.0.110 -u root -P root -p 222

3.How to use go command?
> go hyy

4.How to use goscp command?
> goscp hyy ~/test/*:~

5.How to edit ~/.db file?

    config paramter : alias_name -h host_name -u user_name -P password [-p port] [-D database]

    config exsample : my -h 192.168.0.110 -u root -p root -P 3306 -D test

6.How to use db command?
> db my