### Spock

#### 서론

프로젝트를 진행하며 테스트 프레임워크로 jUnit이 아닌 Spock을 사용해보기로 하여
Spock에 대해 알아보기로 하였다.

#### jUnit VS Spock

테스트 프레임워크를 사용해야하는 이유에 대해서는 알고 있었지만, jUnit에 대해서는 잘 알지 
못했기 때문에 하나의 서비스를 검증하는 테스트 케이스를 작성하고 둘을 비교해보기로 하였다.


> 1. Mock 객체 생성 및 의존성 주입
>   
> >  - java
> >  
> >  ![](https://github.com/rtef23/study-wiki/blob/master/spock/mock-initialize-java.PNG)
>   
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