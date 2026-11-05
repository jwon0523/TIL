### try-with-resources는 원래 예외를 어떻게 보존할까?

#### 학습한 내용

작업 중 예외가 발생하고 자원을 닫는 중에도 예외가 나면, 호출자는 어떤 예외를 받게 될까?

```java
public static void main(String[] args) {  
    try {  
        logic();  
    } catch (CloseException e) {  
        System.out.println("CloseException 예외 처리");  
        e.printStackTrace();  
    } catch (CallException e) {  
        System.out.println("CallException 예외 처리");  
        e.printStackTrace();  
    }  
}

private static void logic() throws CallException, CloseException{  
    ResourceV1 resource1 = null;  
    ResourceV1 resource2 = null;  
  
    try {  
        resource1= new ResourceV1("resource1");  
        resource2 = new ResourceV1("resource2");  
  
        resource1.call();  
        resource2.callEx();  
    } catch (CallException e) {  
        System.out.println("ex: " + e);  
        throw e;  
    } finally {  
        if (resource2 != null) {            
            resource2.closeEx();  
        }  
  
        if (resource1 != null) {  
            resource1.closeEx(); // 이 코드는 호출이 안됨  
        }  
    }  
}
```
위 코드에서 `resource2.callEx()`가 던진 `CallException`은 `logic()`의 `catch`에서 한 번 잡혀 다시 던져진다. 그런데 `finally`에서 `resource2.closeEx()`도 `CloseException`을 던지면서 그 아래의 `resource1.closeEx()`는 호출되지 않는다. 결국 실행 중 `main()`까지 전파되는 예외는 `CloseException`이다. `main()`에서 잡은 예외만 보면 작업 중에 발생한 `CallException`을 놓칠 수 있다.
그래서 finally 블럭 내 코드를 아래와 같이 수정해볼 수 있다.
```java
...
finally {  
    if (resource2 != null) {  
        try {  
            resource2.closeEx();  
        } catch (CloseException e) {  
            // close()에서 발생한 예외는 버린다. 필요한면 로깅 정도만.  
            System.out.println("close ex" + e);  
        }  
    }  
  
    if (resource1 != null) {  
        try {  
            resource1.closeEx(); // 이제 호출됨  
        } catch (CloseException e) {  
            System.out.println("close ex" + e);  
        }  
  
    }  
}
```
자원 정리하는 메서드를 호출할 때 try-catch로 감싸고, CloseException은 로그 정도만 남기고 버리는 것이다. 어차피 개발자가 디버깅할 때 자원 정리에서 발생되는 예외는 로그로 출력하여 인지할 수 있게만 하면 되기 때문이다.
이로 인해 resource2 자원 정리 도중에 예외가 발생하여도 resource1 자원도 정리할 수 있게 되었다. 그리고 자원 정리 시점에 발생한 예외는 바로 처리하였기 때문에 핵심 예외인 CallException이 밖으러 나갈 수 있게 된다.
위 코드는 자원 정리와 핵심 예외를 가리는 문제를 모두 해결했지만 코드가 너무 지저분하다. 이건 눈 감고 넘어갈 수 있어도 아래와 같은 문제들이 여전히 발생한다.

- resource 변수를 선언하면서 동시에 할당할 수 없음(try, finally 코드 블록과 변수 스코프가 다른 문제)
- 이 예제에서는 `catch`를 실행한 뒤 `finally`에서 자원을 닫는다.
- 개발자가 실수로 close()를 호출하지 않을 수 있다.(코드가 지저분할수록 더 가능성 높음)
- 개발자가 close() 호출 순서를 실수(자원을 생성한 순서와 반대로 닫지 않을 경우)

이러한 문제를 해결하기 위해 등장한 것이 `try-with-resources` 구문이다. 이 예제의 `ResourceV2`는 `AutoCloseable`을 구현하므로 자원을 정리할 때 `close()`가 자동으로 호출된다.
```java
private static void logic() throws CallException, CloseException{  
    try (ResourceV2 resource1 = new ResourceV2("resource1");  
         ResourceV2 resource2 = new ResourceV2("resource2")) {

        resource1.call();
        resource2.callEx(); // CallException  
    } catch (CallException e) {  
        System.out.println("ex: " + e);  
        throw e;  
    }  
}
```
코드를 보면 알 수 있듯이 굉장히 코드가 깔끔해졌다. 이것 외에도 앞서 발생했던 문제를 해결해준다. 강의에서 얘기한 `try-with-resources`의 장점을 정리하면 아래와 같다.

