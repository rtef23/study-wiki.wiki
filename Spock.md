### Spock

#### 서론

프로젝트를 진행하며 테스트 프레임워크로 jUnit이 아닌 Spock을 사용해보기로 하여
Spock에 대해 알아보기로 하였습니다.

#### Spock?

Spock은 Groovy 문법을 사용한 단위 테스트 프레임워크(unit test framework)입니다.
그리고 groovy도 JVM을 기반으로 하는 언어 이기 때문에 java코드에 대한 테스트 코드도 작성할 수 있으며,
개발자들이 BDD같은 형식으로 구성할 수 있게 함으로써, 테스트 코드를 더욱 명확하게 할 수 있습니다.(참고: [BDD 관련 문서](https://medium.com/@sryu99/%EB%8B%A8%EC%9C%84-%ED%85%8C%EC%8A%A4%ED%8A%B8-tdd-bdd%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90-3d25fab5ccb2))

#### jUnit VS Spock

기존 Java에는 jUnit이라는 테스트 프레임워크가 존재하고 있습니다. 기존 jUnit과 Spock을 비교하며 Spock을 사용하는 것이 더 좋은지 설명하도록 하겠습니다.

> 1. Mock 객체 생성 및 의존성 주입
>
> >  - java
> >
> >  ![](https://github.com/rtef23/study-wiki/blob/master/spock/mock-initialize-java.PNG)
> >
> >  - spock
> >
> >  ![](https://github.com/rtef23/study-wiki/blob/master/spock/mock-initialize-spock.PNG)
>

> 2. ​간단한 validation
>
> > - java
> >
> > ![](https://github.com/rtef23/study-wiki/blob/master/spock/first-test-java.PNG)
> >
> > - spock
> >
> > ![](https://github.com/rtef23/study-wiki/blob/master/spock/first-test-spock.PNG)
> >
> > 
> 3. 예측된 예외
>
> > - java
> >
> > ![](https://github.com/rtef23/study-wiki/blob/master/spock/second-test-java.PNG)
> >
> > - spock
> >
> > ![](https://github.com/rtef23/study-wiki/blob/master/spock/second-test-spock.PNG)
> >

위의 사진과 같이 jUnit과 Spock간에는 문법과 같은 차이점이 존재합니다.
그리고 예시에서 보셨듯이 jUnit보다는 Spock으로 작성한 테스트 코드가 더욱 깔끔하며 읽기도 쉬워 보입니다.
다음으로는 Spock에 대해서 알아보도록하겠습니다.

#### Spock 블록

Spock의 테스트 메소드는 feature 메소드라 하며, feature 메소드에는 최소 하나의 block이 필요합니다. block은 다음 사진에서와 같이 우측의 각 block들은 좌측의 Spock의 개념적 phase에 매핑되어 있습니다.

![](https://github.com/rtef23/study-wiki/blob/master/spock/block-feature.png)

1. setup: (= given:) ;; given과 같이 테스트에 필요한 객체 또는 환경을 준비하는 block입니다.
  항상 다른 block보다 먼저 사용해야 하며, setup: 또는 given: 키워드를 생략하더라도 feature 메소드의 처음부터 다른 block이 나오기 전까지를 암묵적인 setup:(= given:)으로 인식합니다.

2. when: ;; 테스트하고 싶은 코드를 작성하면 되고, 바로 이어서 then: block이 필요합니다.
3. then: ;; 해당 block에서는 예외 확인, 조건 확인, 그리고 Spock에서의 mocking(=interaction)을 할 수 있습니다.
> * 부연설명  setup: 에서 준비해둔 mock 객체가 어떻게 동작할 지, 특정 메소드가 몇번 호출되었는지를 수행할 수 있습니다. 그리고 한줄 한줄이 모두 assert 입니다.
4. expect: ;; 해당 block에서는 변수 선언과 조건만을 포함할 수 있다는 점에서 then block보다는 제한적입니다. 하지만, 단일 표현식에서 테스트할 코드와 예상되는 값(기댓값)을 표현해야 하는 경우, when, then block의 조합보다 더 자연스럽습니다.
5. cleanup: ;; cleanup block의 후행으로 where block이 올 수도 있습니다. cleanup block에서는 feature 메소드에서 사용한 자원을 해제하는 용도로 사용됩니다.
6. where: ;; where block은 항상 feature 메소드의 마지막에 사용할 수 있습니다. 해당 block은 data-drive test를 하기 위한 용도로 사용 됩니다.(참고 : [data-driven-testing](http://spockframework.org/spock/docs/1.0/data_driven_testing.html))

#### Spock - Stub, Mock, Spy

1. Stub
> * 정의 : 실제 객체가 아닌 가짜 객체로 method를 하드 코딩하여 재정의하여 원래 메소드와 전혀
>   다른 동작, 다른 값을 리턴하게 됩니다.
>
> * 사용법 
>   ![](https://github.com/rtef23/study-wiki/blob/master/spock/usage-stub.PNG)
>
2. Mock
> * 정의 : 실제 객체가 아닌 가짜 객체로 Stub과는 매우 유사하지만, Mock으로부터는 특정 값을
>   리턴 받을 것이라는 것을 기대할 수 없습니다. 하지만 method가 특정 순서로 실행 될 것임을 
>   예측할 수는 있습니다.
>
> * 사용법
>   ![](https://github.com/rtef23/study-wiki/blob/master/spock/usage-mock.PNG)
>
3. Spy
> * 정의 : 실제 객체를 감싸 만들어진 객체로 실제 객체의 동작을 감시할 수 있습니다.
>
> * 사용법
>   ![](https://github.com/rtef23/study-wiki/blob/master/spock/usage-spy.PNG)

#### 끝마치며

개인적으로 Spock을 사용하면서 가장 마음에 들었던 점들로는 편리함이였습니다. Mock을 주입하는 방식이라던지 assert를 하는 방식이라던지 여러 방식에서 편리함을 느끼고 사용하며 다른 불편함은 느끼지 못했습니다.

#### Spock - JUnit 호환
* Spock과 JUnit간 호환
  ![](https://github.com/rtef23/study-wiki/blob/master/spock/spock-junit%20annotation.PNG)

#### 참고 url
* [Spock-Cheetsheet](http://jakubdziworski.github.io/java/groovy/spock/2016/05/14/spock-cheatsheet.html)
* [Spock Primer](http://spockframework.org/spock/docs/1.0/spock_primer.html)
* [D2  Spock으로 테스트하기](http://d2.naver.com/helloworld/568425)
* [JUnit Mockito vm Groovy Spock](https://yangbongsoo.gitbooks.io/study/content/junit+mockito_vs_groovy+spock.html)