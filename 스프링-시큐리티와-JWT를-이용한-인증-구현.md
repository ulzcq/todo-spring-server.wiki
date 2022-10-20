_🥨 교재 265~_

## 스프링 시큐리티 필터

![image](https://user-images.githubusercontent.com/43891587/196780786-08ef6d9e-5a1c-4cd2-9e3f-cecf07b63141.png)

토큰 인증을 위해 컨트롤러 메서드 첫 부분마다 인증 코드를 작성해야 하는데, 이 문제는 스프링 시큐리티의 서블릿 필터를 사용해 해결한다.

![image](https://user-images.githubusercontent.com/43891587/196900682-00cc0a46-4228-4bfa-a8ae-f7f8a679a57a.png)

- 스프링 시큐리티 프로젝트를 추가하면 FilterChainProxy라는 필터를 서블릿 필터에 끼워 넣어준다.
- FilterChainProxy 안에서는 내부적으로 스프링이 관리하는 스프링 빈 필터를 실행시킨다.

## JWT를 이용한 인증 구현
### JWT Custom Filter 구현
OncePerRequestFilter 를 상속해서 Jwt 인증 필터를 구현하는 과정은 다음과 같다.

1. request를 통해 http 요청을 파싱해 토큰을 가져온다.
2. 토큰 검사. jwt이므로 인가 서버에 요청하지 않고도 검증이 가능하다. 앞서 구현한 TokenProvider.validateAndGetUserId 메서드를 사용해 검증 후 userId를 받아온다. 물론 위조된 경우 예외처리된다.
3. 인증 완료가 되면 사용자 인증정보를 저장하는(생성자에 유저아이디나 권한을 설정해준다) UsernamePasswordAuthenticationToken 객체를 생성한다. 사용자 요청이 끝날 때까지 서버가 들고있어야 하기 때문에,  SecurityContextHolder.createEmptyContext() 메서드로 새 컨텍스트를 생성한 뒤 인증 정보인 UsernamePasswordAuthenticationToken 객체를 넣고 SecurityContextHolder에 등록한다.
4. dofilter 메서드로 필터체인의 다음 필터를 호출한다.

> 참고 : SecurityContext는 기본적으로 ThreadLocal에 저장되므로 각 스레드마다 하나의 컨텍스트를 관리할 수 있으며 같은 스레드 내라면 어디에서든 접근가능하다. ThreadLocal에 저장된 오브젝트는 각 스레드별로 저장되고, 마찬가지로 불러올 때도 내 스레드에서 저장한 오브젝트만 불러올 수 있다

### Controller 적용
자 이제 컨트롤러에 적용해보자.
인증이 필요한 TodoController 메서드의 파라미터에 `@AuthenticationPrincipal String userId` 를 붙여서 유저 아이디를 받아와 쓰면된다.

```java
  @GetMapping
  public ResponseEntity<?> retrieveTodoList(@AuthenticationPrincipal String userId){
    // (1) get todo list
    List<TodoEntity> entities = service.retrieve(userId);
    ...
  }
```

- 위의 Jwt 인증 필터에서 사용자 인증정보를 저장하는 UsernamePasswordAuthenticationToken 객체의 생성자 첫 매개변수로 넣은 것이 AuthenticationPrincipal이다.
- 스프링이 authentication 객체에서 principal(유저 아이디)를 가져와 컨트롤러 메서드에 넘겨주는 과정을 모두 해준다.

포스트맨으로 테스트 해보면 사용자마다 자신이 추가한 Todo만 반환되는 것을 확인할 수 있다.

## 패스워드 암호화
스프링이 기본적으로 제공하는 BCryptPasswordEncoder를 사용해 패스워드를 암호화하자.

BCryptPasswordEncoder는 인코딩 할 때 랜덤하게 의미없는 값, salt를 붙여 결과를 생성한다.

BCryptPasswordEncoder는 두 값의 일치 여부를 알려주는 matches() 메서드를 제공하므로 이것을 사용해 DB에 있는 pw와 입력받은 pw를 비교하면 된다.

```java
@Slf4j
@RestController
@RequestMapping("/auth")
public class UserController {
...
    private PasswordEncoder passwordEncoder = new BCryptPasswordEncoder();

    /** 회원가입 */
    @PostMapping("/signup")
    public ResponseEntity<?> registerUser(@RequestBody UserDTO userDTO) {
        try {
            //null이 가능하므로 pw가 존재하는지 반드시 확인
            if(userDTO == null || userDTO.getPassword() == null ) {
                throw new RuntimeException("Invalid Password value.");
            }
            // UserDTO -> UserEntity 요청을 이용해 저장할 유저 만들기
            UserEntity user = UserEntity.builder()
                    .username(userDTO.getUsername())
                    .password(passwordEncoder.encode(userDTO.getPassword())) //pw 암호화
                    .build();
           ...
```