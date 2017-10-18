* 스프링은 web application 구동시 url에 대해 매핑된 컨트롤러들을 관리하고 있다.

1. 클라이언트로부터 http요청이 들어옴
2. 해당 요청 url을 처리할 컨트롤러의 메소드의 매개 변수를 확인하여 오브젝트를 생성하거나 세션에서 오브젝트를 가져온다.
3. 오브젝트에 http요청 파라미터의 값을 매핑
4. 매핑하는 파라미터의 값을 검증한다.
5. 매핑된 오브젝트들은 ModelAndView객체에 담겨 컨트롤러로 전달된다.

![](https://github.com/rtef23/study-wiki/blob/master/spring-request-to-controller/%ED%86%A0%EB%B9%84-vol2-page581.jpg)
-참고 토비의 스프링 vol2 591page