- 자원 정리 누락 방지. 초기화된 자원 중 `null`이 아닌 자원마다 `close()`를 호출한다. 한 자원을 닫는 중에 예외가 발생해도 나머지 자원의 `close()`를 호출한다.
- 코드 간결성 및 가독성 향상: 명시적은 close() 호출이 필요 없어 코드가 더 간결하고 읽기 쉬워진다.
- 스코프 범위 한정: 예를 들어 리소스로 사용되는 resource1, resource2 변수의 스코프가 try 블록 안으로 할당된다.
- 자원 정리 시점. `try` 블록이 끝나면 같은 구문의 `catch`에 진입하기 전에 `close()`를 호출한다.
- 자원 정리 순서: 개발자가 명시하지 않아도 자동으로 먼저 선언한 자원을 나중에 정리한다. 
- 부가 예외 포함: Suppressed 를 통해 핵심 예외를 가리지 않게 한다.

부가 예외 포함하는 것에 대해 더 자세히 설명해보면 위 코드의 실행결과를 먼저 보면 알 수 있다.
```
resource1 call
resource2 callEx
resource2 close
resource1 close
ex: network.tcp.autocloesable.CallException: resource2 ex
CallException 예외 처리
suppressedEx = network.tcp.autocloesable.CloseException: resource2 ex
suppressedEx = network.tcp.autocloesable.CloseException: resource1 ex
network.tcp.autocloesable.CallException: resource2 ex
	at network.tcp.autocloesable.ResourceV2.callEx(ResourceV2.java:17)
	at network.tcp.autocloesable.ResourceCloseMainV4.logic(ResourceCloseMainV4.java:28)
	at network.tcp.autocloesable.ResourceCloseMainV4.main(ResourceCloseMainV4.java:7)
	Suppressed: network.tcp.autocloesable.CloseException: resource2 ex
		at network.tcp.autocloesable.ResourceV2.close(ResourceV2.java:23)
		at network.tcp.autocloesable.ResourceCloseMainV4.logic(ResourceCloseMainV4.java:24)
		... 1 more
	Suppressed: network.tcp.autocloesable.CloseException: resource1 ex
		at network.tcp.autocloesable.ResourceV2.close(ResourceV2.java:23)
		at network.tcp.autocloesable.ResourceCloseMainV4.logic(ResourceCloseMainV4.java:24)
		... 1 more

Process finished with exit code 0

```

해당 로그를 보면 resource 1, 2를 모두 call하고 예외 발생시 바로 자원을 close 하는 것을 확인할 수 있다. 자원 정리 중 예외가 발생해도 밖으로 던지는건 핵심 예외인 것도 확인할 수 있다.
여기서 `Suppressed: network.tcp.autocloesable.CloseException: resource2 ex` 라는 부분을 확인할 수 있는데 이게 바로 핵심 예외를 가리지 않기 위해 `try-with-resources`가 처리하는 부분이다. 자원 정리 중 발생한 `CloseException`은 전파되는 `CallException`에 억제된 예외로 추가되고, `e.getSuppressed()`로 확인할 수 있다.

정리하면, 작업과 자원 정리에서 모두 예외가 발생하면 작업 중 발생한 예외가 전파되고, 자원 정리 중 발생한 예외도 필요하면 확인할 수 있다.
```java
public static void main(String[] args) {  
    try {  
        logic();  
    } catch (CallException e) {  
        System.out.println("CallException 예외 처리");  
  
        Throwable[] suppressed = e.getSuppressed();  
        for (Throwable throwable : suppressed) {  
            System.out.println("suppressedEx = " + throwable);  
        }  
  
        e.printStackTrace();  
    } catch (CloseException e) {  
        System.out.println("CloseException 예외 처리");  
        e.printStackTrace();  
    }  
}
```

#### 느낀점
`try-with-resources` 문법에 대해서는 알고 있었지만, `catch`에 진입하기 전에 자원 정리를 먼저 수행하고, 무엇보다 작업 중 발생한 예외에 자원 정리 중 발생한 예외를 함께 남긴다는 점은 처음 알았다. 이처럼 이미 알고 있는 개념이라 해서 더 알아보려 하지 않고 내가 모르는 건 뭐가 있을까 하는 마인드로 학습을 하니 같은 개념에 대해 더 깊은 학습을 할 수 있게 되는거 같다.
#### 학습 자료
김영한, 「자바 고급편 2」, 인프런