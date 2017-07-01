# tomcat 배포 설정

참조문서 : https://docs.spring.io/spring-boot/docs/current/reference/html/howto-traditional-deployment.html

## 1. @SpringBootApplication 구현시 SpringBootServletInitializer 를 상속받는다.
~~~
@SpringBootApplication
public class Application extends SpringBootServletInitializer {

    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(Application.class);
    }

    public static void main(String[] args) throws Exception {
        SpringApplication.run(Application.class, args);
    }
}
~~~

## 2. pom.xml 에 packaging 설정 및 embeded tomcat provided 설정
~~~
<packaging>war</packaging>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-tomcat</artifactId>
        <scope>provided</scope>
    </dependency>
~~~

# 그럼 끝 ㅋㅋㅋㅋ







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
