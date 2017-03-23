## Spring Boot 왜 써야해?
### 간편한 설정
- 반복적인 설정해야 하는 Config 정보들은 이미 대부분 정해져 있고 프로젝트 생성마다 동일하게 사용하고 있음
- 이러한 점을 착안하여 프로젝트 성격에 따라 사용되는 기술 패턴을 규격화 하여 미리 설정된 Config 코드를 Maven 으로 제공
- 그래서? 어떤 방식으로? spring-boot-starter 프레임웍 레벨
![](http://cfile23.uf.tistory.com/image/222B784B57EE7E512A430A)

### Spring-boot-starter 3가지 구성
- spring-boot-starter-parent
- spring-boot-starter
- spring-boot-starter-xxx

### 간단한 배포서버 구축
- 단독파일로 실행 가능(jar)

### 편리한 의존성 관리
- 기존 Spring의 경우 호환 Dependency 확인 필요
- starter 시리즈의 의존성 버전, 추가의존성 호환성 모두 보장

### Actuator
- Application 상태를 실시간으로 확인 가능
- Context 에 등록된 Bean, 사용중인 Heap 사이즈, 요청한 HTTP 상태 등등
![](http://cfile27.uf.tistory.com/image/2415C25057EE7FE207801E)
![](http://cfile22.uf.tistory.com/image/27474A4957EE800E2B5806)

### SpringBootApplicatin
~~~~
@SpringBootApplication = @Configuration + @EnableAutoConfiguration + @ComponentScan
~~~~

## 프로젝트 생성
start.spring.io 에서 소스를 zip 파일로 생성하여 다운로드

## Spring Boot 실행
java -jar $JAR_FILE

## Spring Boot 종료
kill $PID

## 배포방법
Spring Boot 는 기존 jar 로 빌드되어 기존 배포방식과 다르다  
하지만 기존방식과 동일하게 war 로 빌드해서 배포도 가능하다  
http://docs.spring.io/spring-boot/docs/current/reference/html/howto-traditional-deployment.html

### Jenkins 빌드시
Post Steps > Execute Shell 에 아래와 같이 설정
~~~~
echo "mvn spring-boot:run" | at now + 1 minutes
~~~~
이때 다음과 같은 오류가 발생하면, 권한설정을 추가하면 해결됨
~~~~
cannot set egid: Operation not permitted+
sudo chmod u+s /usr/bin/at
~~~~

### 배포시 properties Profile 설정
~~~~
application-{custom}.properties

application-local.properties
application-prod.properties
application-qa.properties
application-dev.properties

java Dspring.profiles.active=prod -jar spring-server-1.0.0.jar
~~~~

### service 구성
Centos7 이상에서는 systemd 를 이용하여 service 를 손쉽게 등록하여 stop/start 할수 있다.
- []TODO

## 모니터링

### 모니터링용 별도 서버 셋팅
- pom.xml 에 dependency 추가
~~~~
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-server</artifactId>
    <version>1.4.6</version>
</dependency>
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-server-ui</artifactId>
    <version>1.4.6</version>
</dependency>
~~~~
- adding @EnableAdminServer
~~~~
@Configuration
@EnableAutoConfiguration
@EnableAdminServer
public class SpringBootAdminApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootAdminApplication.class, args);
    }
}
~~~~ 

### 모니터링 대상이 되는 서버 셋팅
- pom.xml 에 dependency 추가
~~~~
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-client</artifactId>
    <version>1.4.6</version>
</dependency>
~~~~
- 모니터링 서버로 trigger 설정 추가, application.yml
- security 설정을 false 로 해야 우선 모니터링이 가능함
~~~~
spring.boot.admin.url: http://localhost:8080
management.security.enabled: false
~~~~

- pom.xml 에 로그 설정도 추가
~~~~
<dependency>
    <groupId>org.jolokia</groupId>
    <artifactId>jolokia-core</artifactId>
</dependency>
~~~~
- resources 디렉토리에 logback-spring.xml 파일 추가
~~~~
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <include resource="org/springframework/boot/logging/logback/base.xml"/>
  <jmxConfigurator/>
</configuration>
~~~~


* 참조 : http://heowc.tistory.com/38, http://jojoldu.tistory.com/43
* Spring Boot 에 대해서 : https://es.slideshare.net/heungrae_kim/spring-boot-docker-msa
* Spring Boot 모니터링 : https://github.com/codecentric/spring-boot-admin