_🥨 교재 259~265_

![image](https://user-images.githubusercontent.com/43891587/196759883-b65cd7db-fe65-45a9-bbb8-f9a1d42a95ff.png)

jwt 라이브러리를 사용해서 간편하게 토큰을 만들어보자.~ 우리는 jjwt를 사용해볼거다.
- build.gradle에 jjwt 라이브러리 추가 https://github.com/jwtk/jjwt#dependencies
  - docs: https://javadoc.io/doc/io.jsonwebtoken/jjwt-api/0.11.5/index.html

- TokenProvider : 유저정보를 받아 JWT를 생성하는 create 메서드, 토큰을 파싱해 검증하는 validateAndGetUserId 메서드를 작성

## Secret key

JWT에서 사용하는 12개의 기본 서명 알고리즘이 있다. 대칭 알고리즘 3개와 비대칭 알고리즘 9개.

**대칭 알고리즘: 1개의 secret key를 공유하는 알고리즘**

 - `HS256`: HMAC using SHA-256, 적어도 32 bytes 이상의 secret key 사용
 - `HS384`: HMAC using SHA-384, 적어도 48 bytes 이상의 secret key 사용
 - `HS512`: HMAC using SHA-512, 적어도 64 bytes 이상의 secret key 사용

이름 뒤에 붙은 숫자는 key의 bit수를 의미하며 그 bit수만큼의 digest(해시함수의 결과데이터)가 생성된다.
HS512의 경우 적어도 512bit(64bytes) 이상의 secret key를 사용해야 한다는 뜻이다.

**비대칭 알고리즘: 비밀키/공개키 2개를 사용하는 알고리즘**
 - `ES256`: ECDSA using P-256 and SHA-256
 - `ES384`: ECDSA using P-384 and SHA-384
 - `ES512`: ECDSA using P-521 and SHA-512
 - `RS256`: RSASSA-PKCS-v1_5 using SHA-256
 - `RS384`: RSASSA-PKCS-v1_5 using SHA-384
 - `RS512`: RSASSA-PKCS-v1_5 using SHA-512
 - `PS256`: RSASSA-PSS using SHA-256 and MGF1 with SHA-256
 - `PS384`: RSASSA-PSS using SHA-384 and MGF1 with SHA-384
 - `PS512`: RSASSA-PSS using SHA-512 and MGF1 with SHA-512

```
What's really important about these algorithms - other than their security properties - is that the JWT specification [RFC 7518, Sections 3.2 through 3.5](https://tools.ietf.org/html/rfc7518#section-3) requires (mandates) that you MUST use keys that are sufficiently strong for a chosen algorithm.

알고리즘 유형 HS256, HS384, HS512의 경우 참조된 암호 오브젝트는 공유되는 비밀 키여야 한다.
알고리즘 유형 RS256, RS384, RS512, ES256, ES384, ES512의 경우 참조된 암호 오브젝트는 암호 키(개인 키)여야 한다.
```

[출처: jwwt docs](https://github.com/jwtk/jjwt#signature-algorithms-keys)


테스트 하다 에러 창을 보니 HS512가 자동으로 적용되는 것을 알 수 있었다.

- HS512는 SHA-512를 사용한 HMAC-SHA 알고리즘이다. [참고](https://github.com/ueberauth/guardian/issues/152)
- HS512로 서명하기 위해서는 시크릿키가 64바이트(512비트)~128 바이트 여야 한다. [참고](https://www.rfc-editor.org/rfc/rfc7518#section-3.2)
- 알파벳은 1바이트니 시크릿키는 최소 64글자 이상이어야 한다.

```
The JWT JWA Specification (RFC 7518, Section 3.2) states that keys used with HS512 MUST have a size >= 512 bits (the key size must be greater than or equal to the hash output size).  Consider using the io.jsonwebtoken.security.Keys class's 'secretKeyFor(SignatureAlgorithm.HS512)' method to create a key guaranteed to be secure enough for HS512.  See https://tools.ietf.org/html/rfc7518#section-3.2 for more information.
```
- OpenSSL을 사용해서 시크릿 키를 발급하면 된다. [출처](https://stackoverflow.com/questions/33960565/how-to-generate-a-hs512-secret-key-to-use-with-jwt)
```
openssl rand -base64 120 | tr -d '\n' //(120 * 6) / 8 = 90 byte
```

## 테스트

포스트맨 회원가입 테스트
![image](https://user-images.githubusercontent.com/43891587/196773823-6665f0c5-7cf6-4f51-9c0f-6f63ad42a9a5.png)

포스트맨 로그인 테스트 (토큰 발급 받음)
![image](https://user-images.githubusercontent.com/43891587/196777025-ed70c308-3efc-4104-8ce7-ff4082a72c6f.png)

발급된 토큰을 Base64로 디코딩한 결과
![image](https://user-images.githubusercontent.com/43891587/196778690-c268a94c-a050-4d62-aa47-e1e5ebbb7422.png)
