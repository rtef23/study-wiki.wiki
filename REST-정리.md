REST(REpresentational State Transfer) 정리

- 구성요소
  - 리소스 : 작업의 대상
  - 메소드 : 작업의 성질(생성, 조회, 수정, 삭제)
  - 메시지 : 작업에 필요한 준비물

- HTTP 메소드 의미
  - POST : 생성(create)의 의미
  - GET : 조회(read)의 의미
  - PUT : 수정(update)의 의미
  - DELETE : 삭제(delete)의 의미

- 멱등성과 비멱등성
  - 참조 

    [멱등성과 비멱등성 정리](https://github.com/rtef23/study-wiki/wiki/RESTful-%EB%A9%B1%EB%93%B1%EA%B3%BC-%EB%B9%84%EB%A9%B1%EB%93%B1)
  - 예시)
    - 1이라는 id를 가진 게시물을 조회하는 경우, 1 이라는 id를 가진 게시물의 조회 수를 올려야 하는 경우
      
      GET /posts/1
      
      1번 id를 가진 게시물을 조회의 의미를 가짐.

      하지만 게시물의 조회 수를 올린다는 의미를 가지지 못하므로 적절하지 못한 요청이다.
      
      PUT /posts/1
      
      1번 id를 가진 게시물의 데이터를 수정한다는 의미를 가진다.

      하지만 1번 게시물의 데이터를 가져온다는 의미를 가지지 못하므로 적절하지 못한 요청이다.
      
<br>      해결방안)
      
      1. GET /posts/1 요청을 날려서 1번 id를 가진 게시물의 데이터를 조회해온다.
      2. 1.에서 조회해온 데이터 조작하여 게시물의 데이터를 수정한다는 의미를 가지는 PUT /posts/1 요청을 날린다.
      3. 2.의 요청이 실패하더라도 조회해온 데이터를 조작하여 수정의 의미를 지니는 요청을 날린다.
  
