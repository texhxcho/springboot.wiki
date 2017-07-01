# tomcat 배포 설정









~~ tomcat/conf/server.xml ~~
~~~
~~    <Engine name="Catalina" defaultHost="localhost">~~
~~~

~~ {Tomcat}/conf/Catalina/localhost/{servce명}.xml 추가~~
~~~
~~apache-tomcat-8.5.15/conf/Catalina/localhost/mj.xml~~

<?xml version="1.0" encoding="UTF-8"?>
<Context path="/" docBase="Tomcat 9.0/ctxapps/MJService-0.0.1-SNAPSHOT.war" debug="0" reloadable="true" crossContext="true" privileged="true" >

    <WatchedResource>WEB-INF/web.xml</WatchedResource>
</Context>
~~~

~~ webapps 디렉토리 배포 ~~
~~~
webapps/MJService-0.0.1-SNAPSHOT.war
~~~
