이 프로젝트를 통해 배운 개념들을 기록하는 페이지입니다. 간략히 적은 개념들은 또 다른 페이지에 기록이 되어 있기 때문입니다.

## REST API
REST는 URI를 통해 자원을 표시하고, HTTP Method를 이용해 해당 자원의 행위를 정해주며, 그 결과를 받는 것을 말한다. 
REST API를 사용하는 가장 큰 이유는 `self-descriptiveness`이다. 이것 자체만으로도 API의 사용 목적을 이해할 수 있다.

## DTO
Data Transfer Object의 약자이다. 계층 간 데이터 교환을 위해 사용하는 객체로, 로직을 갖지 않는 순수한 데이터이다. 

DTO를 사용하는 이유는 Return 타입을 entity로 할 경우, controller와 service에서 해당 로직들이 entity의 속성 값과 의존관계를 맺게 된다. 이는 유지보수나 관리 측면에서 부적합하다. entity는 한 번 변경되는 그 파장이 매우 크기 때문이다.

## TDD

## Redis
Key-Value 형태의 비정형 데이터를 저장하고 관리하기 위한 오픈 소스 기반의 비관계형 DBMS이다. 즉, in-memory 데이터 구조를 가진 저장소이다.
[여기](https://github.com/dldmsql/backend/wiki/Redis-with-EmailClient) 참고.

## Arrays

## Enum Class

## JPA

## Optional

## Session
[여기](https://github.com/dldmsql/backend/wiki/Session) 참고.
## Token

## SSL

## Oauth
Open Standard for Authorization의 약자로, 2006년 트위터와 구글이 정의한 개방형 authorization 표준이며 API 허가를 목적으로 JSON 형식으로 개발하는 것을 말한다.

## Chat
[코드](https://github.com/dldmsql/backend/wiki/Chatting)
이론적인 내용은 추후 정리할 예정