## ✔️ Settings
* JUnit 5
* MockMVC

## 🏗️ Project structure on a controller-by controller
![image](https://user-images.githubusercontent.com/61505572/170609787-e52121fe-e887-4d48-9271-f59e3e958c1b.png)

Perform unit tests on the controller.

## 🚀 How to start
### 1. Define common features as interfaces for documentation
ApiDocumentUtils.java
```` bash
public interface ApiDocumentUtils {

  static OperationRequestPreprocessor getDocumentRequest() {
    return preprocessRequest(modifyUris().scheme("https").host("docs.api.com").removePort(),
        prettyPrint());
  }

  static OperationResponsePreprocessor getDocumentResponse() {
    return preprocessResponse(prettyPrint());
  }

}

````

`getDocumentRequest`는 문서화에서 request에 대해 공통으로 적용되는 것을 정의한 함수이다.
`getDocumentResponse`는 문서화에서 response에 대해 공통으로 적용되는 것을 정의한 함수이다.

### 2. create Test class about each Controller and set the default settings
PostController.java
```` bash
 @ExtendWith({RestDocumentationExtension.class, SpringExtension.class})
@WebMvcTest(PostController.class)
public class PostDocumentationTests {

  @Autowired
  private MockMvc mockMvc;
  @MockBean
  private PostService postService;
  @MockBean
  private UserInterceptor userInterceptor;
  @MockBean
  private JwtProvider jwtProvider;
  @MockBean
  private PasswordEncoder passwordEncoder;
  @Autowired
  private ObjectMapper objectMapper;
  @MockBean
  private Session session;
  @MockBean
  private Authentication authentication;
  @MockBean
  private SecurityContext securityContext;

@BeforeEach
  void setUp(WebApplicationContext webApplicationContext,
      RestDocumentationContextProvider restDocumentation) {
    mockMvc = MockMvcBuilders.webAppContextSetup(webApplicationContext).apply(
        documentationConfiguration(restDocumentation).operationPreprocessors()
            .withRequestDefaults(prettyPrint()).withResponseDefaults(prettyPrint())).build();

  }

...
}
````

`@ExtendWith`는 주석이 달린 테스트 클래스, 테스트 인터페이스, 테스트 방법, 파라미터 또는 필드에 대한 확장을 등록하는 데 사용되는 반복 가능한 주석이다.
`@ExtendWith` 필드는 정적 또는 비정적일 수 있다.
`@WebMVCTest`는 스프링 MVC 구성 요소에만 초점을 맞춘 스프링 MVC 테스트에 사용할 수 있는 주석이다.
이 주석을 사용하면 전체 자동 구성이 비활성화되고 대신 MVC 테스트와 관련된 구성만 적용된다(예: @Controller, @ControllerAdvice, @JsonComponent, Converter/GenericConverter, Filter, WebMvcConfigurer 및 HandlerMethodArgumentationResolver Bean은 @Component, Service 또는 @Repos Bean은 적용되지 않음).

`MockMvc `는 실제 객체와 비슷하지만 테스트에 필요한 기능만 가지는 가짜 객체를 만들어서 애플리케이션 서버에 배포하지 않고도 스프링 MVC 동작을 재현할 수 있는 클래스이다. [여기](https://shinsunyoung.tistory.com/52) 참고.
`@MockBean` 은 스프링 컨텍스트에 mock 객체를 등록하게 되고 스프링 컨텍스트에 의해 @Autowired가 동작할 때 등록된 mock객체를 사용할 수 있도록 동작한다. [여기](https://cobbybb.tistory.com/16) 참고.

테스트할 controller에서 사용하는 서비스 클래스 ( 예 : `PostService` )를 MockBean으로 정의한다.
그 외의 field들은 인증과 세션을 위해 MockBean으로 정의하였다. ( 작성하지 않을 경우, 에러 발생 )

`@BeforeEach` setUp() 에서 mock 객체 초기화 및 문서화를 위한 기본 세팅을 한다.

### 3. Let's test the API
```` bash
  @Test
  @DisplayName("포스트 생성")
  public void createPost() throws Exception {
    // given
    schedules.add(schedulesRequest);
    final PostDto.Request request =
        PostDto.Request.builder()
            .imageUrl("이미지 주소")
            .content("포스트에 들어가는 내용입니다.")
            .title("포스트 제목이랍니다.")
            .creditType(CreditType.DIRECT)
            .schedules(schedules)
            .hashtags(hashtags)
            .build();

    when(securityContext.getAuthentication()).thenReturn(authentication);
    SecurityContextHolder.setContext(securityContext);
    when(SecurityContextHolder.getContext().getAuthentication().getPrincipal()).thenReturn(session);

    given(postService.createPost(request, session.getId())).willReturn(createResponse);

    String json = objectMapper.writeValueAsString(request);

    // when
    ResultActions resultActions = mockMvc.perform(
        RestDocumentationRequestBuilders.post("/post")
            .characterEncoding("utf-8")
            .content(json)
            .contentType(MediaType.APPLICATION_JSON)
            .accept(MediaType.APPLICATION_JSON)
    );

    resultActions.andExpect(status().isOk())
        .andDo(print())
        .andDo(
            document("post-create", getDocumentRequest(), getDocumentResponse(),
                requestFields(
                    fieldWithPath("title").description("포스트 제목"),
                    fieldWithPath("content").description("포스트 내용"),
                    fieldWithPath("imageUrl").description("포스트 이미지 url"),
                    fieldWithPath("hashtags[]").description("해시태그 이름"),
                    fieldWithPath("creditType").description("결제 방식"),
                    fieldWithPath("schedules.[].date").description("약속 일자"),
                    fieldWithPath("schedules.[].startTime").description("약속 시작 시간"),
                    fieldWithPath("schedules.[].endTime").description("약속 종료 시간"),
                    fieldWithPath("schedules.[].region").description("약속 지역"),
                    fieldWithPath("schedules.[].place").description("약속 장소")
                ),
                responseFields(
                    fieldWithPath("status").description("결과 코드"),
                    fieldWithPath("message").description("응답 메세지"),
                    fieldWithPath("data.postId").description("포스트 ID")
                ))
        );

  }
````

`@Test` 어노테이션으로 테스트할 함수임을 명시한다.
`@DisplayName` 어노테이션으로 테스트할 함수의 이름을 직접 작성한다.

```` bash
// given
   테스트를 하기 이전 행위
// when
   테스트가 이루어질 때 행위
// then
   테스트 이후 행위

````
위의 구조로 테스트 코드를 작성한다.

PostController.java
```` bash
@RestController
@RequestMapping("/post")
@RequiredArgsConstructor
public class PostController {

@PostMapping
  public ResponseEntity<BasicResponse> createPost(@RequestBody PostDto.Request request) {
    Session session = (Session) SecurityContextHolder.getContext().getAuthentication()
        .getPrincipal();

    PostDto.CreateResponse createdPost = postService.createPost(request, session.getId());
    return ResponseEntity.ok(
        BasicResponse.builder().message("create post success").data(createdPost).build());
  }
   ...
}
````

PostController의 코드 중 일부이다.
"/post" URI에 POST 요청이 들어오면, `createPost` 함수가 호출된다.
이때, Request DTO가 존재하고 Response DTO가 존재한다. 
따라서 테스트 코드에서도 이를 미리 정의해줘야 한다.

그리고, 위에 코드를 보면 Session에서 User의 ID를 가져온다. 테스트 코드에서도 동일한 작업을 해줘야 한다. 

```` bash
when(securityContext.getAuthentication()).thenReturn(authentication);
    SecurityContextHolder.setContext(securityContext);
    when(SecurityContextHolder.getContext().getAuthentication().getPrincipal()).thenReturn(session);

````
이 부분이 세션을 위해 테스트 코드에서 처리한 작업이다.

`given(postService.createPost(request, session.getId())).willReturn(createResponse);` 테스트 코드에서 미리 정의한 request와 response를 given()과 willReturn()에 각각 넣어준다.
Controller와 동일하게 정의된 객체가 아니라면, 오류가 발생한다.

`ResultActions` 객체는 mockMVC 객체로 테스트 한 결과를 받는다.
`mockMVC.performm()`에서 URI ( '/post' )와 Http Method ( 'post' )를 정의하고, 인코딩 방식, request body, request와 response 각각의 전송 형식을 지정한다.

그 후, `andExpect`로 테스트 결과가 올바른 지 확인하는 작업을 한다. 본 프로젝트에서는 `status().isOk()`로 결과가 올바른 지 확인한다.
이어서 `andDo()`에서 `document("identifier", getDocumentRequest(), getDocumentResponse(),
Request 사용자 정의, Response 사용자 정의)`로 문서화 작업을 한다.

identifier는 추후 api.adoc 파일에서 시각화할 때, 사용할 식별자를 지정하는 거다.
아래 사진을 보면, 
![image](https://user-images.githubusercontent.com/61505572/170613085-e1ccd064-8a04-4072-841b-86e4f4b1046b.png)

테스트 코드를 `run` 하면, [build] > [generated-snippets] > [post-create] 폴더가 생성된다.
이 폴더명이 identifier이다.

![image](https://user-images.githubusercontent.com/61505572/170613199-3fbf7cbf-5a78-4fcb-a5b4-f1333f925912.png)

[src] > [docs] > [asciidoc] > api.adoc 파일을 열면, 

```` bash
= Grooteogi API
:toc: left
:sectnums:
:toclevels: 2
:source-highlighter: highlightjs

...

=== Create Post

==== Request
include::{snippets}/post-create/http-request.adoc[]

===== Request Fields
include::{snippets}/post-create/request-fields.adoc[]

==== Response
include::{snippets}/post-create/http-response.adoc[]

==== Response Fields
include::{snippets}/post-create/response-fields.adoc[]

...
````
위의 코드와 같이 문서를 커스터마이징화 할 수 있다.
`generated-snippets`에서 생성된 폴더 아래 `.adoc` 파일을 필요에 따라 `include`하면 된다.
아래와 같이 문서로 보여진다.
![image](https://user-images.githubusercontent.com/61505572/170613526-e4962dd2-3266-4c6d-b2db-00ad62cf0543.png)

다시 돌아가서, `document("identifier", getDocumentRequest(), getDocumentResponse(),
Request 사용자 정의, Response 사용자 정의)`에서 getDocumentRequest(), getDocumentResponse()는 ApiDocumentUtils에서 미리 정의한 함수이다.

Request 사용자 정의는 Request가 있을 경우에 작성한다.
1. pathVariable
```` bash
  ResultActions resultActions = mockMvc.perform(
        RestDocumentationRequestBuilders.put("/post/{postId}", postId)
            .characterEncoding("utf-8")
            .content(json)
            .contentType(MediaType.APPLICATION_JSON)
            .accept(MediaType.APPLICATION_JSON)
    );

    resultActions.andExpect(status().isOk())
        .andDo(print())
        .andDo(
            document("post-modify", getDocumentRequest(), getDocumentResponse(),
                pathParameters(
                    parameterWithName("postId").description("포스트 ID")
                ),
                requestFields(
              ....
              )));
````
pathVariable인 `postId`를 pathParameters()안에 `parameterWithName("postId").description("포스트 ID")` 를 넣어주면 된다.

2. Params

```` bahs
ResultActions resultActions = mockMvc.perform(
        RestDocumentationRequestBuilders
            .get("/post/search?keyword=포&page=1&filter=LATEST&region=강서구")
        );
    resultActions.andExpect(status().isOk())
        .andDo(print())
        .andDo(
            document("post-search", getDocumentRequest(), getDocumentResponse(),
                requestParameters(
                    parameterWithName("keyword").description("검색어"),
                    parameterWithName("page").description("페이지 번호"),
                    parameterWithName("filter").description("검색 조건"),
                    parameterWithName("region").description("지역 조건")
                ),
                responseFields(
                ....
                ))
        );
````
params가 있다면, requestParameters() 안에 각각의 param을 지정해주면 된다.


Response사용자 정의는 Response가 있을 경우에 작성한다. 본 프로젝트에서는 반드시 Response를 보내기 때문에 모든 테스트 코드에서 이를 사용한다.

```` bash
 resultActions.andExpect(status().isOk())
        .andDo(print())
        .andDo(
            document("post-create", getDocumentRequest(), getDocumentResponse(),
                requestFields(
                    fieldWithPath("title").description("포스트 제목"),
                    fieldWithPath("content").description("포스트 내용"),
                    fieldWithPath("imageUrl").description("포스트 이미지 url"),
                    fieldWithPath("hashtags[]").description("해시태그 이름"),
                    fieldWithPath("creditType").description("결제 방식"),
                    fieldWithPath("schedules.[].date").description("약속 일자"),
                    fieldWithPath("schedules.[].startTime").description("약속 시작 시간"),
                    fieldWithPath("schedules.[].endTime").description("약속 종료 시간"),
                    fieldWithPath("schedules.[].region").description("약속 지역"),
                    fieldWithPath("schedules.[].place").description("약속 장소")
                ),
                responseFields(
                    fieldWithPath("status").description("결과 코드"),
                    fieldWithPath("message").description("응답 메세지"),
                    fieldWithPath("data.postId").description("포스트 ID")
                ))
        );

````
resonseFields() 안에 각각의 DTO에 정의된 field를 작성하면 된다.
만약 Array라면 `[]` 기호를 붙여주면 된다.