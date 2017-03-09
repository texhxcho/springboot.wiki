## Spring Boot 실행
java -jar $JAR_FILE

## Spring Boot 종료
kill $PID

## 배포방법
Spring Boot 는 기존 jar 로 빌드되어 기존 배포방식과 다르다  
하지만 기존방식과 동일하게 war 로 빌드해서 배포도 가능하다  
http://docs.spring.io/spring-boot/docs/current/reference/html/howto-traditional-deployment.html

### properties 구분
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

* 참조 : http://heowc.tistory.com/38, http://jojoldu.tistory.com/43