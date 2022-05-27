## ✔️ What is Mapstruct
Controller, Service, Repository 등 Layer 간 데이터를 주고 받을 때나 서비스 로직에서 다른 타입의 객체로 Type Casting을 하거나 여러 객체를 하나로 합쳐야 하는 일이 발생한다. 이런 작업을 getter & setter로 개발자가 직접하지 않고 Mapstruct으로 처리한다.

### Getter & Setter 사용의 문제점
* 코드의 중복 발생
* 데이터 누락의 실수 발생 가능성 높음
* 서비스 로직에서 이 작업을 할 경우, 코드의 복잡성 높아짐
* 가독성 문제

### Mapstruct 장점
* 컴파일 시점에서 어노테이션을 읽어 구현체를 만들어내기 때문에 Reflection 발생하지 않는다.
* 처리속도가 빠르다.
* 컴파일 시, 오류 확인 가능하다.
* 디버깅이 쉽다.
* Build 후, 생성된 코드를 직접 확인할 수 있다.

### ❔What is Reflection

객체를 통해 클래스의 정보를 분석해 내는 프로그래밍 기법이다.
클래스 타입을 알지 못해도 컴파일된 바이트 코드를 통해 역으로 클래스의 정보를 알아내어 해당 클래스를 사용할 수 있다. 이를 통해 자바에서도 동적 바인딩을 할 수 있다.

## 🚀 Start to use Mapstruct
### 1. 의존성 추가
Lombok 의존성 다음에 Mapstruct 의존성을 추가해야 한다.
Lombok의 Getter, Setter, Builder 를 만들고 그 다음에 실행된 Mapstruct이 이를 이용해 코드를 생성하기 때문이다.

### 2. Mapper Interface 만들기
BasicMapper.java
```` bash
public interface BasicMapper<D, E> {

  D toDto(E entity);

  E toEntity(D dto);

}

````
여러 개의 Mapper가 공통으로 갖는 함수를 인터페이스에서 미리 정의한다.

### 3. Customizing mapper about entity

```` bash
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.IGNORE)
public interface PostMapper extends BasicMapper<PostDto, Post> {

  PostMapper INSTANCE = Mappers.getMapper(PostMapper.class);

  @Mapping(source = "dto.title", target = "title")
  @Mapping(source = "dto.content", target = "content")
  @Mapping(source = "dto.creditType", target = "credit")
  @Mapping(source = "dto.imageUrl", target = "imageUrl")
  @Mapping(source = "user", target = "user")
  @Mapping(target = "id", ignore = true)
  @Mapping(source = "schedules", target = "schedules")
  @Mapping(source = "postHashtags", target = "postHashtags")
  Post toEntity(Request dto, User user, List<Schedule> schedules,
      List<PostHashtag> postHashtags);

...
}

````
`BasicMapper` 인터페이스를 상속 받는 `PostMapper` 인터페이스를 만든다.
이때, `@Mapper` 어노테이션을 추가해야 한다. 이는 Mapstruct가 자동으로 PostMapper를 상속받아서 PostMapperImpl를 구현해준다. 

