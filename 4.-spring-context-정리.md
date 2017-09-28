> ### web.xml(환경파일; 배포서술자)

>>특징

1. 모든 Web Application은 반드시 하나의 web.xml을 가져야 한다.
2. web.xml파일의 설정들은 Web Application 시작시 메모리에 로딩된다.
3. J2EE 웹 어플리케이션의 기본이 되는 설정 파일

>>>J2EE?
* Java Platform, Enterprise Edition; Java EE의 약어로서 자바를 이용한 서버측 개발을 위한 플랫폼.
* Java EE 플랫폼은 PC에서 동작하는 표준 플랫폼인 Java SE에 부가하여, 웹 어플리케이션 서버에서 동작하는 장애 복구 및 분산 멀티티어를 제공하는 자바 SW의 기능을 추가한 서버를 위한 플랫폼.
* Java EE 스펙에 따라 제품으로 구현한 것을 웹 어플리케이션 서버 또는 WAS라 불린다.

>>작성되는 내용
1. ServletContext의 파라미터
2. Session의 유효시간 설정
3. Servlet/JSP에 대한 정의
4. Servlet/JSP 매핑
5. Mime Type 매핑
6. Welcome File List ; 환영 페이지
7. Error Pages 처리
8. 리스터/필터 설정
9. 보안

> ### ApplicationContext(=Root Web Application Context) ;편의상 RootContext라 지칭
> vs 
> ### WebApplicationContext(=Servlet Web Application Context) ;편의상 ServletContext라 지칭

1. 스프링은 web.xml에 정의된(java config의 경우 AbstractAnnotationConfigDispatcherServletInitializer를 상속받은 클래스) RootContext와 ServletContext를 생성한다.

![](https://github.com/rtef23/study-wiki/blob/master/spring-context/context%20%EA%B4%80%EA%B3%84.PNG)

>> RootContext

1. 해당 웹 프로젝트에서 사용하는 Bean들 또는 기타 설정들을 관리하는 컨텍스트
2. ContextLoaderListener에 의해 생성되는 Context

>> ServletContext

1. 요청(Request)마다 URL로 매핑되어있는 DispatcherServlet이 사용하는 Bean들 또는 기타 설정들을 관리하는 컨텍스트
2. 해당 Context에는 RootContext에 선언되어 있는 bean들을 상속받아 사용할 수 있으며 타 ServletContext와 빈은 공유되지 않는다.
3. DispatcherServlet에 의해 생성되는 Context

>>> 그렇다면 모든 빈들을 RootContext에 등록하여 사용하면 되지 않을까?

가능하지만 추후 타 ServletContext가 붙는 것을 고려하거나 빈을 용도에 맞게 사용하는 것이 더 좋을 것 같다.

![](https://github.com/rtef23/study-wiki/blob/master/spring-context/single-root-context.PNG)

[모든 빈들을 RootContext에 등록하여 사용하는 예시]

![](https://github.com/rtef23/study-wiki/blob/master/spring-context/typical-context-hierarchy.PNG)

[일반적으로 ServletContext와 RootContext에 등록하는 빈들을 나누어둔 예시]


>>> Config vs Context

* Config : 정적인 환경설정, 컴파일 시기에 환경설정을 로드한다.

* Context : 동적인 환경설정, 런타임 시기에 환경설정을 로드한다.

>>>> 흐름

* 컴파일 => config 로드 => 런타임 => config가 context로 변환됨


####################################################################################################


* 참조 

1. [J2EE wiki](https://ko.wikipedia.org/wiki/%EC%9E%90%EB%B0%94_%ED%94%8C%EB%9E%AB%ED%8F%BC,_%EC%97%94%ED%84%B0%ED%94%84%EB%9D%BC%EC%9D%B4%EC%A6%88_%EC%97%90%EB%94%94%EC%85%98)

2. [Java EE vs Java SE](http://java.ihoney.pe.kr/81)

3. [Spring - context](https://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html#mvc-servlet)
