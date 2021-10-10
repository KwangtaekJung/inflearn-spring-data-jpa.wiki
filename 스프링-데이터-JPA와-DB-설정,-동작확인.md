### JPA와 DB 설정, 동작확인
#### 궁금한 것
- H2 의존성이 설정되어 있는 경우,
  - application.properties or application.ymml 을 설정하지 않았을 경우 DB datasource 어디를 바라볼 것인가?
  - Test에서는 아무 설정이 되이 있지 않아도 기본적으로 H2로 설정된다. 테스트 잘 수행됨.

#### main/resources/application.yml  
```yml
spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/jpashop
    username: sa
    password:
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        #show_sql: true  #System.out에 출력(운영 환경에서는 사용하면 안됨.)
        format_sql: true

logging.level:
  org.hibernate.SQL: debug  #로거에 출력
  # org.hibernate.type: trace
```
- spring.jpa.hibernate.ddl-auto: create
  - 이 옵션은 애플리케이션 실행 시점에 테이블을 drop 하고, 다시 생성한다.
> 참고: 모든 로그 출력은 가급적 로거를 통해 남겨야 한다.  
> show_sql : 옵션은 System.out 에 하이버네이트 실행 SQL을 남긴다.  
> org.hibernate.SQL : 옵션은 logger를 통해 하이버네이트 실행 SQL을 남긴다.  

> 주의! application.yml 같은 yml 파일은 띄어쓰기(스페이스) 2칸으로 계층을 만듭니다. 따라서 띄어쓰기 2칸을 필수로 적어주어야 합니다.  

#### 실제 동작하는지 확인하기
- 회원 엔티티
```java
@Entity
@Getter @Setter
public class Member {
  @Id @GeneratedValue
  private Long id;
  private String username;
  ...
}
```
- 회원 리포지토리
```java
@Repository
public class MemberRepository {
  @PersistenceContext
  EntityManager em;
  public Long save(Member member) {
    em.persist(member);
  return member.getId();
}

  public Member find(Long id) {
    return em.find(Member.class, id);
  }
}
```
- 테스트
```java
import jpabook.jpashop.domain.Member;
import jpabook.jpashop.repository.MemberRepository;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.transaction.annotation.Transactional;
import javax.persistence.EntityManager;
@RunWith(SpringRunner.class)
@SpringBootTest
public class MemberRepositoryTest {

  @Autowired MemberRepository memberRepository;

  @Test
  @Transactional  // import org.springframework.transaction.annotation.Transactional
  @Rollback(false)
  public void testMember() {
    Member member = new Member();
    member.setUsername("memberA");
    Long savedId = memberRepository.save(member);
    Member findMember = memberRepository.find(savedId);
    Assertions.assertThat(findMember.getId()).isEqualTo(member.getId());
    Assertions.assertThat(findMember.getUsername()).isEqualTo(member.getUsername());
    Assertions.assertThat(findMember).isEqualTo(member); //JPA 엔티티 동일성 보장
  }
}
```

#### 쿼리 파라미터 로그 남기기
- 로그에 다음을 추가하기 org.hibernate.type : SQL 실행 파라미터를 로그로 남긴다. (이걸로는 부족함. 외부 라이브러리도 써보자.)  
- 외부 라이브러리 사용
  - https://github.com/gavlyukovskiy/spring-boot-data-source-decorator
- 스프링 부트를 사용하면 이 라이브러리만 추가하면 된다.
  - implementation 'com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.5.6'
> 참고: 쿼리 파라미터를 로그로 남기는 외부 라이브러리는 시스템 자원을 사용하므로, 개발 단계에서는 편하게 사용해도 된다.  
  하지만 운영시스템에 적용하려면 꼭 성능테스트를 하고 사용하는 것이 좋다.