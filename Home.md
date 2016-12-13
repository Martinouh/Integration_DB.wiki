# Base de données EasyWaitingRoom


# Installation : 

> docker run --name=mysqlserver \

> -e MYSQL_USER=martinouh -e MYSQL_PASSWORD=login/ \

> -e MYSQL_DATABASE=db7 -e MYSQL_ROOT_PASSWORD=password/ \

> -p 3306:3306 -d \

> --volume=/home/"$USER"/mysqlDB/etc:/etc/mysql/conf.d \

> --volume=/home/"$USER"/mysqlDB/var/lib/mysql:/var/lib/mysql \

> --volume=/home/"$USER"/mysqlDB/log:/var/log/mysql \

> mysql:latest



# Schéma Entité-Association : 


![Schéma Entité-Association](http://i.imgur.com/RLgnpNk.png)



# Schéma Relationnel : 


![Schéma Relationnel](http://i.imgur.com/rgfdci4.png)