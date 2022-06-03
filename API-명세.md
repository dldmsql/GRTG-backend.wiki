## Back-end API 명세서

### USER
|Resource|Endpoint|Description|Method|
|------|---|---|---|
|user|/user/password|사용자 비밀번호 변경|PATCH|
|user|/user/profile|사용자 프로필 조회|GET|
|user|/user/profile|사용자 프로필 변경|PATCH|

### AUTH
|Resource|Endpoint|Description|Method|
|------|---|---|---|
|auth|/auth/login|일반 사용자 로그인|POST|
|auth|/auth/register|일반 사용자 회원가입|POST|
|auth|/auth/withdrawal|사용자 탈퇴|POST|
|auth|/auth/email/send|이메일 인증 생성|DELETE|
|auth|/auth/email/check|이메일 인증 확인|POST|
|auth|/oauth/{type}?code|간편 사용자 가입|POST|

### HASHTAG
|Resource|Endpoint|Description|Method|
|------|---|---|---|
|hashtag|/hashtag/|해시태그 조회|GET|
|hashtag|/hashtag/search?keyword|해시태그 검색|GET|

### POST
|Resource|Endpoint|Description|Method|
|------|---|---|---|
|post|/post/search?search=&page=&region=|포스트 검색|GET|
|post|/post/writer|내가 작성한 포스트 조회|GET|
|post|/post/{post-id}|특정 포스트 정보 조회|POST|
|post|/post/{post-id}/haashtags|특정 포스트 해시태그 정보 조회|GET|
|post|/post/{post-id}/schedules|특정 포스트 스케쥴 정보 조회|GET|
|post|/post/{post-id}/reviews|특정 포스트 스케쥴 정보 조회|GET|
|post|/post/|포스트 생성|POST|
|post|/post/{post-id}|특정 포스트 수정|PUT|
|post|/post/withdrawal|특정 포스트 삭제|DELETE|
|post|/post/email/send|찜 추가 및 삭제|GET|

### S3
|Resource|Endpoint|Description|Method|
|------|---|---|---|
|s3|/s3/image|이미지 추가|POST|
|s3|/s3/image|이미지 삭제|DELETE|

### RESERVATION
|Resource|Endpoint|Description|Method|
|------|---|---|---|
|reservation|/reservation?isHost=true|내가 주최자인 예약 조회|GET|
|reservation|/reservation?isHost=false|내가 참가자인 예약 조회|GET|
|reservation|/reservation/{reservation-id}|특정 예약 정보 조회|GET|
|reservation|/reservation|예약 생성|POST|
|reservation|/reservation/{reservation-id}|특정 예약 취소|PATCH|
|reservation|/reservation/{reservation-id}|특정 예약 삭제|DELETE|
|reservation|/reservation/sms/send|문자 전송|POST|
|reservation|/reservation/sms/check|문자 인증|POST|

### REVIEW
|Resource|Endpoint|Description|Method|
|------|---|---|---|
|review|/review|리뷰 생성|POST|
|review|/review/{review-id}||리뷰 수정|PUT|
|review|/review/{review-id}|리뷰 삭제|DELETE|