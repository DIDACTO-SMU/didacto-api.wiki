(임시)
### 1. 테스트명은 완전한 문장으로 작성한다.
예시  
<img width="412" alt="image" src="https://github.com/user-attachments/assets/6f740be1-8e6d-460c-be04-bde9d8eb6bf1">

### 2. 테스트 클래스의 이름은 테스트 대상 클래스명 + Test다.  
### 3. 테스트 클래스에는 @DisplayName을 추가하지 않는다.  
### 4. 데이터 클랜징은 기본적으로 @Transactional을 이용한다.
### 5. 기본적으로 @SpringBootTest를 이용한다. (@DataJpaTest는 사용하지 않는다. Controller는 @WebMvcTest 사용한다.)