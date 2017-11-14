![](https://github.com/rtef23/study-wiki/blob/master/web-application/%EC%95%84%ED%8C%8C%EC%B9%98-%ED%86%B0%EC%BA%A37%20%EB%94%B0%EB%9D%BC%EC%9E%A1%EA%B8%B0.jpeg)

1. [client] URL(ex. www.abc.com)을 브라우져창(클라이언트 프로그램)에 입력하면 클라이언트 프로그램은 DNS server에 접근한다.
2. [DNS server] ISP를 통해 요청 정보를 확인한다.
3. [WS/WAS] 클라이언트 브라우져의 요청(Request)을 수락했다면 그 요청을 DB 서버에 전송한다.
4. [DB server] 질의에 대한 작업 수행후 결과를 웹 서버(WS/WAS)에 응답한다.
5. [client] 사용자에게 웹 서버(WS/WAS)의 응답 정보를 표시한다.

[출처 - 아파치 톰캣 7 따라잡기 70 page]

## DNS란?
Domain Name System의 준말로 호스트의 도메인 네임을 호스트의 네트워크 주소로 바꾸거나 그 반대의 변환을 수행할 수 있는 시스템
목적으로는 사람이 이해하기 쉬운 도메인 이름을 특정 숫자 조합으로 이루어진 네트워크 주소(IP 주소)로 변환해준다.

(ex. )

도메인 네임 -> 네트워크 주소
www.naver.com -> 1.23.456.789

네트워크 주소 -> 도메인 네임
1.23.456.789 -> www.naver.com

[출처 - [위키백과](https://ko.wikipedia.org/wiki/%EB%8F%84%EB%A9%94%EC%9D%B8_%EB%84%A4%EC%9E%84_%EC%8B%9C%EC%8A%A4%ED%85%9C)]

## ISP란?
Internet Service Provider의 준말로 인터넷에 접속하는 수단을 제공하는 주체를 가리키는 말

[출처 - [위키백과](https://ko.wikipedia.org/wiki/%EC%9D%B8%ED%84%B0%EB%84%B7_%EC%84%9C%EB%B9%84%EC%8A%A4_%EC%A0%9C%EA%B3%B5%EC%9E%90)]