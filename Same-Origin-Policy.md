# Same Origin Policy (SOP)

브라우저는 인증 정보로 사용될 수 있는 쿠키를 브라우저 내부에 보관한다. 이용자가 웹 서비스에 접속할 때, 브라우저는 해당 웹 서비스에서 사용하는 인증 정보인 쿠키를 HTTP 요청에 포함시켜 전달한다. 
브라우저는 웹 리소스를 통해 간접적으로 타 사이트에 접근할 때에도 인증 정보인 쿠키를 함께 전송하는 특징을 가지고 있다.  

이 특징 때문에 악의적인 페이지가 클라이언트의 권한을 이용해 대상 사이트에 HTTP 요청을 보내고, HTTP 응답 정보를 획득하는 코드를 실행할 수 있다. 이는 정보 유출과 같은 보안 위협이 생길 수 있는 요소가 된다.  

따라서, 클라이언트 입장에서는 가져온 데이터를 악의적인 페이지에서 읽을 수 없도록 해야 한다. 이것이 브라우저의 보안 메커니즘인 **동일 출처 정책(Same Origin Policy, SOP)**.


## Same Origin Policy의 오리진(Origin) 구분 방법 

오리진은 `프로토콜(Protocol, Scheme)`, `포트(Port)`, `호스트(Host)`로 구성된다. 구성 요소가 모두 일치해야 동일한 오리진이라고 한다.  

ex) `https://same-origin.com/`  라는 오리진과 비교했을 때 

| URL | 결과 | 이유 |
|:----|:----|:----|
|`https://same-origin.com/frame.html`|Same Origin|Path만 다름|
|`http://same-origin.com/frame.html`|Cross Origin|Scheme이 다름|
|`https://cross.same-origin.com/frame.html`|Cross Origin|Host가 다름|
|`https://same-origin.com:1234/`|Cross Origin|Port가 다름|


SOP는 `Cross Origin`이 아닌 `Same Origin`일 때만 정보를 읽을 수 있도록 해준다. 

---------------------

# Cross Origin Resource Sharing (CORS)

### Same Origin Policy 제한 완화  

브라우저가 SOP에 구애 받지 않고 외부 출처에 대한 접근을 허용해주는 경우가 존재한다. 예를 들어, 이미지나 자바스크립트, CSS 등의 리소스를 불러오는 `<img>`, `<style>`, `<script>` 등의 태그는 SOP의 영향을 받지 않는다. 

웹 서비스에서 동일 출처 정책인 SOP를 완화하여 다른 출처의 데이터를 처리 해야 하는 경우도 있다. 

특정 포털 사이트가 카페, 블로그, 메일 서비스를 아래의 주소로 운영하고 있다고 하자. 각 서비스의 Host가 다르기 때문에 브라우저는 각 사이트의 오리진이 다르다고 인식한다.

* 카페: `https://cafe.dreamhack.io`
* 블로그: `https://blog.dreamhack.io`
* 메일: `https://mail.dreamhack.io`
* 메인: `https://dreamhack.io`

이용자가 수신한 메일의 개수를 메인 페이지에 출력하려면, 개발자는 메인 페이지에서 메일 서비스에 관련된 리소스를 요청하도록 해야 한다. 두 사이트는 오리진이 다르므로 SOP를 적용받지 않고 리소스를 공유할 방법이 필요하다. 

자원을 공유하기 위해 사용할 수 있는 공유 방법을 **교차 출처 리소스 공유(Cross Origin Resource Sharing, CORS)**라고 한다.
교차 출처의 자원을 공유하는 방법은 CORS와 관련된 HTTP 헤더를 추가하여 전송하는 방법을 사용한다. 이 외에도 JSON with Padding(JSONP) 방법을 통해 CORS를 대체할 수 있다. 



## Cross Origin Resource Sharing(CORS)  


**교차 출처 리소스 공유(Cross Origin Resource Sharing, CORS)**는 HTTP 헤더에 기반하여 `Cross Origin` 간에 리소스를 공유하는 방법이다. 
발신측에서 CORS 헤더를 설정해 요청하면, 수신측에서 헤더를 구분해 정해진 규칙에 맞게 데이터를 가져갈 수 있도록 설정한다.  

발신측에서 POST 방식으로 HTTP 요청을 보냈으나, OPTIONS 메소드를 가진 HTTP 요청이 전달된 것을 확인할 수 있다. 이를 `CORS preflight`라고 하며, 수신측에 웹 리소스를 요청해도 되는지 질의하는 과정이다. 

"Access-Control-Request"로 시작하는 헤더 뒤에 따라오는 `Method`와 `Headers`는 각각 메소드와 헤더를 추가적으로 사용할 수 있는지 질의한다. 

| Header | 설명 |
|Access-Control-Allow-Origin|헤더 값에 해당하는 Origin에서 들어오는 요청만 처리한다.|
|Access-Control-Allow-Methods|헤더 값에 해당하는 메소드의 요청만 처리한다.|
|Access-Control-Allow-Credentials|쿠키 사용 여부를 판단한다. 예시의 경우 쿠키의 사용을 허용한다.|
|Access-Control-Allow-Headers|헤더 값에 해당하는 헤더의 사용 가능 여부를 나타낸다.|


위 과정을 마치면 브라우저는 수신측의 응답이 발신측의 요청과 상응하는지 확인하고, 그때야 비로소 POST 요청을 보내 수신측의 웹 리소스를 요청하는 HTTP 요청을 보낸다.  



## JSON with Padding (JSONP) 

이미지나 자바스크립트, CSS 등의 리소스는 SOP에 구애 받지 않고 외부 출처에 대해 접근을 허용한다고 했다. JSONP 방식은 이러한 특징을 이용해 `<script>` 태그로 Cross Origin의 데이터를 불러온다.  

하지만 `<script>` 태그 내에서는 데이터를 자바스크립트의 코드로 인식하기 때문에 **Callback 함수**를 활용해야 한다. Cross Origin에 요청할 때 callback 파라미터에 어떤 함수로 받아오는 데이터를 핸들링할지 넘겨주면, 대상 서버는 전달된 Callback으로 데이터를 감싸 응답한다.  





