_🥨 교재 259~265_

![image](https://user-images.githubusercontent.com/43891587/196759883-b65cd7db-fe65-45a9-bbb8-f9a1d42a95ff.png)

jwt 라이브러리를 사용해서 간편하게 토큰을 만들어보자.~ 우리는 jjwt를 사용해볼거다.
- build.gradle에 jjwt 라이브러리 추가 https://github.com/jwtk/jjwt#dependencies
  - docs: https://javadoc.io/doc/io.jsonwebtoken/jjwt-api/0.11.5/index.html

- TokenProvider : 유저정보를 받아 JWT를 생성하는 create 메서드, 토큰을 파싱해 검증하는 validateAndGetUserId 메서드를 작성

## Secret key
- HS512는 SHA-512를 사용한 HMAC-SHA 알고리즘이다. [참고](https://github.com/ueberauth/guardian/issues/152)
- HS512로 서명하기 위해서는 시크릿키가 64~128 바이트여야 한다. 그러니까 최소 64바이트(512비트)이상이어야 한다. [참고](https://www.rfc-editor.org/rfc/rfc7518#section-3.2)
- 알파벳은 1바이트니까.. 시크릿키는 최소 64글자 이상이어야 한다.

```
The JWT JWA Specification (RFC 7518, Section 3.2) states that keys used with HS512 MUST have a size >= 512 bits (the key size must be greater than or equal to the hash output size).  Consider using the io.jsonwebtoken.security.Keys class's 'secretKeyFor(SignatureAlgorithm.HS512)' method to create a key guaranteed to be secure enough for HS512.  See https://tools.ietf.org/html/rfc7518#section-3.2 for more information.
```
- OpenSSL을 사용해서 시크릿 키를 발급하면 된다. [출처](https://stackoverflow.com/questions/33960565/how-to-generate-a-hs512-secret-key-to-use-with-jwt)
```
openssl rand -base64 172 | tr -d '\n' //(172 * 6) / 8 = 129 byte
```

## 테스트

포스트맨 회원가입 테스트
![image](https://user-images.githubusercontent.com/43891587/196773823-6665f0c5-7cf6-4f51-9c0f-6f63ad42a9a5.png)

포스트맨 로그인 테스트 (토큰 발급 받음)
![image](https://user-images.githubusercontent.com/43891587/196777025-ed70c308-3efc-4104-8ce7-ff4082a72c6f.png)

발급된 토큰을 Base64로 디코딩한 결과
![image](https://user-images.githubusercontent.com/43891587/196778690-c268a94c-a050-4d62-aa47-e1e5ebbb7422.png)