- 특성
  - 유니폼 인터페이스(Uniform Interface)
    - REST는 HTTP 표준만 따른다면 어떠한 곳에서도 사용할 수 있는 인터페이스 스타일이다.
      
      즉, 서버 - 클라이언트의 구조가
      
      	- 서버 - 브라우저
      
      	- 서버 - 모바일
      
      	- 서버 - ???
      
      	- ??? - 브라우저
      
      	- ...
      
      의 조합이 되더라도 HTTP 규약을 지키는 플랫폼에서 사용 가능한 느슨한 결합(Loosely Coupling)의 형태를 지니는 구조이다.
    
  - 무상태성(Stateless)
    - stateless의 의미는 서버가 한 명의 요청의 컨텍스트 정보를 서버에 저장하지 않는 것을 의미한다.
    - 예를들어 로그인을 한 유저의 로그인 정보를 서버의 세션과 같은 곳에 저장하지 않는 것을 의미한다.
    
  - 캐싱기능(Cacheable)
    - Client가 HTTP GET을 Last-Modified 필드와 함께 사용되는 경우, 컨텐츠가 변화가 없으면 서버는 304 Not Modified 헤더만을 전송하고,  Client는 자체 캐쉬에 저장된 값을 사용하게 된다.
    - 캐쉬 기능을 사용하여 얻는 이점으로는 전체 응답시간, 서버에 부하 감소와 같은 이점들을 얻을 수 있다.
    
  - 자체 표현 구조(Self-Descriptiveness)
    - API 메시지만 보고서도 API의 의미를 알 수 있는 특성을 가졌다는 것
    
  - 클라이언트 - 서버 구조(Client - Server Structure)
    - REST 서버는 API를 제공하고, 제공된 API를 이용하여 비즈니스 로직 처리 및 데이터 관리의 책임을 가지게 된다.
    - 클라이언트의 경우, 사용자 인증이나 컨택스트(세션, 로그인 정보, ...)등을 직접 관리하고 책임을 가지게 된다.
    
  - 지양해야하는 패턴
    - GET이나 POST를 이용한 터널링

          - 예시)
        
          GET /users?method=update&id=terry
      

          메소드의 실제 동작은 terry라는 id를 가진 리소스를 수정하는 동작이지만, 
          HTTP PUT을 사용한 것이 아닌 GET에 파라미터로 해당 메소드의 동작을 지정하였다.
          이는 REST라 부를 수도 없고, 또한 웹 캐시 인프라등도 사용할 수 없다.
      
          POST /users
      
          [body]
              {
                     "getUser" : {
                        "id" : "terry"
                     }
              }

      메소드의 실제 동작은 terry라는 id를 가진 리소스의 데이터를 가져오는 동작이지만,<br>
      GET을 사용한 것이 아닌 POST를 사용하였고, RequestBody 내부에 수행할 동작을 지정하여 REST라 부를 수 없다.
    

    - Self-Descriptiveness 속성을 사용하지 않음
      - 예시)

            [head]
        
                POST /users
        
            [body]
        
            {

               "id" : "terry",

               "a" : "a1 value"

            }

        REST의 사상을 따르는 것 같지만 완벽하게 Self-Descriptiveness하다고 볼 수는 없다.<br>
        그 이유로는 해당 RequestBody 내부의 데이터 형태를 묘사하지 않았으며, 메시지의 목적지도 알 수 없으며,<br>
        데이터의 형태를 보고서JSON 형태의 데이터인 것을 알더라도 id 또는 a가 데이터에서 어떠한 역할을 하는지를 해당 요청만 보고서 알 수 없기 때문이다.
        
        해결방안)

            [head]
        

            POST /users<br>
            Content-Type : application/json;charset=utf-8<br>
            Host : www.abc.def<br>
        
            [body]
        
            {
               "$schema" : "www.ghi.jkl",
               "data" : {
                  "id" : "terry",
                  "a" : "a1 value"
               }
            }

        이런 식으로 정의되어 있다면 해당 메시지의 목적지와 데이터 타입과 해당 JSON의 내부 property들의 의미가 
        $schema에 정의 되어 있다면 self-descriptiveness하다 볼 수 있을 듯하다.
        하지만 해당 속성은 구축하기에 번거롭기 때문에 스키마를 정의하는 것 정도는 사용하지 않는 것 같다.

        - 참조
          - [Naver D2](http://slides.com/eungjun/rest#/)
          - [JSON schema](https://snowplowanalytics.com/blog/2014/05/15/introducing-self-describing-jsons/#sdjs)
        
        그리고 REST의 본문 내용으로는 많이 JSON을 사용하기 때문에 본문 text의 형태를 JSON형태를 취한다고 해서만<br>
        REST인것도 아니며 REST면 JSON만 써야 한다는 것도 아니다.<br>
        단순히 해당 메시지가 Self-Descriptiveness와 같은 REST의 성격을 지닌다면 REST라고 봐도 무방할 것 같다.<br>
        
        예시)

            [head]

            POST /users
            Content-Type : application/xml;charset=utf-8


            [body]

            <schema>www.abc.def</schema>
            <data>
            	<id>terry</id>
            	<a>a1 value</a>
            </data>
    
    - HTTP Response Code를 사용하지 않음
      - HTTP Response Code를 충실하게 따르지 않고 성공은 200, 실패는 500의 1~2개의 HTTP Response Code만을 사용하는 경우이다.<br>
        이는 REST 디자인 사상에도 어긋남은 물론이고 자기 서술성에도 어긋난다.
  
  - 가이드
    
    - REST URI는 심플하고 직관적이게 만들 것

      REST API는 URI만 보고서도 직관적으로 이해할 수 있어야 한다. URL을 길게 하는 것보다, 최대 2 depth로 만드는 것이 좋다고 한다.
<br>하지만, 요청자에 따라서 보여줄 데이터의 형태가 바뀌는 경우,      
      이를 Request의 헤더에 요청자의 정보를 기술하여 서버에서는 헤더 값을 보고서 보여줄 데이터를 결정하게 하는 것이
      REST의 사상에 맞는 것인지는 확신할 수 없다.

      여러 데이터 검색시 조건을 추가해야 하는 경우, 하위와 같이 요청하는 것이 REST의 사상에 맞는 것인지는 확신할 수 없다.

          GET /users?minAge=25&maxAge=30
          GET /users?age=odd
          GET /users/terry/dogs/red
      
    - URI에 리소스 명은 동사보다는 명사를 사용한다.
      잘못된 예시)

          POST /createUser
          POST /create/user
      POST에 이미 '생성'의 의미가 있음에도 URI에 생성의 의미를 가지는 'create'를 사용하였다.
      
          GET /readUser
          GET /read/user
      GET에 이미 '조회'의 의미가 있음에도 URI에 조회의 의미를 가지는 'read'를 사용하였다.
      
          POST /updateUser
          POST /update/user
      '생성'의 의미를 가지는 POST를 가지고서 실제 동작은 'update'로 기술하여 REST사상?에 맞지 않는 의미로 사용하였다.
      
          POST /deleteUser
          POST /delete/user
      '생성'의 의미를 가지는 POST를 가지고서 실제 동작은 'delete'로 기술하여 REST사상?에 맞지 않는 의미로 사용하였다.
      
      해결 방안)

          POST /users
      '생성'의 의미를 가지는 POST를 가지고서 user를 생성한다는 의미로 해석 가능하다.
      
          GET /users
          GET /users/terry
      '조회'의 의미를 가지는 GET을 가지고서 user 전체를 읽어올 것인지 아니면 특정 user(terry)의 데이터를 읽어올 것인지 URI만 보고서도 판단가능하다.
      
          PUT /users
          PUT /users/terry
      '수정'의 의미를 가지는 PUT을 가지고서 user 전체를 수정할 것인지 아니면 특정 user(terry)의 데이터를 수정할 것인지 URI만 보고서도 판단가능하다.
      
          DELETE /users
          DELETE /users/terry
      '삭제'의 의미를 가지는 DELETE를 가지고서 전체 user의 데이터를 삭제할 것인지 아니면 특정 user(terry)의 데이터를 삭제할 것인지 URI만 보고서도 판단가능하다.
      
    - 리소스간의 관계를 표현하는 방법

      1. 서브 리소스로 표현하는 방법

         예시)

             GET /users/terry/devices
         terry라는 user의 device 목록을 가져온다는 의미
         
      2. 서브 리소스에 관계를 명시하는 방법

         예시)

             GET /users/terry/purchase/devices
         terry라는 user가 구매한 device 목록을 가져온다는 의미

         보통, 관계가 애매하거나 구체적인 표현이 필요할 때 사용하는 방식
      
    - 에러 처리

      HTTP Response Code를 사용한 후, Response Body에도 error detail을 서술하는 것이 좋다.

      그리고 가급적이면 Error Stack 정보를 출력하는 것은 위험할 수 있는 일이다.(해킹의 소지를 둘 수 있기 때문에)
      
      예시)

          [head]

          401 Unauthorized

          [body]

          {
             "code" : 01
             "message" : "Authentication fail"
          }
      인증에 실패했다는 의미를 가지게 된다.
      
          [head]

          404 Not Found

          [body]

          {
             "code" : 01,
             "message" : "url mapping not found"
          }

      매핑되지 않은 url로 요청을 보냈다는 의미를 가지게 된다.
      (code값을 따로 준 이유로는 리소스의 의미를 넓은 의미로 사용하고 있기 때문에 어떠한 리소스가 없다는 정보에 대해서 추가 코드를 부여하여 어떠한 리소스가 없다는 것을 나타내주면 더 좋지 않을까하는 생각으로 추가해 주었다.)
      
          [head]

          404 Not Found

          [body]

          {
             "code" : 02,
             "message" : "resource does not exist"
          }

      존재하지 않는 리소스를 요청했다는 의미를 가지게 된다.
      (code값을 따로 준 이유로는 리소스의 의미를 넓은 의미로 사용하고 있기 때문에 어떠한 리소스가 없다는 정보에 대해서 추가 코드를 부여하여 어떠한 리소스가 없다는 것을 나타내주면 더 좋지 않을까하는 생각으로 추가해 주었다.)
  
  - 결론

     REST에 대해 표준이 없기 때문에 무엇이 REST고 아니다에 대해서 꼬집어 말할 수 없기 때문에,
     현재 REST사상을 반영한 서비스에서 REST에 대해서 RESTful이라는 용어를 사용한다. 
     그러므로 반드시 위와 같이 구현을 해야만 하는 것이 아니라 자신의 서비스에 적합하게 변형하여 사용하는 것이 가장 올바른 방법이라고 생각한다.
  
  - 참조
    - [조대협 REST 개념](http://bcho.tistory.com/953)

      (해당 참조에는 본 문서에서 미처 정리하지 못한 API 버전 관리, 페이징, 문제점과 같은 많은 내용을 다루고 있어서 시간이 남는다면 직접 읽어보는 것을 추천한다.)


