## What is Session
Session은 Client 별로 각각의 상태 정보를 Server에 저장하는 기술이다.

## Why to use session
만약, Server가 Client의 상태 정보를 유지할 수 없다면, Client는 연속적인 동작을 할 수 없다.
우리 서비스를 예로 들면, 유저가 여러 개의 약속을 잡는다고 가정하자.
 유저가 약속 신청을 하면, Server는 이를 대기 상태로 둔다. 
그리고 유저가 또 다른 약속을 잡으면, Server는 이전에 잡은 약속이 있는지 파악이 안된다. 
http 통신이 stateless 하기 때문이다. 이전의 상태를 유지하고 있지 않기 때문에 알 수 없다.

이는 로그인에서도 마찬가지이다. 
로그인을 하고 난 뒤, 로그인 상태를 유지하지 않는다면? 
우리가 포스트맨으로 api 테스트를 할 때처럼 기능 한 번을 테스트하기 위해 로그인을 거쳐야만 한다.

그래서 Client 별로 세션 ID를 부여하고 상태 정보를 유지해야 한다.

## Practice

AuthController.java
```` bash
@PostMapping("/auth/register")
  public ResponseEntity<BasicResponse> register(@Valid @RequestBody AuthDto.Request request,
      BindingResult bindingResult) {

    if (bindingResult.hasErrors()) {
      throw new ApiException(ApiExceptionEnum.BAD_REQUEST_EXCEPTION);
    }

    AuthDto.Response response = authService.register(request);

    return ResponseEntity.ok(BasicResponse.builder()
        .message("register user success").data(response).build());
  }
````
위의 코드는 `auth/register` URL로 POST 요청을 보낼 때, 동작하는 회원가입 api이다.
AuthDto.Request로 회원가입에 필요한 데이터를 받는다. 이때, request 내부에 지정된 형식에 맞지 않은 데이터가 전송되면 `bindingResult`를 통해 오류를 던진다.
올바른 형식으로 request 데이터가 전송되었다면, `authService.register()`가 동작한다.

AuthService.java
```` bash
public AuthDto.Response register(AuthDto.Request request) {
    Optional<User> user = userRepository.findByEmail(request.getEmail());
    if (user.isPresent()) {
      throw new ApiException(ApiExceptionEnum.EMAIL_DUPLICATION_EXCEPTION);
    }

    request.setPassword(passwordEncoder.encode(request.getPassword()));

    User cuser = UserMapper.INSTANCE.toEntity(request, LoginType.GENERAL, nickname);
    User registerUser = userRepository.save(cuser);

    if (registerUser.getNickname().equals(nickname)) {
      registerUser.setNickname(registerUser.getNickname() + "-" + registerUser.getId());
    }

    UserInfo userInfo = userInfoRepository.save(new UserInfo());

    User modifiedUser = UserMapper.INSTANCE.toModify(registerUser, userInfo);
    userRepository.save(modifiedUser);

    return UserMapper.INSTANCE.toResponseDto(modifiedUser, modifiedUser.getUserInfo());
  }
````

본 프로젝트에서는 user를 식별하는 데 `email`을 사용하기 때문에, userRepository에서 email로 이미 존재하는 유저인지 확인한다.
새로 가입하는 유저라면, 유저가 입력한 `password`를 암호화하는 과정을 거친다. ( `PasswordEncoder` 클래스의 `encode()`를 이용한다. )

request 객체를 user entity로 변경하는 작업을 Mapper를 통해 처리한다. ( mapper에 대한 자세한 내용은 위키의 mapstruct 참고 )

Mapper를 통해 만들어진 user를 userRepository에 저장하고, return 받은 user의 nickname이 기본으로 정의된 nickname ( groot )과 같다면, nickname에 "-id"를 붙여준다.

이후, 빈 값을 갖는 userInfo entity를 userInfoRepository에 저장한 뒤, user에 넣어준다. 
이 작업을 거치는 이유는 front와 back이 서로 합의한 response data 형식을 지키기 위함이며, mapper를 사용할 시, entity에 해당하는 값이 null이라면 해당 field를 노출시키지 않는다. 

```` bash
@Validated
@RequiredArgsConstructor
@RestController
public class AuthController {

  private final UserService userService;
  private final AuthService authService;
  private final OauthClient oauthClient;

  @PostMapping("/auth/login")
  public ResponseEntity<BasicResponse> login(@RequestBody AuthDto.Request request) {

    User user = userService.getUserByEmail(request);
    Token token = authService.login(user, request);

    AuthDto.Response response = UserMapper.INSTANCE.toResponseDto(user, user.getUserInfo());

    HttpHeaders responseHeaders = setHeader(token, true);

    return new ResponseEntity<>(BasicResponse.builder()
        .message("login success").data(response).build(), responseHeaders,
        HttpStatus.OK);
  }
...
}
````

위의 코드는 로그인 api이다. 
AuthDto.Request로 user 자체를 가져와서 `userService.login()`을 통해 `Token`을 return 받는다.

```` bash
@Service
@RequiredArgsConstructor
public class AuthService {

  @Value("")
  private Long redisTokenExpirationTime;

  private final String prefix = "";
  private final String nickname = "groot";

  private final JwtProvider jwtProvider;
  private final PasswordEncoder passwordEncoder;
  private final UserRepository userRepository;
  private final UserInfoRepository userInfoRepository;
  private final EmailClient emailClient;
  private final RedisClient redisClient;

