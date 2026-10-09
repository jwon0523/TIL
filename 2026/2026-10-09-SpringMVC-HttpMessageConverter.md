### Spring MVC - HTTP Message Converter
- 배경: 인프런「스프링 MVC 1편」섹션 7 강의를 들으며 학습 한 내용이다. 해당 학습 및 정리는 26.10.05에 했지만, TIL로 정리하면서 다시 복습을 해봤다.
- 학습한 내용: 중에서 RESTful API 를 제작하기 위해서는 `@RestController`를 사용해서 개발을 많이 하는데, 해당 어노테이션 안에는 `@ResponseBody`라는 어노테이션이 있고, 이게 반환값을 뷰 이름으로 처리하지 않고 메시지 컨버터를 통해서 HTTP 응답 본문에 쓰드록 한다고 한다. 즉, `@ResponseBody`나 `HttpEntity` 사용 시 SpringMVC는 `viewResolver`를 사용하지 않고 Http Message Conver를 통해 Http Body에 데이터를 직접 반환한다.
Http Message Converter에는 대표적으로 Byte, String, JSON을 처리하는 메시지 컨버터가 존재한다. `HttpMessageConverter` 인터페이스를 통해서 각 구현체들이 구현되어 있고, 해당 인터페이스의 `canRead()`와 `canWrite()` 메서드를 통해 지원 여부를 확인한다. 특히 `canRead()` 메서드를 통해서 클래스 타입과 미디어 타입을 등록된 컨버터 순서대로 확인을 한다. Byte는 크게 사용할 일이 없으므로 String과 Json에 대해서만 정리해보면 다음과 같다.
  - StringHttpMessageConverter: String 문자로 데이터 처리하며, 지원하는 파라미터 클래스 타입은 String이고 미디어 타입은 `*/*`로 모두 지원한다.
  - JacksonJsonHttpMessageConverter: 클래스 타입은 객체 또는 HashMap을 지원하며, 미디어 타입은 `application/json`만 지원한다. Spring7 이전에는 `MappingJackson2HttpMessageConverter` 클래스가 사용되었다.(현재는 Deprecated 상태. 직접 코드를 확인했음)
- 질문: 같은 JSON 본문을 String과 HelloData로 받으면 결과가 어떻게 달라지는가?
- 질문에 대한 학습 내용: 해당 부분에 대한 코드는 강의 내에서도 예제코드로 보여줬다. 다만, 되게 짧게 소개하며 보여주기만 하여서 강의를 듣는 당시에는 별 크게 인식하지 않고 넘어갔는데, 문득 내용을 정리하다보니 다시 궁금해져서 직접 실행도 해보고, 어떻게 값들이 들어와서 변환하려면 어떻게 해야 하는지도 다시 확인해봤다.
  - 사용한 조건: `Content-Type: application/json`, 같은 요청 본문, `@RequestBody String`과 `@RequestBody HelloData`
  - 관찰한 차이: 문자열 전체가 들어왔는지, `HelloData`의 필드에 값이 들어왔는지
  - 달라진 이해: 같은 JSON 본문이어도 대상 자바 타입에 따라서 처리하는 컨버터와 결과도 달라진다.
`JacksonJsonHttpMessageConverter`는 이 과정을 자동으로 처리해주는 것이 아닐까 하는 유추를 해볼 수 있었다. 이에 대해서는 [스프링 공식문서](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html) 를 확인해본 결과 사실임을 알 수 있었다.
- 학습 흔적: [HttpMessageConverter 손글씨 정리](./images/SpringMVC-HttpMessageConverter.pdf)
- 학습 자료:
  - 김영한, 「스프링 MVC 1편」, 인프런, 섹션 7
  - [스프링 공식문서(`@RequestBody`)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html)