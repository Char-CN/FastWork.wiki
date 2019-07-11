##### FastWork is a command to quickly log in to the machine and database. It is generally used for private machines. It will save the password to the file (if you need to encrypt it yourself). The command includes go, goscp, db, which are used to log in to the machine. Directly transfer files and log in to the mysql database.

### Dependency
* expect5.x or expect4.x
* SSH

### Installation

> Default installation to /usr/local/bin You can change the installation directory or add the bin directory to the environment variable

`sudo sh install.sh /usr/local/bin`

### Configuration
`vi ~/.go`
>Parameter description: Short chain name -h Host name -u User name [-P password] [-p port]
>
>Configuration example: hyy -h 192.168.0.110 -u root -P root -p 222

`vi ~/.db`
>Parameter description: Short chain name -h Host name -u User name -P Password [-p port] [-D database]
>
>Configuration example: my -h 192.168.0.110 -u root -p root -P 3306 -D test

### Use
>Login Short chain name Hyy's machine

`go hyy`

>Copy all ~~test/* files of this machine to the ~/ directory of the target machine (hyy)

`goscp hyy ~/test/*:~`

>Open mysql database

`db my`