  public Token login(User user, AuthDto.Request request) {

    if (passwordEncoder.matches(request.getPassword(), user.getPassword())) {
      Token token = generateToken(user.getId(), user.getEmail());
      session(token.getAccessToken(), user.getId());
      return token;
    } else {
      throw new ApiException(ApiExceptionEnum.LOGIN_FAIL_EXCEPTION);
    }
  }
...
}
````
암호화된 비밀번호가 맞는지 확인한 뒤, `generateToken(user.getId(), user.getEmail());`로 Token을 생성한다. 

```` bash
public Token generateToken(int id, String email) {
    Token token = new Token();
    token.setAccessToken(jwtProvider.generateAccessToken(id, email));
    token.setRefreshToken(jwtProvider.generateRefreshToken(id, email));

    return token;
  }
````
Token 객체를 만들어서, `accessToken`과 `refreshToken` 각각을 set해준다.

Token.java
```` bash
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Token {

  private String accessToken;
  private String refreshToken;
}

````
set을 하기 위해서 넣어주는 token은 jwtProvider 클래스를 이용한다.

JwtProvider.java
```` bash

@Configuration
public class JwtProvider {

  @Value("")
  private String secretKey;

  @Value("")
  private Long accessTokenExpirationTime;

  @Value("")
  private Long refreshTokenExpirationTime;

  public String generateAccessToken(int id, String email) {
    return doGenerateToken(id, email, accessTokenExpirationTime);
  }

  public String generateRefreshToken(int id, String email) {
    return doGenerateToken(id, email, refreshTokenExpirationTime);
  }
public String doGenerateToken(int id, String email, long expireTime) {
    Claims claims = Jwts.claims();
    claims.put("ID", id);
    claims.put("email", email);

    return Jwts.builder().setClaims(claims).setIssuedAt(new Date(System.currentTimeMillis()))
        .setExpiration(new Date(System.currentTimeMillis() + expireTime))
        .signWith(SignatureAlgorithm.HS256, secretKey).compact();
  }
...
}
````
accessToken과 refreshToken을 생성할 때,
 공통적으로 id와 email이 필요하며, 각각에 맞는 시간을 이용해 token을 생성해 `Jwts.builder()`로 String화 한다.

> Claim은 JWT의 payload에 해당한다. Map을 상속하고 있기 때문에 key-value 형태로 값을 넣는다.
JWT는 3개의 부분으로 나뉜다. 
Header ( token type )
Payload ( key-value )
Signature ( Header + Payload + secretKey ) 
[여기](https://velog.io/@dhk22/Spring-Security-%ED%86%A0%ED%81%B0%EB%B0%A9%EC%8B%9D-%EC%9D%B8%EC%A6%9D-JWT) 참고.

다시 정리하면
> 로그인 시, token을 생성한다. token은 accessToken과 refreshToken이 필요하며 이들은 jwtProvider 클래스에 정의된 함수를 통해 만들어진다. 이렇게 만들어진 token은 `user.id`와 함께 `Redis`에 저장된다. 그리고, controller로 return 된다.

controller에서는 token을 response header에 담아 보낸다.

```` bash
 private HttpHeaders setHeader(Token token, boolean isRefresh) {
    HttpHeaders responseHeaders = new HttpHeaders();
    responseHeaders.set("X-AUTH-TOKEN", token.getAccessToken());

    if (isRefresh) {
      ResponseCookie responseCookie = ResponseCookie.from("X-REFRESH-TOKEN",
          token.getRefreshToken()).httpOnly(true).secure(true).path("/").build();
      responseHeaders.set(HttpHeaders.SET_COOKIE, responseCookie.toString());
    }

    return responseHeaders;
  }
````
response header에 `X-AUTH-TOKEN` 식별자로 accessToken을 담고,
`COOKIE`에 refreshToken을 담는다.
로그인을 할 때마다, refreshToken을 set해준다.

## Refresh Token and Access Token
JWT를 통한 인증 방식에는 문제가 있다.
Access Token을 제 3자에게 탈취당할 경우, 유효기간이 끝날 때까지 내 정보가 타인에게 유출될 수 있다는 점이다. 그럼 Access Token의 유효시간을 짧게 하자 ? 그렇게 되면, 유저가 로그인을 자주 해야 한다.
이 문제의 해답은 Refresh Token이다.

Refresh Token은 Access Token과 같은 형태의 JWT이다.
처음 로그인했을 때, Access Token과 같이 발급되면, Access Token의 유효시간이 지났을 때 새롭게 발급해주는 역할을 한다. 
> 예를 들어, Access Token의 유효 시간이 6분이고, Refresh Token의 유효 시간은 2주이라고 하자. 이때 6분이 지났더라도 2주가 지나기 전까지는 Access Token을 계속 새롭게 발급 받을 수 있다.

### 흐름을 정리하자.

|Client|통신|Server|백 로직|
|------|----|-------|-----|
||1. 사용자 로그인||2. 사용자 확인 ( DB )|
||4. Response ( Access Token, Refresh Token )||3. Access Token, Refresh Token 발급|
||5. Request ( Access Token )||6. Access Token 검증|
||7. Response ( Data )|||
||8. Access Token 만료|||
||9. Request ( Access Token )|||
||11. Response ( Access Token 만료 알림 )||10. Access Token 만료 확인|
||12. Access Token 발급 요청 ( Access Token, Refresh Token )||13. Refresh Token 확인 및 새로운 Access Token 발급|
||14. Response ( new Access Token )|||

### 이렇게 refresh token을 사용했을 때의 장점은 ?
기존의 Access Token만 있을 때 보다 안정성을 확보할 수 있다.

### 단점은 ?
1. 구현이 복잡하다.
2. Access Token이 만료될 때마다 재발급 요청을 해야 하는데, 이 과정에서 HTTP 요청 횟수가 많아진다. 이는 Server의 자원 낭비로 이어진다.

[여기](https://steadily-worked.tistory.com/469) 참고.