![image](https://user-images.githubusercontent.com/61505572/170617495-feef9a6a-06fd-4e36-b23b-9961d1e36d7c.png)

위의 사진처럼, Mapper 구현 후에 Build 하면 [build] > [generated] > [sources] >[annotationProcessor] > [java] > [main] > [프로젝트명.mapper] > [PostMapperImpl] 위치에 생긴다.

Mapstruct에서는 `PostMapper INSTANCE = Mappers.getMapper(PostMapper.class);` 와 같은 방식으로 Mapper Bean을 만드는 것을 권장한다.

`@Mapping` 어노테이션을 이용해 다양한 조건을 추가할 수 있다.

* 서로 다른 속성 매핑
DTO와 entity의 필드명이 다른 경우, 이를 직접 지정해줄 수 있다.
`@Mapping(source = "파라미터 객체의 변수이름", target = "리턴 객체의 변수이름")`

```` bash
@Mapping(source = "schedules.id", target = "scheduleId")
  @Mapping(source = "schedules.date", target = "date", dateFormat = "yyyy-MM-dd")
  @Mapping(source = "schedules.startTime", target = "startTime", dateFormat = "HH:mm:ss")
  @Mapping(source = "schedules.endTime", target = "endTime", dateFormat = "HH:mm:ss")
  @Mapping(source = "schedules.region", target = "region")
  @Mapping(source = "schedules.place", target = "place")
  ScheduleDto.Response toScheduleResponses(Schedule schedules);

  default String asStringRegion(RegionType type) {
    return type != null ? type.toString() : null;
  }

  default RegionType asRegionType(String region) {
    return region != null ? RegionType.getEnum(region) : null;
  }

  default String asStringDate(Date date) {
    return date != null ? new SimpleDateFormat("yyyy-MM-dd")
        .format(date) : null;
  }

  default Date asDate(String date) {
    if (date == null) {
      return null;
    } else {
      return java.sql.Date.valueOf(date);
    }
  }

  default String asStringTime(Time time) {
    return time != null ? new SimpleDateFormat("HH:mm:ss")
        .format(time) : null;
  }

  default Time adTime(String time) {
    if (time == null) {
      return null;
    } else {
      return java.sql.Time.valueOf(time);
    }
  }
````
위의 코드는 속성이 다른 필드를 매핑할 때, 사용되는 코드이다.

```` bash
@Entity
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class Schedule {
  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  private int id;

  ...

  @Column(nullable = false, length = 10)
  private RegionType region;

  ...
}
````
Schedule Entity에 region은 Enum으로 정의되어 있다.

```` bash
public class ScheduleDto {

  @Data
  @Builder
  public static class Request {

    private String date;
    private String startTime;
    private String endTime;
    private String region;
    private String place;
  }

````
ScheduleDto.Request에 region은 string으로 정의되어 있다.

타입이 다른 둘을 매핑하기 위해서는 mapper.interface에 default 함수로 type casting을 해주었다. ( 이 방법이 정답은 아니고, 하나의 방안이다. )

마찬가지로, 날짜와 시간과 관련된 필드도 entity와 DTO에 정의되어 있는 타입이 다르기에 default 함수로 type casting을 해주었다.

* 객체 합치기
위의 코드를 보면, Post entity로 바꾸기 위해 dto, User, List<Schedule>, List<PostHashtag> 가 필요하다. `toEntity()` 파라미터에 필요한 객체를 다 넣어주면 mapper가 이를 Post에 넣어준다.

* 속성 무시하기
위의 코드를 보면, `@Mapping(target = "id", ignore = true)`로 id의 값을 무시할 수 있다.

* 정책
매핑 정책과 전략을 설정할 수 있다. 여러 유형이 있지만, 그 중 본 프로젝트에서는 
`unmappedTargetPolicy = ReportingPolicy.IGNORE` 만 사용한다.
Target의 필드가 매핑되지 않을 때 정책으로 IGNORE로 무시 처리하게 했다.

### 4. Use mapper in service logic

PostService.java
```` bash
@Service
@RequiredArgsConstructor
public class PostService {

  private final PostRepository postRepository;
  private final PostHashtagRepository postHashtagRepository;
  private final UserRepository userRepository;
  private final HashtagRepository hashtagRepository;
  private final ScheduleRepository scheduleRepository;
  private final ReviewRepository reviewRepository;
  private final ReservationRepository reservationRepository;
  private final HeartRepository heartRepository;

public PostDto.CreateResponse createPost(PostDto.Request request, Integer userId) {

    List<Schedule> schedules = createSchedule(request.getSchedules());

    List<PostHashtag> postHashtags = createPostHashtag(request.getHashtags());

    Optional<User> user = userRepository.findById(userId);

    Post createdPost = PostMapper.INSTANCE.toEntity(request, user.get(), schedules, postHashtags);

    Post savedPost = postRepository.save(createdPost);

    schedules.forEach(schedule -> {
      schedule.setPost(savedPost);
      scheduleRepository.save(schedule);
    });

    postHashtags.forEach(postHashtag -> {
      postHashtag.setPost(savedPost);
      postHashtagRepository.save(postHashtag);
    });

    return PostMapper.INSTANCE.toCreateResponseDto(savedPost);
  }
....
}
````

Post를 생성하기 위해서 mapper로 entity화 한 `createdPost`를 return 받고 이를 `postRepository.save(createdPost);`로 DB에 저장한다.

`save()`는 insert 쿼리만을 날리는 게 아니라, update 쿼리도 날리기 때문에 DB에 동일한 id를 갖는 post가 존재한다면 update 쿼리로 데이터를 업데이트 시킨다. 따라서 `modifyPost` 로직이 비슷하게 흘러간다.

Post 와 FK로 연결된 Schedule과 PostHashtag 는 DB에 저장된 `savedPost`를 다시 `setPost()`해주고 각각의 repository에 `save()`해주어야 FK 값이 들어간다. 이 점을 주의해야 한다.!!

[여기](https://dev-splin.github.io/spring/Spring-ModelMapper,MapStruct/) 참고.