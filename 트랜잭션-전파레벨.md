# propagation  
트랜잭션을 시작하거나, 기존 트랜잭션에 참여하는 방법을 결정하는 속성이다.  
메서드안에서 다른 메서드를 호출할때 이 다른메서드에 대한 설정을 하려고 할 때 주로 쓰게 된다.  

### 주의 사항 : 이 테스트를 해볼 때에는 한 개의 Bean에서 테스트 해보지 말고, 두 개의 Bean으로 만들어서 테스트 해야한다.  
### 그렇지 않으면, 스프링 내부에서 Transaction관리를 Bean단위로 관리하고 있어서 트랜잭션 분리가 되지 않는다.

***

## REQUIRED
호출한 메서드에 트랜잭션이 있다면 합류하고, 없다면 트랜잭션을 하나 생성한다.  
예외 발생시 모든 데이터의 롤백이 일어나게 된다.   
  
부모 메서드와 자식 메서드를 각각 작성하면 다음과 같다.

```java
    @Transactional
    public void saveMemberPropagationRequired() {
        Member member = Member.builder()
                .age(29L)
                .name("전파 레벨 Required 테스트")
                .build();
        em.persist(member);
        try {
            memberService2.saveMember2PropagationRequired();
        } catch (DataAccessException e) {
            log.info(e.getMessage());
        } finally {
            em.flush();
            em.clear();
        }
    }


    @Transactional(propagation = Propagation.REQUIRED, rollbackFor = DataAccessException.class)
    public void saveMember2PropagationRequired() throws DataAccessException {
        Member member2 = Member.builder()
                .age(30L)
                .name("전파 레벨 Reuqired 테스트 롤백")
                .build();
        em.persist(member2);
        throw new DataAccessException("transaction rollback") {};
    }


```  
  
<img width="712" alt="image" src="https://user-images.githubusercontent.com/81105748/183315822-548dcb67-d49f-422a-bd7c-126bf60b8bdd.png">  
  
호출 메서드의 트랜잭션이 생성되면서 호출된 메서드가 참여하고, 롤백이 동시에 되는것을 확인 할 수 있다.  


***


## REQUIRES_NEW  
호출한 메서드와 독립된 트랜잭션을 생성한다. 이 때, 호출한 메서드나 현재 메서드나 예외가 발생해도  
예외가 발생한 곳에서만 롤백이 일어나게 된다. 


```java

    @Transactional
    public void saveMemberPropagationRequiresNew() {
        Member member = Member.builder()
                .age(29L)
                .name("전파 레벨 REQUIRES_NEW 테스트")
                .build();
        em.persist(member);
        try {
            memberService2.saveMember2PropagationRequiresNew();
        } catch (DataAccessException e) {
            log.info(e.getMessage());
        } finally {
            em.flush();
            em.clear();
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = DataAccessException.class)
    public void saveMember2PropagationRequiresNew() {
        Member member2 = Member.builder()
                .age(30L)
                .name("전파 레벨 REQUIRES_NEW 테스트 롤백")
                .build();
        em.persist(member2);
        throw new DataAccessException("transaction rollback") {};
    }

```  
  
<img width="676" alt="image" src="https://user-images.githubusercontent.com/81105748/183315956-7007a465-bcab-41de-b71b-ba0ff0f81402.png">  
  
독립된 트랜잭션이 생성되어 REQUIRES_NEW에서 예외가 발생하여 롤백이 되어도, 호출한 메서드는 
commit되어있음을 알 수 있다.  

아래는 조회쿼리를 사용해서 확인했을 때의 로그이다.  
  
