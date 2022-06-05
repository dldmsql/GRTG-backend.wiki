## What is Oauth
Open Standard for Authorization의 약자로, 2006년 트위터와 구글이 정의한 개방형 Authorization 표준이며, API 허가를 목적으로 JSON 형식으로 개발하는 것을 말한다.
> 회원에 관한 모든 동작 ( id 혹은 password 관리 등 )을 타 서비스에 의탁하는 것이다. 대표적으로 kakao, google, facebook, naver 등이 있다.

## History
1. OAuth 1.0
* RFC 5849: The Oauth 1.0 Protocol에 정의 되어있다.
* 세션 고정 공격에 취약점이 발견되어 개정판이 나왔다.
2. OAuth 1.0 Revision A
* 1.0 spec의 세션 고정 공격을 해결하기 위해 만들어졌다.
* 1.0a 개정판을 만들었는데, 2.0 인증 프레임워크가 나와 사라졌다.
3. OAuth 2.0
* RFC 6749 : The OAuth 2.0 Authorization Framework에 정의
* 혼합 공격에 취약점 발견
* 많은 패치와 확장을 거쳐서 현재 상태!
4. OAuth 2.1 ( in-progress )
* 모든 인증 코드 부여에 대해 PKCE가 필요하다는 게 중요 포인트

## The way about server structure
1. Front에서 모든 인증 과정을 수행
  - React만으로 서비스가 수행될 경우를 말한다.
2. Back에서 모든 인증 과정을 수행
  - Back에서 페이지 관리까지 수행할 경우를 말한다. 이때는 RESTful API에는 부적합하다.
3. Front-Back 혼합으로 인증 과정을 수행

## Front-Back 방식의 흐름
1. User가 social Login을 시도한다.
2. Front에서 GET요청을 보낸다.
3. Back에서해당 요청이 오면, "oauth/" 부분에서 URI 캐치를 하여 이용 서비스에게로 redirect한다.
```` bash
https://kauth.kakao.com/oauth/authorize
?client_id=  
    ${kakao.clientID}    //1
	  &redirect_uri=${kakao에 등록한 redirectUri} // 2
	  &response_type=code //3
````
  1. kakao oauth2 서비스에 등록한 client ID이다.
  2. 사용자가 인증을 성공했을 때, 카카오 서비스의 authorization code를 전달해주어야 하기 때문에 Back의 URI를 입력한다. 이때, 카카오 서비스는 등록된 redirect URI와 쿼리 파라미터로 넘어온 redirect URI를 비교하고 두 값이 맞으면 해당 URI로 authorization code를 넘겨준다. 
  3. authorization code type이다.

4. 해당 URL로 요청을 하면, 사용자의 브라우저에는 카카오 로그인 창이 보여진다.
5. 사용자가 로그인을 성공한다.
6. 카카오 서버에서 입력해둔 redirect URI로 code를 담아서 보내준다.
7. Back 서버는 해당 URI로 authorization coe를 받는다.
8. Back 서버는 authorization code를 request에 담아서 Token을 요청하는 URI로 access_token을 요청한다.
`https://kauth.kakao.com/oauth/token`
9. Back 서버는 access_token을 이용하여 카카오 resource 서버에 회원 정보를 요청한다.
10. access_token이 올바르다면, 카카오 resource 서버는 Back 서버에게 사용자 정보를 넘겨준다.
11. Back 서버는 사용자 정보를 받고, JWT ( access_token, refresh_token )을 생성한다. 
    이때, 해당 정보로 DB에 조회했을 때, 없다면 최초 로그인이다.
12. Back 서버는 해당 토큰을 Request에 포함하여 Front로 redirect한다. 이때, URI는 2번 URI이다.

> Redirect가 2번이다.
 1. 카카오 서버 -> Back 서버로 authorization code를 주기 위한 redirect URI
 2. 사용자의 정보를 조회하고 Front로 다시 요청하라고 하기 위한 redirect URI

[여기](https://velog.io/@jkijki12/Spring-Boot-OAuth2-JWT-%EC%A0%81%EC%9A%A9%ED%95%B4%EB%B3%B4%EB%A6%AC%EA%B8%B0) 참고.