## Main Functions
- refer : [Code](https://www.tutorialspoint.com/spring_boot/spring_boot_quick_start.htm), [youtube](https://youtube.com/playlist?list=PLlTylS8uB2fBOi6uzvMpojFrNe7sRmlzU)
- REST API : 설계 규칙 등
- pom.xml 설명 : ?
- MVC 패턴 설명 ?
- Hello World : @RestController(@Controller + @ResponseBody), talend api tester chrome extension
- GET API : @RequestMapping, @GetMapping, @PathVariable, @RequestParam(Map<?,?)>) with entrySet().forEach()
- DataBase 연결
- POST API : @PostMapping, @RequestBody(Map<?,?)>)
- [PUT API, DELETE API](https://youtu.be/oNSj_9mwtz4) : @DeleteMapping, @PutMapping, @PatchMapping
- Lombok : @Getter, @Setter, @NoArgConstructor, @Data, @ToString, ...
- DTO(VO), DAO(Repository), Entity(Table, Domain)
- ORM(Persistent API) : JPA(Spring Data JPA), Hibernate 
   + 장점
   + 단점 
- logback : https://gustavopeiretti.com/logging-with-spring-boot/
- Validation : add pack stater-validation, @Valid
- Exception 
   + @ControllerAdvice, @ExceptionHandler
   + Custom Exception
---
예외 클래스
모든 예외 클래스는 Throwable 클래스를 상속 받고 있음
Exception은 수많은 자식 클래스가 있음
RuntimeException은 Unchecked Exception이며, 그 외 Exception은 Checked Exception으로 볼 수 있음
처리여부
확인시점
예외발생시 트랜잭션
Checked Exception
반드시 예외 처리 필요
컴파일 단계
롤백하지 않음
대표 예외
10Exception
SQLException
Unchecked Exception
명시적 처리 강제하지 않음
실행 중 단계
롤백함
NullPointerExcepti@
Illegal ArgumentException
IndexOutOfBoundException
---
- RestTemplate
   + 비동기 방식에는 AsyncRestTemplate 사용 가능
   + getForObject(), getForEntity(), postForEntity(), delete(), exchange()
- (테스트 코드 적용하기 (JUnit, TDD) [ 스프링 부트 (Spring Boot) ])[https://youtu.be/SFVWo0Z5Ppo]


### Beginner Functions
### Intermediate Functions
### Advanced Functions