![image](https://user-images.githubusercontent.com/81105748/183316068-145c0f07-16a9-4a6a-b05e-514a96c469e8.png)  
  

***
 

## MANDATORY  
호출한 메서드의 트랜잭션에 합류하는데, 호출한 메서드의 트랜잭션이 없으면 예외를 발생시킨다.   
  
테스트를 해보기 위하여 호출한 메서드에 트랜잭션을 제거하고 호출을 해보았다.  
  
```java
    public void saveMemberPropagationMandatory() {
        try {
            memberService2.saveMember2PropagationMandatory();
        } catch (DataAccessException e) {
            log.info(e.getMessage());
        }
    }

    @Transactional(propagation = Propagation.MANDATORY)
    public void saveMember2PropagationMandatory() {
        Member member2 = Member.builder()
                .age(30L)
                .name("전파 레벨 MANDATORY 테스트 롤백")
                .build();
        em.persist(member2);
    }

```  
  
![image](https://user-images.githubusercontent.com/81105748/183316901-58723da3-9345-411a-a339-44608a3afb4c.png)  

IllegalTransactionStateException: No existing transaction found   
호출된 메서드에 트랜잭션이 없다고 하면서 예외가 발생한다.  

***
 

## NEVER  
호출한 메서드에 트랜잭션이 존재하면 예외를 발생시키고, 트랜잭션은 생성하지 않는다.  
  
이번에는 호출한 메서드에 트랜잭션을 줘서 예외가 발생하는지 확인해본다.  

```java
    @Transactional
    public void saveMemberPropagationNever() {
        Member member = Member.builder()
                .age(29L)
                .name("전파 레벨 Never 테스트")
                .build();
        em.persist(member);
        try {
            memberService2.saveMember2PropagationNever();
        } catch (DataAccessException e) {
            log.info(e.getMessage());
        } finally {
            em.flush();
            em.clear();
        }
    }


    @Transactional(propagation = Propagation.NEVER)
    public void saveMember2PropagationNever() {
        Member member2 = Member.builder()
                .age(30L)
                .name("전파 레벨 NEVER 테스트 롤백")
                .build();
        em.persist(member2);
    }

```    
    
![image](https://user-images.githubusercontent.com/81105748/183316312-18277210-efe0-467e-add8-ffa53d2f7581.png)

트랜잭션이 존재하는 것을 찾았다며 IllegalTransactionStateException 예외를 발생시킨다.

***
 

## SUPPORTS  
호출한 메서드에 트랜잭션이 있으면 합류, 아니면 생성하지 않는다.
호출한 메서드에 트랜잭션을 걸지 않고 실행해보면 ..   


```java
  
    public void saveMemberPropagationSupports() {
        try {
            memberService2.saveMember2PropagationSupports();
        } catch (DataAccessException e) {
            log.info(e.getMessage());
        }
    }

    @Transactional(propagation = Propagation.SUPPORTS)
    public void saveMember2PropagationSupports() {
        Member member2 = Member.builder()
                .age(30L)
                .name("전파 레벨 SUPPORTS 테스트 롤백")
                .build();
        em.persist(member2);
        throw new DataAccessException("SUPPORTS 롤백입니다.") {};
    }

```  

이 경우는 Entity Manager에서 트랜잭션이 필요하기 때문에  

![image](https://user-images.githubusercontent.com/81105748/183317058-0c58b0c2-f7d4-4b52-aab5-0f6d55bc3237.png)

TransactionRequiredException이 터지게 되어 롤백이 된다..


***


## NOT_SUPPORTS
호출한 메서드에 트랜잭션이 있으면 보류, 아니면 생성하지 않는다.
위와 같은 상황이 벌어지기 때문에 따로 테스트한 것은 적지 않겠다.

***


## NESTED  
호출한 메서드에 트랜잭션이 존재하면 중첩트랜잭션을 생성한다. 현재 메서드에 예외가 발생하면  
현재 메서드만 롤백되고 호출한 메서드는 롤백되지 않으며, 호출한 메서드가 예외가 발생하면  
현재 메서드는 롤백된다.  (주문 후 포인트 적립과 같은 곳에 쓰면 좋겠다.)

H2 데이터베이스가 세이브 포인트를 지원하지 않아서 테스트를 해보지 못 했다.
Oracle에서 지원한다고 한다.
***




