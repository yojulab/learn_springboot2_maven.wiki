## [스프링부트 개념 정리 Youtube](https://youtube.com/playlist?list=PL93mKxaRDidG_OIfRQ4nztPQ13y74lCYg)
• 스프링은 프레임워크이다.  
• 스프링은 오픈소스이다.  
• 스프링은 IOC 컨테이너를 가진다.  
• 스프링은 미 를 지원한다.  
• 스프링은 엄청나게 많은 필터를 가지고 있다.  
• 스프링은 엄청나게 많은 어노테이션을 가지고 있다.  
• 스프링은 MessageConverter를 가지고 있다. 기본값은 현재 Json이다.  
• 스프링은 BufferedReader와 BufferedWriter를 쉽게 사용할 수 있다.  
• 스프링은 계속 발전중이다.  
---
- 아래 요소들 통해 느슨한 결합 (Loose Coupling)
   + 의존성 주입(DI, Dependency Injection)
   + 제어역전(IoC, Inversion of Control)
   + 관점 지향 프로그래밍(AOP) 

### 관점 지향 프로그래밍 (AOP, Aspect Oriented Programming)
- OOP를 보완하는 수단
- 공통 기능을 모듈화해 연결함으로써 유지보수에 용이
- 로직 수정 없이 추가 가능

## Spring MVC vs Spring Boot
- Spring Framework : Java 기반 웹 애플리케이션 개발을 위한 오픈소스 프레임워크
   - Spring MVC, Expression Language (SpEL), JDBC
   - Spring AOP, ORM
   - Spring Test
   - Spring Security
- Spring Boot : Spring Framework 설정들을 자동화하는 Spring 기반 프레임워크
   + spring-boot-starter-web-service : SOAP 웹 서비스
   + spring-boot-starter-web : RESTful 응용 프로그램
   + spring-boot-starter-test : 단위 테스트, 통합 테스트 
   + spring-boot-starter-jdbc : 기본적인 JDBC
   + spring-boot-starter-security : 스프링 시큐리티 (인증, 권한)
   + spring-boot-starter-data-jpa: Spring Data JPA (Hibernate)
   + spring-boot-starter-cache

![](https://velog.velcdn.com/images%2Fhellonayeon%2Fpost%2F047d6d35-3f1a-4868-8aeb-c4a95b24caec%2Fimage.png)