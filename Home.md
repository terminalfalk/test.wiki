**imagenes oficiales
tag-> etiquea versión imagen
ejemplo
https://hub.docker.com/_/mongo
docker pull mongo:3.6.5-jessie
4dfghgafhas : son capas (no son modificables)
docker images | grep nginx

**Creando nuestra primera imagen
ejemplo crear apache+php

safetycar@raspi ~/Imágenes/docker-images $ vi Dockerfile

docker history -H apache-centos:latest

!!! BORRAR

docker ps -a
CONTAINER ID        IMAGE               COMMAND              CREATED             STATUS                      PORTS               NAMES
5f1780f2ed63        httpd               "httpd-foreground"   17 hours ago        Exited (139) 17 hours ago                       perosa

docker rm -f httpd

----
afetycar@raspi ~/Imágenes/docker-images $ docker images | grep nginx
nginx               latest              9d79d7349d33        6 days ago          103MB
safetycar@raspi ~/Imágenes/docker-images $ docker rm -f nginx
Error: No such container: nginx
----

**18. Probando la funcionalidad de nuestra primera

20. Introducción al Dockerfile

21. Dockerfile - From/ Run / Copy / Add

docker build -t apache . 
docker run -d -p 80:80 apache
*dentro del contenedor
docker exec -ti jenkins bash
exit

docker exec -u root -ti jenkins bash
caso password
cat /var/... pass
.....





comando COPY

COPY beryllium /var/www/html

CMD ....

ADD star.... /var/....

contenedores
docker pull jenkins
d segundo plano
docker run -d jenkins
docker run -d -p 8080:8080 jenkins
se ppuede crear distintos con varios puertos
docker exec <container_name> cat /var/jenkins_home/secrets/initialAdminPassword
root@0024JXM:/var# docker exec -it optimistic_mahavira bash
jenkins@883a7e5d1770:/$ cd /var/jenkins_home/secrets
jenkins@883a7e5d1770:~/secrets$ cat initialAdminPassword
616bf300b92c49aab905696c36055432
user peter 8211 
https://stackoverflow.com/questions/51007343/how-can-i-find-initial-password-for-jenkins/52399699
borrar contenderores
docker rm -f 

39 iniciar reinicar dtener
docker rename romantic .. jenkins
detener
docker stop jenkins start

40 variable de entorno
primero en Dockerfile
eliminar todos los contenedores q es id
 docker ps -q | xargs docker rm -f
 
 caso imagen con variables de entorno
 usamos Dockerfile para una variable creado con env
 una vez creado podemos añadir más variables
 docker run -dti -e "prueba1=4321" --name environment env
 
 44. Apache - nginx - tomcat
 docker run -d -p 8888:80 --name nginx nginx
 docker run -d  -p 9999:80 --name apache httpd
 docker pull tomcat:9.0.8-jre8-alpine
 docker run -d -p 7070:8080 --name my-tomcat tomcat:9.0.8-jre8-alpine
 
 luego puedes entrar para configurar-->  docker exec -it apache bash (exit)
 
 45.  https://hub.docker.com/_/postgres/
 docker pull postgres
 docker run -d --name postgres -e "POSTGRES_PASSWORD=12345678" -e "POSTGRES_USER=docker" -e "POSTGRES_DB=docker-db" -p 5432:5432 postgres
 docker exec -ti postgres bash
 psql -d docker-db -U docker
 
 47 administrar usuarios
 
 48 ver recurso en uso
 docker stats apache
 
CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O           BLOCK I/O   PIDS
03ec29e9f594   apache    0.01%     7.578MiB / 11.56GiB   0.06%     5.68kB / 1.25kB   0B / 0B     82

limitamos: docker run --help | grep memo
docker run -d -m "500mb" --name apache apache2

ver la cpu 
grep "model name" /proc/cpuinfo

docker run -d -m "1gb" --cpuser-cpus 0-1 --name apache


ejemplo tomcat
docker run -d -m "500mb" --cpuser-cpus 0-1 -p 7070:8080 --name my-tomcat tomcat:9.0.8-jre8-alpine
 
49 copiar archivos
docker cp index.html apache:/tmp

viceversa.... dentor del contenedor
/usr/local/apache2/htdocs

docker cp apache:/var/log/dpkg.log .

50. convertir contenedor en imagen
docker commit centos centos-resultante

51. Sobrescribe el CMD de una imagen sin un Dockerfile!
Simple Httpd

52 Destruir (se autodestruye al salir)
docker run --rm -ti --name centos centos bash

53.  cambiar documento ROOT por defecto en /var/lib/docker
docker info | grep -i root
docker images

vi /lib/systemd/system/docker.service

ExecStart = por la ruta que quieras

systemctl daemon-reload 
systemctl restart docker

sudo systemctl stop docker
rm -rf /opt/*
cd /var/lib/
mv docker /opt

systemctl daemon-reload 
systemctl restart docker
------------------------------------


VOLÚMENES

docker run -d -p 3000:3000 --name my-db -e "MYSQL_ROOT_PASSWORD=12345678" -e "MYSQL_DATABASE=docker-db" -e "MYSQL_USER=docker-user" -e "MYSQL_PASSWRORD=87654321" mysql:5.7

docker logs -f my-db

mysql -u root -p  Access denied for user 'root'@'localhost' (using password: YES)
mysql -u root -h 127.0.0.0.1 -p12345678
---- fallo el puerto 3000?

57. Volúmenes de host - Caso práctico MySQL

creamos carpeta /opt/mysql  -v es el vol

docker run -d -p 3306:3306 --name my-db -e "MYSQL_ROOT_PASSWORD=12345678" -v /opt/mysql/:/var/lib/mysql mysql:5.7

58. Volúmenes anónimos - Caso práctico MySQL

























