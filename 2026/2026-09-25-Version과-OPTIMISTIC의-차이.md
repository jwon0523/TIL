### `@Version`이 있는데 `OPTIMISTIC`은 왜 따로 필요할까?
- 배경: 자바 ORM 표준 JPA 프로그래밍 16장 트랜잭션 락 부분을 읽으면서 궁금해져서 GPT에게 질문을 했다. 대화를 통해 '수정되는 경우'와 '조회만 하는 경우'를 나눠 이해하게 되었다.
- 질문: 둘 다 낙관적 락이라면 같은 설정을 두번 하는거 아닌가?
- 현재 이해: 버전이 있는 엔티티의 일반적인 수정에는 명시적 락 요청 없이도 버전 검사가 적용된다. OPTIMISTIC을 요청하면 수정하지 않고 조회한 경우에도 낙관적 락의 보장 대상에 포함시킬 수 있다. 
- 학습 흔적: [Version과 OPTIMISTIC 관계 정리](./images/optimistic-lock-timeline.png)
- 보충: 위 노트의 ‘조회 시점에 version 증가’는 책에 있는 내용을 바탕으로 정리한 것이지만, GPT와 대화하며 알게 된 바로는 시점을 단정한 표현이다. `OPTIMISTIC_FORCE_INCREMENT`는 엔티티를 수정하지 않아도 버전 증가를 요청하며, 실제 증가 시점은 구현체에 따라 달라질 수 있다. 이에 대해서는 [jakarta-persistence-spec-3.2](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#a2084) 해당 명세에서 내용의 정확성을 직접 확인하였다.
- 아직 확인해보지 않은 것: 직접 Hibernate DB 조합에서 조회만 했을 때 어떤 SQL를 통해서 언제 검사하는지는 직접 실행해보지는 않았다.
- 학습 자료: 김영한, 『자바 ORM 표준 JPA 프로그래밍』 16장, GPT와의 질의응답, [jakarta-persistence-spec-3.2](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#a2084)