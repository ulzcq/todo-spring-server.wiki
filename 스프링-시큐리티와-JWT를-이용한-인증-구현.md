_🥨 교재 265~_

![image](https://user-images.githubusercontent.com/43891587/196780786-08ef6d9e-5a1c-4cd2-9e3f-cecf07b63141.png)

토큰 인증을 위해 컨트롤러 메서드 첫 부분마다 인증 코드를 작성해야 하는데, 이 문제는 스프링 시큐리티의 서블릿 필터를 사용해 해결한다.

![image](https://user-images.githubusercontent.com/43891587/196900682-00cc0a46-4228-4bfa-a8ae-f7f8a679a57a.png)

- 스프링 시큐리티 프로젝트를 추가하면 FilterChainProxy라는 필터를 서블릿 필터에 끼워 넣어준다.
- FilterChainProxy 안에서는 내부적으로 스프링이 관리하는 스프링 빈 필터를 실행시킨다.