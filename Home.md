# Base de données EasyWaitingRoom


# Installation : 

### Première étape télécharger l'image : 

> docker pull mysql:latest

### Lancer le container : 

> docker run --name=mysqlserver \

> -e MYSQL_USER=martinouh -e MYSQL_PASSWORD=gorlier258/ \

> -e MYSQL_DATABASE=wt5db -e MYSQL_ROOT_PASSWORD=gorlier258/ \

> -p 3306:3306 -d \

> --volume=/home/"$USER"/wt5/wt5-mysql/etc:/etc/mysql/conf.d \

> --volume=/home/"$USER"/wt5/wt5-mysql/var/lib/mysql:/var/lib/mysql \

> --volume=/home/"$USER"/wt5/wt5-mysql/log:/var/log/mysql \

> mysql:latest

`Le port 3306 corresponds au port tcp mysql server`

**Se connecter au serv MYSQL**

> docker exec -ti mysqlserver bash

Une fois dans le container : 

> mysql -u martinouh -p

Montrer les databases : 

> show databases;

Sélectionner une databases : 

> use nomdeladb;

Montrer les tables : 

> show tables;

Créer une table : 

> CREATE TABLE Persons(

> PersonID int,

> LastName varchar(255),

> FirstName varchar(255),

> Address varchar(255),

> City varchar(255)

> );

Insérer des données dans notre table crée : 

> INSERT INTO Persons (PersonID, LastName, FirstName, Address, City)

> VALUES ('1', 'Gorlier', 'Martin', 'Chemin des roches', 'Dongelberg');



### Maintenance : 

Arrêter le container : 

> docker stop mysqlserver

Fonctione avec le --name du container

Supprimer le container arrêté : 

> docker rm mysqlserver

Accèder au container en mode console : 

> docker exec -it mysqlserver bash 