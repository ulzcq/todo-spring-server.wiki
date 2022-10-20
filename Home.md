## 목표
- 프론트엔드 서버와 백엔드 서버가 분리된 아키텍처에서, 브라우저는 백엔드의 REST API를 이용해 HTTP 요청을 보낸다. 
- 실제 프로덕션에서 애플리케이션을 운영하기 위해 필요한 기술과 애플리케이션을 스케일링하기 위한 몇 가지 기술 구현 (로드 밸런서, 오토 스케일링 그룹, 도메인 등록 및 HTTPS 설정)
- jwt와 oath2 학습

## 새로 알게 된 것
- [REST API 인증기법](https://github.com/ulzcq/todo-rest-api/wiki/REST-API-%EC%9D%B8%EC%A6%9D-%EA%B8%B0%EB%B2%95)
- [JWT 생성 및 반환 구현](https://github.com/ulzcq/todo-rest-api/wiki/JWT-%EC%83%9D%EC%84%B1-%EB%B0%8F-%EB%B0%98%ED%99%98-%EA%B5%AC%ED%98%84)
- [스프링 시큐리티와 서블릿 필터](https://github.com/ulzcq/todo-spring-server/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0%EC%99%80-%EC%84%9C%EB%B8%94%EB%A6%BF-%ED%95%84%ED%84%B0)
- [JWT를 이용한 인증 구현](https://github.com/ulzcq/todo-rest-api/wiki/JWT%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%9D%B8%EC%A6%9D-%EA%B5%AC%ED%98%84)

- CLI는 운영체제 의존성이 낮다. (데스크톱 애플리케이션의 GUI는 보통 운영체제마다 다르다)
- 우리가 만들 FE 애플리케이션은 FE 클라이언트(React.js 애플리케이션)를 반환하는 역할만을 맡는 서버가 있다. 이런 방식으로 FE,BE를 분리할 수 있다.
- REST API를 구현하고 FE를 분리하는 것은 이후 마이크로서비스아키텍처(msa)로 서비스를 확장하는 데 용이하다.
- 서버 app은 보통 http 응답바디에 요청 처리결과를 보낸다(html 등)
- JSON(JavaScript Object Notation) : 오브젝트를 표현하기 위한 문자열. 이름은 왜? 자바스크립트랑 오브젝트 생성 형식이 같아서.
- 서비스에서 컨트롤러로 exception을 날릴 때 DB 내부 로직을 캡슐화 하기 위해 e를 리턴하지 않고 새 exception 오브젝트를 리턴 (이유를 몰랐는데 이거였군..!)
- 서비스의 데이터 수정/삭제 메서드에서 핵심로직 실행 후, 새로 데이터 조회 메서드를 호출과 동시에 반환하면 자동으로 리스트가 갱신됨!


## 의문점
- 교재 코드에서는 service 레이어의 파라미터로 entity를 받음. 즉 controller가 entity를 사용함. 대신에 final 을 붙여서 전달함으로써 변경안되게 신경쓴 것 같음.

### TO-DO
- 프론트엔드 서비스 개발 182~215
- 서비스 통합 216~235
- 인증 백엔드 통합 237~292
- 인증 프론트엔드 통합
- 프로덕션 배포
- OAuth 2.0와 소셜 로그인 개발