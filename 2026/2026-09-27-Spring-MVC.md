### Spring MVC 전체 구조
- 배경: 인프런에서 스프링 MVC 1편 강의에서 섹션 5, 6을 보면서 스프링 MVC의 전체 구조를 학습하게 되었다. 강의를 보면서 이해한 부분과 추가적으로 궁금했던 부분에 대해 정리를 한다.
- 학습한 내용: DispatcherServlet이 Spring MVC의 전체 흐름을 관장하고, HadlerMapping과 HandlerAdapter, 그리고 ViewResolver가 그 안에서 각각의 책임을 맡게 된다는 점을 학습하게 되었다. HandlerMapping은 등록된 핸들러 중에서 어떤 핸들러를 사용할지에 대해 파악하는 책임을 갖는다. HandlerAdapter는 핸들러가 어떻게 실행될 것인지에 대한 책임을 갖는다. 마지막으로 ViewResolver는 논리 이름을 물리 이름으로 변환하고, 실제 View 객체를 생성하여 반환하는 책임을 갖는다. 강의에서는 간단하게 메서드로 구현했지만 실제로는 인터페이스 기반으로 추상화 되어 있다고 한다.
- 질문: 강의에서는 HandlerAdapter를 추가하면서 Controller를 확장하는 것을 코드로 보여주면서 설명하였다. 그렇다면 반환타입까지 완전히 다른 경우에도 HandlerAdapter만 추가하면 충분할까?
- 질문에 대한 학습 내용: 이러한 질문에 대한 나의 생각을 먼저 정리해보고 GPT에게 물어보면서 학습을 해봤다. 
  - 나의 생각: 메서드 반환 타입을 ModelAndView에서 Spring으로 바꿀 때 FrontController의 중간 처리 흐름이 약간 수정되었다. 이 역시 스프링에서는 인터페이스 기반으로 설계해서 OCP를 준수하는 형태로 되어 있다고 했으니, 이 부분에 대한 책임을 갖는 클래스가 있을 것으로 예상된다.
  - GPT 답변에 대한 나의 정리: 메서드 파라미터가 새로운 형태인 경우에는 `HandlerMethodArguemntResolver`가 담당한다. 예를 들어 `@CurrentMember CurrentMemberInfo` 라는 새로운 메서드 파라미터를 만들었다고 가정해보면, "해당 파라미터 값을 어디서 가져와서 넣어줘야 하는지"에 대한 문제가 생긴 것이지 여전히 `@RequestMapping` 기반의 SpringMVC를 사용하는 것이다.
  그리고 반환 타입이 새로운 경우에는 `HandlerMethodReturnValueHandler`가 담당한다. 예를 들어 `MyResponse<UserResponse>` 라는 반환값을 받는다면, 이를 `@ResponseBody`처럼 JSON으로 처리하는지, Header와 status code는 어떻게 되는지 알 수 없다. 그래서 `HandlerMethodReturnValueHandler`의 `supportsReturnType`와 `handleReturnValue`를 구현하여 header나 status code를 어떻게 처리할지를 결정할 수 있다.
  - 나의 최종 정리: 처음에 gpt와 대화해보기 전에 생각한 부분(가설)은 어느정도 맞는거 같다. 다만, FrontController의 역할을 하는 DispatcherServlet에서 파라미터와 반환값에 대한 책임을 갖는 인터페이스가 있을 것이라 했는데, 실제로는 `HandlerAdapter` 내부에서 이에 대한 책임을 `HandlerMethodArguemntResolver`와 `HandlerMethodReturnValueHandler`가 각각 갖고 있었다. 이 부분이 살짝 빗나간 부분이라 볼 수 있다.
  이처럼 HandelrAdapter 내부에서도 책임을 세부적으로 분리하고 추상화하여 single responsibility와 ocp를 준수한 것을 알 수 있었다. 즉, HandlerAdapter는 "이 컨트롤러를 어떻게 실행할 것인가" 라는 큰 규약을 맞추고, 그 중 RequestMappingHandlerAdapter는 메서드 호출 내부의 세부 차이를 ArgumentResolver와 RetrunValueHandler 에 다시 위임한 형태인 것이다. 
- 학습 흔적: [Spring MVC - HandlerMethodArgumentResolver & HandlerMethodReturnValueHandler](./images/Spring%20MVC%20(HandlerMethodArgumentResolver%20&%20HandlerMethodReturnValueHandler).png)
- 보충: 없음.
- 아직 확인해보지 않은 것: `HandlerMethodArguemntResolver`와 `HandlerMethodReturnValueHandler`를 직접 확장하여 커스텀 파라미터를 만들어보지는 않았다. 이는 추후에 프로젝트에서 구현할 기회가 있다면 해볼 생각이다.
- 학습 자료
  - 김영한, 「스프링 MVC 1편」, 인프런, 섹션 5·6
  - GPT와의 질의응답