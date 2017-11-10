> ### Java Config에서 Filter와 Interceptor(Spring) 등록하는 방법
>
> 1. Filter 등록하는 방법
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/filter%20%EB%93%B1%EB%A1%9D.PNG)
> Filter는 원래 web.xml에 등록하여 사용하는 것이 맞지만 Java Config에서는 web.xml 없이 설정할 수 있습니다.<br>
> 이 때, web.xml의 역할을 하는 클래스로 AbstractAnnotationConfigDispatcherServletInitializer 클래스를 상속받은 <br>클래스를
> 설정으로 등록하면 프로젝트 내에 web.xml 없이도 웹 프로젝트를 구축하실 수 있습니다.<br>(단, 이 때는 maven 에서 별도의 설정을 해주셔야 합니다.)
> 이 때, 스프링은 개발자가 등록한 Filter들을 가상의 FilterChain(CompositeFilter.VirtualFilterChain)에 보관?하게 됩니다.
>
>> Filter는 javax.servlet.Filter의 인터페이스를 상속받아 구현하여 doFilter 메소드를 오버라이드하여<br>
>> 처리할 동작을 구현하면 됩니다.
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/filter%20doFilter%ED%98%B8%EC%B6%9C%20%EB%B6%80%EB%B6%84.PNG)<br>
>> #Filter의 doFilter를 구현한 부분
>
>2. Interceptor 등록하는 방법
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/interceptor%EB%93%B1%EB%A1%9D.PNG)
> Interceptor는 Servlet Context의 역할을 하는 WebMvcConfigurerAdapter 클래스를 상속받는 클래스를 구현하여<br>
> 해당 클래스 내부에 등록해주시면 됩니다.
>
>> Interceptor는 org.springframework.web.servlet.handler.HandlerInterceptorAdapter 추상클래스 또는<br>
>> org.springframework.web.servlet.HandlerInterceptor 인터페이스를 구현하면 됩니다.<br> 
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/Interceptor%20pre%20-%20post%20handle.PNG)<br>
>> #Interceptor의 preHandle, postHandle 메소드를 구현한 부분<br>
>
> #### * Filter와 Interceptor가 등록하는 위치가 서로 다른 이유로는 Filter는 servlet(J2EE) 패키지에 포함되어 있고 Interceptor는 Spring 패키지에 포함되어 있기 때문입니다.
>
> 
> ### 차이점
>
> #### [1] 실행되는 위치
>
> Filter와 Interceptor는 다음 사진에서 보이듯 실행되는 위치에서 가장 큰 차이점을 두고 있습니다.<br><br>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/spring%20request%20lifecycle.jpg)<br>
>
> Request가 오게 되면 FilterChain(CompositeFilter.VirtualFilterChain)을 통해 등록되어 있는 Filter들을 만나게 되고 Filter들의 doFilter 메소드를 호출하여 실행하게 되고<br>
> 그 다음으로 인자로 넘어오게 된 FilterChain 객체의 doFilter를 호출하여 다음 Filter를 호출하게 됩니다.<br>
> 그리고 호출할 Filter가 더이상 없는 경우 원래의 FilterChain에게 제어권을 넘기며
> Spring에서는 제어권을 DispatcherServlet에게 Request를 넘기게 됩니다.
> 그 다음, DispatcherServlet에서는 등록되어 있는 Interceptor들의 preHandle 메소드를 호출하게 됩니다.<br><br>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/dispatcher%20servlet%20-%20interceptor%20preHandle.PNG)<br>
>> #DispatcherServlet에서 등록된 Interceptor들의 preHandle 메소드를 호출하는 부분<br>
>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/handler%20execution%20chain%2C%20preHandle%20-%20%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0%20%EC%B2%98%EB%A6%AC%ED%95%98%EB%8A%94%20%EB%B6%80%EB%B6%84.PNG)<br>
>> #HandlerExecutionChain에서 등록되어 있는 Interceptor들의 preHandle 메소드를 호출하는 부분<br>
> <br><br><br><br>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/Dispatcher%20Servlet%20-%20Controller%EC%97%90%20request%EB%A5%BC%20%EB%84%98%EA%B8%B0%EB%8A%94%20%EB%B6%80%EB%B6%84.PNG)<br>
>> #DispatcherServlet이 등록된 Interceptor들의 preHandle을 전부 실행시키고 난 후, Controller에 Request를 넘기는 부분<br>
>> (정확하게는 HandlerAdapter에게 Request를 넘기는 부분)
> <br><br><br><br><br>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/dispatcher%20servlet%20-%20interceptor%20post%20handle.PNG)<br>
>> #DispatcherServlet이 등록된 Interceptor들의 postHandle 메소드를 호출하는 부분<br>
>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/handler%20execution%20chain%2C%20postHandle%20-%20%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0%20%EC%B2%98%EB%A6%AC%ED%95%98%EB%8A%94%20%EB%B6%80%EB%B6%84.PNG)<br>
>> #HandlerExecutionChain에서 등록되어 있는 Interceptor들의 postHandle 메소드를 호출하는 부분<br>
> <br><br><br><br>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/dispatcher%20servlet%20-%20interceptor%20afterCompletion.PNG)<br>
>> #DispatcherServlet에서 클라이언트에게 전달할 뷰를 렌더링한 후, 등록된 Interceptor들의 afterCompletion 메소드를 호출하는 부분
>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/dispatcher%20servlet%20-%20interceptor%20afterCompletion%2C%20real.PNG)<br>
>> #HandlerExecutionChain에서 등록된 Interceptor들의 afterCompletion 메소드를 호출하는 부분
>
> afterCompletion을 처리하고 나서는 다시 Filter의 doChain메소드 내부에서 chain.doFilter 다음 라인부터 실행하여
> 최종적으로는 Response를 전달하게 됩니다.
>
> #### [2] Filter와 Interceptor의 동작 방식
>
> * Filter
>
>> 인자로 넘어온 FilterChain객체의 doFilter 메소드를 호출하는 것으로<br>
>> 다음 등록된 Filter에게 제어권을 넘기게 됩니다. 그리고 FilterChain객체의 doFilter 메소드를 호출하는<br>
>> 전후가 DispatcherServlet에게 갔다오느냐의 분기점이 되게 됩니다.
>
> * Interceptor
>
>> 해당 추상 클래스/인터페이스에는 preHandle, postHandle, afterCompletion 메소드들이 있는데 각각의 의미는 다음과 같습니다.
>>
>>> 1. preHandle 메소드는 컨트롤러에 갔다오기전의 동작을 의미합니다.<br>
>>> 2. postHandle 메소드는 컨트롤러에 갔다온 후의 동작을 의미합니다.<br> 
>>> 3. afterCompletion 메소드는 클라이언트에 응답할 View를 렌더링하고나서의 동작을 의미하게 됩니다.<br><br><br>
> ### 숨어있던 녀석들?
> 
> * HandlerExecutionChain에서 등록된 Interceptor들의 preHandle, postHandle 메소드를 실행할 때,<br>
> 등록되어 있는 Interceptor들은 다음의 사진과 같습니다.<br>
>> ![](https://github.com/rtef23/study-wiki/blob/master/filter-interceptor/handler%20execution%20chain%2C%20preHandle%20-%20%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0%20%EC%B2%98%EB%A6%AC%ED%95%98%EB%8A%94%20%EB%B6%80%EB%B6%84%2C%20%EB%93%B1%EB%A1%9D%EB%90%9C%20%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0%EB%93%A4.PNG)<br>
>> #HandlerExecutionChain에서 preHandle을 호출할 때 호출되는 Interceptor들
> <br>
> 1. ConversionServiceExposingInterceptor
>
> * 누가 등록시켜주는지<br>
> 해당 Interceptor는 xml설정으로 <mvc:annotation-driven> 이라는 빈 설정용 태그(Java Config로는 @EnableWebMvc 어노테이션과 동일)
> 에 의해서 등록되는 Interceptor입니다.
>
> * 용도<br>
> spring:eval 스프링의 EL(Expression Language)을 처리하기 위해 등록되는 Interceptor입니다.
> <br><br>
> 2. ResourceUrlProviderExposingInterceptor
>
> * 개요
> Spring 4.1 버전부터 추가된 Interceptor입니다.
>
> * 용도<br>
> Request에 org.springframework.web.servlet.resource.ResourceUrlProvider를 달아주는 용도로 사용됩니다.<br>
> (ResourceUrlProvider에 대해서는 정적 resource에 접근하기 위해 clients가 알아야하는 공통의 URL 경로를 획득하기<br>
> 위해서 사용한다는 말로 씌여 있지만 정확하게 이해하지는 못했습니다...)