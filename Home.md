English | [中文] (https://github.com/Char-CN/FastWork/wiki/%E9%A6%96%E9%A1%B5)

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