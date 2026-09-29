### 직접 호출하는 코드가 없는데 `@EventListener` 메서드는 누가 실행할까?

- 배경: 새로 담당하게 된 Notification 도메인을 파악하기 위해 [공용 Event Outbox](https://github.com/UMC-PRODUCT/umc-product-server/tree/main/src/main/java/com/umc/product/global/event) 코드 흐름을 분석하면서, 이벤트를 처리하는 `handle()` 메서드를 직접 호출하는 코드가 보이지 않아 궁금했다. 당시 정리한 손노트를 바탕으로 Outbox Relay에서 리스너까지 이어지는 흐름을 정리한다. 소프트웨어공학 수업에서 EDA에 대한 아키텍처 학습은 했던 경험이 있어 개념적으로는 알지만, 실제 스프링 코드를 분석하는 것은 처음이었기에 직접 분석하며 정리를 하였다.
- 학습한 내용: 당시 분석한 구조에서는 이벤트를 생성한 서비스가 바로 리스너를 호출하지 않고 Outbox에 이벤트를 저장한다. 이후 Relay가 저장된 JSON payload를 이벤트 객체로 복원하고, `ApplicationEventPublisher.publishEvent()`를 통해 Spring에 전달한다.
- 질문: `FcmNotificationRequestedEventListener.handle()`을 직접 호출하는 코드가 없는데, Spring은 어떤 메서드를 실행해야 하는지 어떻게 알까? 메서드 이름이 `handle`이어서 실행되는 것일까? 이전에 EDA 학습 당시에는 직접 작성한 이벤트 리스너를 호출하였기에 내부 흐름이 보였는데, 스프링은 이러한 흐름이 애플리케이션 로직에서는 보이지 않아 궁금했다.
- 질문에 대한 학습 내용:
  - 리스너 등록: Spring은 Bean에 선언된 `@EventListener` 메서드를 찾아 이벤트 리스너로 등록한다. 단일 이벤트를 파라미터로 받는 형태에서는 그 파라미터 타입으로 어떤 이벤트를 처리하는지 알 수 있다. 예를 들어 `handle(FcmNotificationRequestedEvent event)`는 해당 이벤트를 처리하는 메서드로 등록된다.
  - 이벤트 전달과 호출: Relay가 `publishEvent(event)`를 호출하면 Spring의 `ApplicationEventMulticaster`가 이벤트 타입에 맞는 리스너에 이벤트를 전달한다. `ApplicationListenerMethodAdapter`는 등록된 Bean의 리스너 메서드를 호출하는 역할을 한다. 따라서 애플리케이션 코드에서 `handle()`을 직접 호출하지 않아도 실행될 수 있다.

    ```text
    EventOutboxRelayService.doPublish()
      → ApplicationEventPublisher.publishEvent(event)
      → ApplicationEventMulticaster
      → ApplicationListenerMethodAdapter
      → FcmNotificationRequestedEventListener.handle(event)
    ```

  - 메서드 이름의 역할: `handle`이라는 이름 자체가 Spring의 호출 규칙은 아니다. 이 형태에서 중요한 것은 `@EventListener`로 등록되었다는 점과 메서드가 받는 이벤트 타입이다. 이름이 달라도 이 조건을 갖추면 이벤트를 처리할 수 있다.
  - 나의 정리: 이벤트를 발행하는 쪽은 구체적인 리스너나 그 메서드 이름을 알 필요가 없다. 이벤트 객체를 Spring에 전달하면, Spring이 등록된 리스너 중 해당 이벤트를 받을 수 있는 메서드를 호출한다. `handle()`은 프레임워크가 호출하는 콜백 메서드로 이해할 수 있다.
- 학습 흔적: 개인 손노트 「[EventOutboxPattern 정리](./images/spring-eventListener.png)」
- 보충: 당시 코드의 `DomainEventPublisher.publish()`와 Spring의 `ApplicationEventPublisher.publishEvent()`는 역할이 다르다. 전자는 이벤트를 Outbox에 저장하는 진입점이고, 후자는 Relay가 복원한 이벤트를 Spring 리스너에 전달하는 진입점이다. 두 발행 단계를 구분해야 흐름을 이해하기 쉽다.
- 아직 확인해보지 않은 것: 이 기록에는 손노트에 정리한 호출 흐름을 담았다. 메서드 이름이나 이벤트 타입을 바꿔 비교한 실행 결과, 디버거로 Spring 내부 호출을 추적한 결과는 포함하지 않았다.
- 학습 자료:
  - 기존 notification 코드 분석을 정리한 개인 손노트 「EventOutboxPattern 정리」
  - 읽어볼 자료: [Spring `@EventListener` API 문서](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/event/EventListener.html), [EventListenerMethodProcessor](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/event/EventListenerMethodProcessor.html), [ApplicationListenerMethodAdapter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/event/ApplicationListenerMethodAdapter.html)
