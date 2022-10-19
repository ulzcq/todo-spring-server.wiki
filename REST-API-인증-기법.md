_🥨 교재 239~247_

## Basic 인증
- 로그인을 제외하면 특별히 상태를 유지해야 할 이유가 없다 → 그래서 REST 아키텍처를 사용
- 상태가 없는 웹 애플리케이션에서 인증을 구현하는 가장 간단한 방법은? 모든 HTTP 요청에 id,pw를 같이 보내는 것. 이것이 Basic 인증
- id, pw를 콜론으로 이어붙인 후 Base 64로 인코딩한 문자열을 함께 보내면, 서버는 디코딩해서 유저 정보와 비교
```
Authorization: Basic avGSKgsdngLVCmCSDGLcmslkdsnlfDF===
```
![image](https://user-images.githubusercontent.com/43891587/196620211-fcc75306-58e3-4329-aacf-675d30bc9bfb.png)

**단점**
- HTTP와 사용하기에는 취약하다. 요청을 가로채 디코딩하기만 하면(MITM) id, pw를 알아낼 수 있다
- 모든 요청이 일종의 로그인이므로 로그아웃이 불가능 (모든 디바이스에서 로그아웃 등의 기능 제공 불가)
- 서비스가 커지면 종국에 마이크로서비스로 쪼개지면서 인증 서버 & 인증 DB에 과부하가 걸리게 된다.
  - 엮여진 서비스가 2개라면(서비스 1이 서비스 2 사용) 한 요청을 처리하는 데 인증을 2번 하게 된다. (이렇게 안하면 보안에 취약하다)
  - 1초에 10만 개의 요청 처리 시 100만번 인증이 필요한 꼴
- 인증 서버가 단일 장애점(전체 시스템을 가동불가하게 만드는 시스템의 부분)이 된다.
![image](https://user-images.githubusercontent.com/43891587/196620859-ece74aa0-fd45-4d77-af5c-66e820e125c5.png)


## 토큰 기반 인증
- 토큰 : 사용자를 구별할 수 있는 문자열로, 최초 로그인 시 서버가 토큰을 만들어 반환하면 클라이언트는 이후 요청 시 토큰을 계속 넘겨 인증
- id, pw를 매번 전송해야 할 필요가 없고, 유효기간을 정할 수 있고 이므이 로그아웃도 가능해 더 안전하다
- 그러나 Basic 인증에서 마주한 스케일 문제는 해결할 수 없다
```
Authorization: Bearer eyJzdWIiOiJBY2Nlc3NUb2tlbiIsImV4cCI6MTY2NTgwODk4MywidXNlcm5hbWUiOiJzb25nIn0
```
![image](https://user-images.githubusercontent.com/43891587/196629298-42675ae1-c097-48a5-979d-aa35bbe3b232.png)


## Solution: JSON 웹 토큰 (JWT)
**서버에 의해 전자 서명된 토큰**을 이용하면 인증으로 인한 스케일 문제를 해결할 수 있다. 그 중 하나가 JWT이다.  

JWT는 {header}.{payload}.{signature}로 구성돼 있다.

- **header**: alg(알고리즘), typ(token type)
- **payload**: 클레임을 포함, iss(issuer 발행주체), iat(issued at 발행시점), exp(expiration 만료시점)
    - 등록된 클레임(필수X, 권장O) : sub(Subject, 토큰 주인), name 등
    - 개인 클레임 : 유저 아이디 등을 넣음
- **signature**: 토큰을 발행한 주체 Issuer가 발행한 전자 서명. 토큰의 유효성 검사에 사용된다.
  - header와 payload를 secret key를 이용해 해시함수로 암호화한 결과값이다.
  - secret key란 서버만 알고있는 문자열이다.

전자 서명의 결과로 나온 값을 {header}.{payload}.{signature}로 이어붙이고, Base64로 인코딩 후 반환한다.
- 이 과정을 자동으로 해주는 라이브러리가 있다.
- maven central 에서 jwt 검색 후 의존성 주입
- application.yml setting

![image](https://user-images.githubusercontent.com/43891587/196633226-4b624d09-e3b9-4199-93a1-438752a763e0.png)

- 토큰과 리소스 접근 욫어이 오면, 토큰을 Base 64로 디코딩한다.
- 디코딩해서 얻은 JSON을 {header}.{payload}.{signature}로 나눈다.
- {header}.{payload}와 secret key로 전자서명을 만든 후 {signature}부분과 비교해 유효성을 검사한다.
  - header나 payload가 변경되지 않음(무결성)을 입증한다.
- 토큰 탈취를 대비해 반드시 HTTPS를 통해 통신해야한다.

> HMAC(시크릿키를 포함한), SHA256 (해쉬), 둘을 합친게 HS256
