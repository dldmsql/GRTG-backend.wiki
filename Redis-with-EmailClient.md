## What is Redis
key-value 형태의 비정형 데이터를 저장하고 관리하기 위한 오픈 소스 기반의 비관계형 DBMS이다.
즉, DB, cache, message broker 로 사용되며 in-memory 데이터 구조를 가진 저장소이다.

## Why to use Redis
DB가 있음에도 불구하고 Redis를 사용하는 이유는 무엇일까?
DB는 데이터를 물리적 디스크에 직접 쓰기 때문에 Server에 문제가 발생하더라도 데이터가 손상되지 않는다. 다만, 매번 디스크에 접근해야 하기 때문에 사용자가 많아질수록 부하가 많아져 성능이 떨어진다.
사용자가 많은 서비스의 경우, DB의 과부하를 막기 위해 캐시 서버를 사용한다.

캐시는 한 번 읽어온 데이터를 임의의 공간에 저장하여 다음에 읽을 때는 빠르게 결과를 받을 수 있도록 도와주는 공간이다. 같은 요청이 여러 번 들어오는 경우, 매번 DB를 거치는 것이 아니라 캐시 서버에서 첫 번째 요청 이후 저장된 결과를 바로 내려주기 때문에 DB의 부하를 줄이고 성능 면에서도 장점이 있다.

## What is feature about Redis
1. key-value 구조이기 때문에 query를 사용하지 않는다.
2. 데이터를 디스크에 쓰는 구조가 아니라 메모리에서 처리하기 때문에 속도가 빠르다.
3. String, List, Set, Sorted Set, Hash 자료 구조를 지원한다.
> String : 일반적인 key-value 형태
Set : String의 집합 
Sorted Set : 중복된 데이터를 담지 않는다. 
List : Array 형식의 데이터 구조이다.

4. Single Thread이다. 
   한 번에 하나의 명령만을 처리할 수 있다. 그렇기 때문에 중간에 처리 시간이 긴 명령이 들어오면, 그 뒤에 명령들은 모두 대기 상태이다.

## Notice for usage
* Server에 장애가 발생했을 경우, 그에 대한 대비책이 있어야 한다.
  > 왜??
in-memory 특성상, Server에 장애가 발생하면 데이터 유실이 발생할 수 있기 때문이다.
* 메모리 관리가 중요하다.
* single thread 특성 상, 한 번에 하나의 명령만 처리할 수 있다.

## Practice

RedisClient.java
```` bash
@Service
public class RedisClient {

  private final RedisTemplate<String, String> redisTemplate;

  @Autowired
  public RedisClient(RedisTemplate<String, String> redisTemplate) {
    this.redisTemplate = redisTemplate;
  }

  public void setValue(String key, String value, long timeOut) {
    ValueOperations<String, String> values = redisTemplate.opsForValue();
    values.set(key, value, Duration.ofMinutes(timeOut));
  }

  public String getValue(String key) {
    ValueOperations<String, String> values = redisTemplate.opsForValue();
    return values.get(key);
  }
}

````
위의 클래스는 Redis를 사용하기 위한 util 클래스이다.

`RedisClient`에 정의된 함수를 보면, RedisTemplate<S, S>를 사용해 key-value 형식으로 데이터를 저장하고 찾는다. 
`setValue` 할 경우에는 유효시간도 직접 지정할 수 있다.

### RedisClient가 필요한 경우가 언제일까?
이메일 인증이나 전화번호 인증 같은 경우이다. 1회성으로 사용될 정보를 DB에 접근하여 물리 디스크에 넣는 것은 자원의 낭비이다.

```` bash
@Service
@RequiredArgsConstructor
public class AuthService {

  @Value("")
  private Long redisTokenExpirationTime;

  private final String prefix = "email_verify";
  private final String nickname = "groot";

  private final JwtProvider jwtProvider;
  private final PasswordEncoder passwordEncoder;
  private final UserRepository userRepository;
  private final UserInfoRepository userInfoRepository;
  private final EmailClient emailClient;
  private final RedisClient redisClient;

  public void sendVerifyEmail(String email) {
    String code = EmailClient.createCode();
    emailClient.send(email, code);

    String key = prefix + email;
    redisClient.setValue(key, code, 3L);
  }

  public void checkVerifyEmail(AuthDto.CheckEmailRequest request) {
    String key = prefix + request.getEmail();
    Optional<String> value = Optional.ofNullable(redisClient.getValue(key));

    value.orElseThrow(() -> new ApiException(ApiExceptionEnum.TIME_OUT_EXCEPTION));

    if (!value.get().equals(request.getCode())) {
      throw new ApiException(ApiExceptionEnum.INVALID_CODE_EXCEPTION);
    }
  }
...
}
````

위의 코드를 보면, 이메일 인증을 위해 인증코드를 이메일로 전송하는 함수 ( sendVerifyEmail )와 인증코드를 확인하는 함수 ( checkVerifyEmail )가 있다.

이메일 인증을 위해 Client로부터 email을 받고, `EmailClient`를 통해 랜덤으로 생성된 인증 코드를 email 주소로 전송한다. 그 후, email를 식별자로 하여, code를 redis에 저장한다. 이때 유효시간은 3분이다.

EmailClient.java
```` bash
@Service
@RequiredArgsConstructor
public class EmailClient {

  private static final String subject = "제목: 그루터기 회원 가입 인증 절차";

  private final JavaMailSender javaMailSender;

  @Value("")
  private String mailServer;

  public static String createCode() {
    Random random = new Random();
    StringBuilder code = new StringBuilder();

    for (int i = 0; i < 3; i++) {
      int idx = random.nextInt(25) + 65;
      code.append((char) idx);
    }
    int numIdx = random.nextInt(9999) + 1000;
    code.append(numIdx);

    return code.toString();
  }

  private String createMessage(String code) {
    return "회원 가입을 위한 인증번호는 " + code + " 입니다. " + "제한 시간 3분 이내에 인증번호를 입력해주세요.";
  }

  public void send(String email, String code) {
    try {
      MimeMessage mimeMessage = javaMailSender.createMimeMessage();
      MimeMessageHelper helper = new MimeMessageHelper(mimeMessage, true, "utf-8");
      helper.setFrom(mailServer);
      helper.setTo(email);
      helper.setSubject(subject);
      helper.setText(createMessage(code), true);
      javaMailSender.send(mimeMessage);
    } catch (MessagingException e) {
      e.printStackTrace();
    }
  }
}
````
EmailClient에서는 `JavaMailSender`를 이용해 이메일을 보낸다.
> JavaMailSender를 사용하기 위해서는 구글 혹은 네이버에서 별도의 과정을 거쳐야 한다. [여기](https://victorydntmd.tistory.com/342) 참고.

다시 돌아가서, Client가 email과 code를 request로 보내면 `checkVerifyEmail()`에서 email를 식별자로 하여 redis로부터 `getValue`로 value를 가져온다. 그 후, code가 동일한 지 혹은 유효시간이 끝났는지 확인한다.