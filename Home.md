## Spring Boot 왜 써야해?
### 간편한 설정
![](http://cfile23.uf.tistory.com/image/222B784B57EE7E512A430A)
![](http://cfile23.uf.tistory.com/image/222B784B57EE7E512A430A)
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