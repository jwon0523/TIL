## Spring MVC에서 폼 검증 오류는 어떻게 처리될까?
### 배경
> 해당 내용은 인프런 스프링 강의 MVC 2편 중 Validation에 대해 학습한 내용을 정리하고 추가 궁금점과 느낀점에 대해 작성한 글입니다.

상품 등록 폼에서 상품명을 입력하지 않거나 가격, 수량이 허용 범위를 벗어나면 서버에서 검증하고 저장에 실패하도록 해야 한다. 이때 단순히 실패했다는 사실만을 알려주는 것이 아니라 어떤 사유로 실패하였고, 어떤 값을 수정해야 하는지를 사용자에게 친절히 알려줘야 한다.

비탈리 프리드먼(Vitaly Friedman)은 웹 디자인과 개발을 다루는 스매싱 매거진(Smashing Magazine)의 공동 창립자이자 UX 디자이너다. 그는 〈Designing Better Error Messages UX〉에서 사용자가 입력 오류를 쉽게 발견하고 고칠 수 있도록, 어떤 값을 어떻게 수정해야 하는지 안내하는 오류 메시지 작성법과 메시지를 보여줄 위치를 다뤘다.

예를 들어, 상품을 저장하는 과정에서 검증에 실패했다고 가정해보겠다.

![상품 등록 검증에 실패하면 모델에 오류를 담아 등록 폼으로 돌아가는 흐름](images/spring-mvc-form-validation-failure.png)

이렇게 검증이 실패한 경우에는 검증 오류를 모델에 담아 상품 등록 폼으로 돌아간다. 그래야 사용자가 어떤 값을 수정해야 하는지 확인하고 다시 등록할 수 있다.

이러한 검증 관련을 담당하는 Spring Bean Validation이 있지만, 해당 강의에서는 Bean Validation을 소개하기에 앞서 직접 검증 로직을 구성해보고 분리해보며 어떤 원리로 검증이 되는지 설명하였는데, 이를 내가 이해한 것을 토대로 나의 언어로 정리해 보겠다.

폼에서 직접 등록한 오류와 `@Valid`가 찾아낸 오류는 어떻게 같은 `BindingResult`에 담기는지도 궁금해서, `@RequestBody`를 처리하는 코드까지 따라가봤다.

아래는 상품 등록을 검증하는 코드이다.
```java
@Slf4j  
@Controller  
@RequestMapping("/validation/v1/items")  
@RequiredArgsConstructor  
public class ValidationItemControllerV1 {  
  
    private final ItemRepository itemRepository;  
  
    @PostMapping("/add")  
    public String addItem(@ModelAttribute Item item, RedirectAttributes redirectAttributes, Model model) {  
  
        Map<String, String> errors = new HashMap<>();  
  
        //검증 로직  
        if (!StringUtils.hasText(item.getItemName())) {  
            errors.put("itemName", "상품 이름은 필수입니다.");  
        }  
        if (item.getPrice() == null || item.getPrice() < 1000 || item.getPrice() > 1000000) {  
            errors.put("price", "가격은 1,000원 이상이거나 1,000,000원 까지 허용합니다.");  
        }  
        if (item.getQuantity() == null || item.getQuantity() > 9999) {  
            errors.put("quantity", "수량은 최대 9,999까지 허용합니다.");  
        }  
  
        // 특정 필드가 아닌 복합 룰 검증  
        if (item.getPrice() != null && item.getQuantity() != null) {  
            long resultPrice = (long) item.getPrice() * item.getQuantity();  
            if (resultPrice < 10000) {  
                errors.put("globalError", "가격 * 수량의 합은 10,000원 이상이어야 합니다. 현재 값 = " + resultPrice);  
            }  
        }  
  
        if (hasError(errors)) {  
            log.info("errors={}", errors);  
            model.addAttribute("errors", errors);  
            return "validation/v1/addForm";  
        }  
  
        //성공 로직  
        Item savedItem = itemRepository.save(item);  
        redirectAttributes.addAttribute("itemId", savedItem.getId());  
        redirectAttributes.addAttribute("status", true);  
        return "redirect:/validation/v1/items/{itemId}";  
    }
    
    private boolean hasError(Map<String, String> errors) {  
	    return !errors.isEmpty();  
    }
}
```
위 코드는 검증시 오류가 발생하면 errors에 담아둔다. 이때 key를 통하여 어떤 오류가 발생했는지 구분하는데, key를 통하여 에러 메시지를 가져오는건 Thymeleaf 로 작성한 html 코드에서 진행한다. 여기에서는 생략한다.

방금 작성한 코드에서는 `@ModelAttribute`로 요청 값을 바인딩하고, 검증 조건은 직접 작성해서 오류 메시지를 `Map`에 담았다. 이번에는 스프링에서 제공하는 기능을 활용하여 검증을 진행해 보겠다.

#### BindingResult
BindingResult는 `@ModelAttribute` 객체에 대한 바인딩 정보를 가지고 있다.
```java
@PostMapping("/add")  
public String addItemV1(@ModelAttribute Item item, BindingResult bindingResult, RedirectAttributes redirectAttributes, Model model) {  

	//검증 로직  
	if (!StringUtils.hasText(item.getItemName())) {  
		bindingResult.addError(new FieldError("item", "itemName", "상품 이름은 필수입니다."));  
	}  
	if (item.getPrice() == null || item.getPrice() < 1000 || item.getPrice() > 1000000) {  
		bindingResult.addError(new FieldError("item", "price", "가격은 1,000원 이상이거나 1,000,000원 까지 허용합니다."));  
	}  
	if (item.getQuantity() == null || item.getQuantity() > 9999) {  
		bindingResult.addError(new FieldError("item", "quantity", "수량은 최대 9,999까지 허용합니다."));  
	}  

	// 특정 필드가 아닌 복합 룰 검증  
	if (item.getPrice() != null && item.getQuantity() != null) {  
		long resultPrice = (long) item.getPrice() * item.getQuantity();  
		if (resultPrice < 10000) {  
			bindingResult.addError(new ObjectError("item", "가격 * 수량의 합은 10,000원 이상이어야 합니다. 현재 값 = " + resultPrice));  
		}  
	}  

	if (bindingResult.hasErrors()) {  
		log.info("errors={}", bindingResult);  
		return "validation/v2/addForm";  
	}  

	//성공 로직  
	Item savedItem = itemRepository.save(item);  
	redirectAttributes.addAttribute("itemId", savedItem.getId());  
	redirectAttributes.addAttribute("status", true);  
	return "redirect:/validation/v2/items/{itemId}";  
}
```
필드에 오류가 있으면 `FieldError` 객체를 생성해서 bindingResult에 담아두면 된다. `FieldError` 생성자는 다음과 같다.
```java
public FieldError(String objectName, String field, String defaultMessage)
```
각 필드에 대한 사용 용도는 아래와 같다.

- ObjectName: `@ModelAttribute` 이름
- field: 오류가 발생한 이름
- defaultMessage: 오류 기본 메시지

BindingResult는 Errors를 상속한 인터페이스로 AbstractBindingResult가 이를 구현하고 있다.

![Errors를 확장하는 BindingResult 인터페이스](images/spring-binding-result-interface.png)

![BindingResult를 구현하는 AbstractBindingResult 클래스](images/spring-abstract-binding-result-class.png)

그리고 `bindingResult.addError(ObjectError error)`는 아래와 같이 구현되어 있다.

![addError가 오류 객체를 목록에 추가하는 코드](images/spring-binding-result-add-error.png)

```java
@Override  
public void addError(ObjectError error) {  
    this.errors.add(error);  
}
```
여기서 errors는 처음에 ArrayList로 첫 버전에서 HashMap으로 제작한 것과 유사한 형태이다.

참고로 BindingResult 파라미터의 위치는 `@ModelAttribute` 다음에 와야 한다. 강의에서는 이 부분에 대한 설명이 없었지만, 궁금해서 찾아봤다.

스프링 공식 문서에 따르면 컨트롤러에서 바인딩과 검증 오류를 확인하려면 `BindingResult`를 **대상 `@ModelAttribute` 파라미터 바로 뒤에** 선언해야 한다.

여러 객체가 함께 전달될 때 어떤 객체에서 발생한 오류인지 구분하기 위한 규칙이다. 실습에서 사용한 Spring 5.3에서는 바인딩이나 검증 중 오류가 발생했고 대상 파라미터 바로 뒤에 `BindingResult`가 없으면 `BindException`이 발생한다. 기본 MVC 예외 처리에서는 이 예외를 HTTP 400 응답으로 처리한다. 아래 Spring 7.1 공식 문서 캡처에서는 기본 예외로 `MethodArgumentNotValidException`을 안내하고 있다.

![검증 대상 파라미터 바로 뒤에 BindingResult를 선언하는 예시](images/spring-mvc-binding-result-parameter-order.png)

![Spring 7.1 공식 문서의 ModelAttribute 검증 예외 설명](images/spring-mvc-model-attribute-validation-exception.png)

더 깊게 파지는 않고, `@ModelAttribute`를 처리하는 리졸버가 바로 다음 파라미터를 확인해서 컨트롤러에서 오류를 처리할 수 있는지 판단한다고 이해했다.

`bindingResult.addError(ObjectError error)`로도 충분히 에러를 담을 수 있지만 중복이 많다. 이를 간결하게 사용할 수 있도록 `BindingResult는 rejectValue` 메서드를 제공한다. 

```java
  @PostMapping("/add")    public String addItemV3(@ModelAttribute Item item, BindingResult bindingResult, RedirectAttributes redirectAttributes, Model model) {  
  
	log.info("objectName={}", bindingResult.getObjectName());  
	log.info("target={}", bindingResult.getTarget());  
 
	if (bindingResult.hasErrors()) {  
		log.info("errors={}", bindingResult);  
		return "validation/v2/addForm";  
	}  

	//검증 로직        
	if (!StringUtils.hasText(item.getItemName())) {  
		bindingResult.rejectValue("itemName", "required");  
	}  

	if (item.getPrice() == null || item.getPrice() < 1000 || item.getPrice() > 1000000) {  
		bindingResult.rejectValue("price", "range", new Object[]{1000, 1000000}, null);  
	}  
	if (item.getQuantity() == null || item.getQuantity() > 9999) {  
		bindingResult.rejectValue("quantity", "max", new Object[]{9999}, null);  
	}  

	// 특정 필드가 아닌 복합 룰 검증  
	if (item.getPrice() != null && item.getQuantity() != null) {  
		long resultPrice = (long) item.getPrice() * item.getQuantity();  
		if (resultPrice < 10000) {  
			bindingResult.reject("totalPriceMin",  new Object[]{10000, resultPrice}, null);  
		}  
	}  

	if (bindingResult.hasErrors()) {
		log.info("errors={}", bindingResult);
		return "validation/v2/addForm";
	}

	//성공 로직  
	Item savedItem = itemRepository.save(item);  
	redirectAttributes.addAttribute("itemId", savedItem.getId());  
	redirectAttributes.addAttribute("status", true);  
	return "redirect:/validation/v2/items/{itemId}";  
}
```
반복되는 부분이 많이 줄어들고 코드의 가독성이 향상된 것을 볼 수 있다. 여기서는 `errors.properties`를 통해서 에러 메시지도 공통화하였다.

`rejectValue()`에 대해 간단하게 정리하면 다음과 같다.
```java
public void rejectValue(@Nullable String field, String errorCode, @Nullable Object[] errorArgs, @Nullable String defaultMessage)
```
- field: 오류 필드명
- errorCode: 오류 코드로 messageResolver를 위한 것이다.
- errorArgs: 오류 메시지에서 `{0}`, `{1}` 등을 순서대로 치환하기 위한 값이다.
- defaultMessage: 오류 메시지를 찾을 수 없을 때 사용하는 기본 메시지

여기서 BindingResult는 어떤 객체를 대상으로 검증하는지 알고 있기 때문에 ModelAttribute에 대한 정보는 포함하지 않는다.

#### MessageCodesResolver
앞에서 `bindingResult.rejectValue("itemName", "required")`를 호출했다. 이때 오류 코드로 `required`만 넘겼는데 어떻게 상품 이름에 해당하는 에러 메시지를 가져오는 걸까?

`MessageCodesResolver`는 오류 코드를 받아서 메시지를 찾을 때 사용할 코드들을 생성한다. 인터페이스로 되어 있고, 스프링에서는 기본적으로 `DefaultMessageCodesResolver`를 사용한다.
```java
MessageCodesResolver resolver = new DefaultMessageCodesResolver();
String[] codes = resolver.resolveMessageCodes("required", "item", "itemName", String.class);
```
위 코드처럼 대상 객체의 이름이 `item`이고 필드명과 타입이 각각 `itemName`, `String`이면 다음과 같은 순서로 코드가 생성된다.

1. `required.item.itemName`
2. `required.itemName`
3. `required.java.lang.String`
4. `required`

`rejectValue()`를 호출하면 내부에서 위와 같이 생성한 코드들을 순서대로 `FieldError`에 담아둔다. 객체 전체에 대한 오류는 `reject()`로 등록하는데, 위에서 사용한 `totalPriceMin`의 경우 `totalPriceMin.item`, `totalPriceMin` 순서로 생성해서 `ObjectError`에 담아둔다.

실습에서는 `application.properties`에 `spring.messages.basename=messages,errors`를 설정해서 `errors.properties`도 읽도록 했다. 예를 들어 `errors.properties`에 상품명에 대한 메시지와 공통 메시지가 아래와 같이 있다고 가정해보겠다.
```properties
required.item.itemName=상품 이름은 필수입니다.
required=필수 값을 입력해주세요.
```
타임리프에서 `th:errors`로 에러를 표시할 때는 `MessageSource`에서 위 순서대로 메시지를 찾아 처음으로 일치하는 문구를 출력한다. 이 경우에는 `required.item.itemName`이 있으므로 상품 이름에 대한 문구가 나온다. 해당 키를 지우면 다음 코드들을 차례로 확인하다가 `required`에 해당하는 공통 메시지를 출력한다.

이렇게 하면 필수 입력에 대한 공통 메시지를 여러 필드에서 재사용하고, 상품 이름처럼 구체적으로 안내하고 싶은 곳에만 메시지를 따로 작성할 수 있다.

#### 스프링이 직접 만든 오류 메시지 처리
앞에서는 `rejectValue()`로 오류 코드를 직접 넘겼다. 이번에는 상품 등록 폼에서 가격에 문자 `A`를 입력했다고 가정해보겠다.

스프링은 폼에서 넘어온 값을 `Item`의 `price`에 넣기 위해 `Integer`로 변환한다. 이때 `A`를 숫자로 변환할 수 없으므로 `typeMismatch`라는 오류 코드를 사용한다. `MessageCodesResolver`를 통해 다음 순서로 코드를 만들고, 이 코드들을 담은 `FieldError`를 `BindingResult`에 추가한다.

1. `typeMismatch.item.price`
2. `typeMismatch.price`
3. `typeMismatch.java.lang.Integer`
4. `typeMismatch`

위의 컨트롤러에서는 검증 로직에 들어가기 전에 `bindingResult.hasErrors()`를 확인한다. 이미 바인딩 과정에서 에러가 발생했기 때문에 여기서 상품 등록 폼으로 돌아간다.

위 코드에 해당하는 메시지를 등록해두지 않으면 타입 변환에 실패했다는 스프링의 기본 메시지가 화면에 나온다. 사용자가 어떤 값을 입력해야 하는지 알려주기 위해 `errors.properties`에 아래와 같이 메시지를 작성할 수 있다.
```properties
typeMismatch.java.lang.Integer=숫자를 입력해주세요.
typeMismatch=타입 오류입니다.
```
이 경우에는 `typeMismatch.java.lang.Integer`가 먼저 일치하므로 화면에 `숫자를 입력해주세요.`가 나온다. 더 구체적인 메시지를 찾지 못한 타입 오류에는 `typeMismatch`에 해당하는 공통 메시지를 사용한다. 가격에만 별도의 안내가 필요하다면 `typeMismatch.item.price`에 메시지를 추가하면 된다.
#### Validator 분리 1
앞에서 작성한 컨트롤러를 보면 상품을 저장하는 코드보다 검증 코드가 더 길다. 상품명, 가격, 수량을 검증하는 부분을 `ItemValidator`라는 클래스로 옮겨보겠다.

```java
@Component
public class ItemValidator implements Validator {

    @Override
    public boolean supports(Class<?> clazz) {
        return Item.class.isAssignableFrom(clazz);
    }

    @Override
    public void validate(Object target, Errors errors) {
        Item item = (Item) target;

        if (!StringUtils.hasText(item.getItemName())) {
            errors.rejectValue("itemName", "required");
        }
        if (item.getPrice() == null || item.getPrice() < 1000 || item.getPrice() > 1000000) {
            errors.rejectValue("price", "range", new Object[]{1000, 1000000}, null);
        }
        if (item.getQuantity() == null || item.getQuantity() > 9999) {
            errors.rejectValue("quantity", "max", new Object[]{9999}, null);
        }

        // 특정 필드가 아닌 복합 룰 검증
        if (item.getPrice() != null && item.getQuantity() != null) {
            long resultPrice = (long) item.getPrice() * item.getQuantity();
            if (resultPrice < 10000) {
                errors.reject("totalPriceMin", new Object[]{10000, resultPrice}, null);
            }
        }
    }
}
```
스프링에서 제공하는 `Validator`에는 두 가지 메서드가 있다.

- `supports()`는 이 검증기가 전달받은 타입을 검증할 수 있는지 확인한다. 위 코드에서는 `Item`과 그 하위 타입에 대해 `true`를 반환한다.
- `validate()`는 검증할 객체와 오류를 담을 `Errors`를 받는다. 앞에서 `BindingResult`가 `Errors`를 상속한다고 했는데, 그래서 컨트롤러에서 받은 `bindingResult`를 그대로 넘길 수 있다.

`addItemV5()`에서는 스프링 빈으로 주입받은 `ItemValidator`를 직접 호출한다.
```java
private final ItemValidator itemValidator;

@PostMapping("/add")  
public String addItemV5(@ModelAttribute Item item, BindingResult bindingResult, RedirectAttributes redirectAttributes, Model model) {  
  
    itemValidator.validate(item, bindingResult);  
   
    if (bindingResult.hasErrors()) {  
        log.info("errors={}", bindingResult);  
        return "validation/v2/addForm";  
    }  
  
    //성공 로직  
    Item savedItem = itemRepository.save(item);  
    redirectAttributes.addAttribute("itemId", savedItem.getId());  
    redirectAttributes.addAttribute("status", true);  
    return "redirect:/validation/v2/items/{itemId}";  
}
```
이제 컨트롤러에서는 검증 결과를 보고 등록 폼으로 돌아갈지 저장할지만 판단하면 된다. 검증 조건을 바꿀 때는 `ItemValidator`를 보면 되고, 다른 곳에서도 같은 상품 검증이 필요하면 이 클래스를 가져다 쓸 수 있다.

#### Validator 분리 2
앞에서는 컨트롤러 안에서 `itemValidator.validate()`를 호출했다. `WebDataBinder`에 검증기를 미리 등록해두면 스프링에서 검증까지 실행할 수 있다. `WebDataBinder`는 요청 값을 객체에 바인딩하고, 바인딩한 객체를 검증하는 역할도 한다.

```java
private final ItemValidator itemValidator;

@InitBinder
public void init(WebDataBinder dataBinder) {
    dataBinder.addValidators(itemValidator);
}

@PostMapping("/add")
public String addItemV6(@Validated @ModelAttribute Item item,
                        BindingResult bindingResult,
                        RedirectAttributes redirectAttributes) {
    if (bindingResult.hasErrors()) {
        log.info("errors={}", bindingResult);
        return "validation/v2/addForm";
    }

    // 성공 로직
    Item savedItem = itemRepository.save(item);
    redirectAttributes.addAttribute("itemId", savedItem.getId());
    redirectAttributes.addAttribute("status", true);
    return "redirect:/validation/v2/items/{itemId}";
}
```
스프링은 `@ModelAttribute`를 처리할 때 `WebDataBinder`를 만들고, `@InitBinder` 메서드를 호출해서 검증기를 등록한다. 이때 `addValidators()`에서 `supports(Item.class)`를 확인한다. 그다음 요청 값을 `item`에 바인딩하고, 파라미터에 `@Validated`가 붙어 있으므로 등록된 검증기의 `validate()`를 실행한다. 그래서 `addItemV6()`에 들어왔을 때는 바로 뒤의 `BindingResult`에서 바인딩 오류와 검증 오류를 확인할 수 있다.

컨트롤러에 작성한 `@InitBinder`는 해당 컨트롤러에 적용된다. MVC 전역에서 사용할 검증기는 `WebMvcConfigurer`의 `getValidator()`로 설정할 수 있는데, 여기에 `ItemValidator`를 지정하면 다음에 사용할 Bean Validation의 기본 검증기를 대체하게 된다. 그래서 이 실습에서는 `@InitBinder`로 등록해두었다.

참고로 `@Validated`는 스프링에서 제공하는 애노테이션이다. 강의에서 사용한 버전에서는 `spring-boot-starter-validation` 의존성을 추가하면 자바 표준인 `javax.validation.Valid`로도 검증을 요청할 수 있다.

#### Spring MVC에서 `@Valid`는 언제 실행될까?
앞에서는 `@ModelAttribute`에 `@Validated`를 붙이면 스프링이 검증기를 실행하는 것까지 봤다. 그러면 API에서 `@Valid @RequestBody`를 붙였을 때는 스프링의 어느 코드에서 검증이 실행될까? 컨트롤러에 들어왔을 때 `BindingResult`에 이미 오류가 들어 있다면, 어디에서 그 오류를 담아두는지도 궁금했다. 그래서 Spring Framework 6.2.0에서 `@RequestBody`를 처리하는 코드부터 따라가봤다.

![컨트롤러 호출 전에 @Valid가 실행되고, 검증 오류가 있으면 DTO 바로 뒤의 파라미터에 따라 컨트롤러 호출 또는 HTTP 400으로 이어지는 흐름](images/spring-mvc-request-body-validation.png)

##### DTO를 만든 다음 검증한다
`RequestMappingHandlerAdapter`가 컨트롤러 호출을 준비하면, `@RequestBody` 인자는 `RequestResponseBodyMethodProcessor.resolveArgument()`에서 처리한다. 이 메서드는 먼저 `HttpMessageConverter`에 요청 본문을 읽도록 맡긴다. JSON이 DTO로 변환되면 그 DTO를 대상으로 `WebDataBinder`를 만들고 `validateIfApplicable()`을 호출한다. [`resolveArgument()` 소스](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/RequestResponseBodyMethodProcessor.java#L146-L167)

![Spring 5.3.5의 RequestResponseBodyMethodProcessor.resolveArgument 구현](images/spring-mvc-5-3-5-request-body-resolve-argument.png)

*Spring 5.3.5의 `resolveArgument()` 구현*

```java
Object arg = readWithMessageConverters(webRequest, parameter, parameter.getNestedGenericParameterType());
// ...
WebDataBinder binder = binderFactory.createBinder(webRequest, arg, name, type);
if (arg != null) {
    validateIfApplicable(binder, parameter);
    // ...
}
```

여기서 `arg`는 이미 만들어진 DTO이다. `validateIfApplicable()` 안에서는 파라미터에 붙은 애노테이션을 훑다가 `@Valid`처럼 검증을 요청하는 애노테이션을 만나면 `binder.validate()`를 호출한다. 이렇게 따라가보면 **`@Valid` 검증은 컨트롤러 메서드가 실행되기 전에, 메서드에 넘길 인자를 만드는 과정에서 일어난다.** [`validateIfApplicable()` 소스](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/AbstractMessageConverterMethodArgumentResolver.java#L286-L295)

![Spring 5.3.5에서 검증 애노테이션을 확인하고 binder.validate를 호출하는 코드](images/spring-mvc-5-3-5-request-body-validate-if-applicable.png)

*Spring 5.3.5의 `validateIfApplicable()` 구현*

```java
Object[] validationHints = ValidationAnnotationUtils.determineValidationHints(ann);
if (validationHints != null) {
    binder.validate(validationHints);
    break;
}
```

`WebDataBinder`는 등록된 스프링 `Validator`에 DTO와 `BindingResult`를 같이 넘긴다. 앞에서 만든 `ItemValidator` 같은 검증기는 `errors.rejectValue()`로 여기에 오류를 기록할 수 있다. Bean Validation을 사용하는 경우에는 `SpringValidatorAdapter`가 검증 엔진에 DTO를 넘기고, 엔진이 돌려준 위반 사항을 받아서 기록한다. [`DataBinder.validate()` 소스](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-context/src/main/java/org/springframework/validation/DataBinder.java#L1348-L1361) · [`SpringValidatorAdapter.validate()` 소스](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-context/src/main/java/org/springframework/validation/beanvalidation/SpringValidatorAdapter.java#L102-L115)

##### `@NotBlank` 오류는 어떻게 `BindingResult`에 들어갈까?
상품 등록 요청에서 `name`에 `@NotBlank`가 붙어 있고, 요청 본문으로 `{"name":""}`을 보냈다고 가정해보겠다.

```java
record CreateItemRequest(@NotBlank String name) {}
```

JSON은 읽을 수 있으므로 `name`이 빈 문자열인 DTO가 만들어진다. 검증 엔진은 이 값이 `@NotBlank` 조건을 위반했다고 판단해서 `ConstraintViolation`을 반환한다. `SpringValidatorAdapter.processConstraintViolations()`는 이 위반에서 필드 경로 `name`과 기본 오류 코드 `NotBlank`를 얻는다. 그다음 `BindingResult`에서 메시지 코드 목록을 만들고, 거절된 값인 빈 문자열과 함께 `FieldError`에 담는다. [`processConstraintViolations()` 소스](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-context/src/main/java/org/springframework/validation/beanvalidation/SpringValidatorAdapter.java#L149-L174)

```java
String[] errorCodes = bindingResult.resolveMessageCodes(errorCode, field);
FieldError error = new ViolationFieldError(errors.getObjectName(), nestedField,
        rejectedValue, errorCodes, errorArgs, violation, this);
bindingResult.addError(error);
```

여기서 앞에 봤던 `MessageCodesResolver`와 연결된다. 앞에서는 `required`를 넣어 메시지 코드를 여러 개 만들었고, 여기서는 같은 방식으로 `NotBlank`에서 시작해 구체적인 메시지부터 찾을 수 있게 코드를 만든다. 마지막 줄에서 완성된 `FieldError`를 `BindingResult`에 추가한다.

검증 오류가 생기면 `resolveArgument()`는 DTO 바로 다음 파라미터가 `Errors` 타입인지 확인한다. 바로 뒤에 `BindingResult`를 선언하면 스프링은 이 결과를 모델에 담아두고, 다음 인자를 처리하는 `ErrorsMethodArgumentResolver`가 그 값을 꺼낸다. 그래서 컨트롤러에서 `bindingResult.getFieldError("name")`으로 방금 담긴 오류를 확인할 수 있다. [`ErrorsMethodArgumentResolver` 소스](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-web/src/main/java/org/springframework/web/method/annotation/ErrorsMethodArgumentResolver.java#L46-L69)

검증 오류가 있고 바로 다음에 오류를 받을 파라미터가 없으면 인자를 만드는 도중에 `MethodArgumentNotValidException`이 발생하고, 기본 설정에서는 HTTP 400으로 처리된다. 이 코드를 보니 앞에서 `BindingResult`의 위치가 중요하다고 했던 이유를 `@RequestBody`에서도 확인할 수 있었다. [다음 파라미터를 확인하는 코드](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/method/annotation/AbstractMessageConverterMethodArgumentResolver.java#L304-L309) · [기본 응답 상태 코드](https://github.com/spring-projects/spring-framework/blob/v6.2.0/spring-web/src/main/java/org/springframework/web/bind/MethodArgumentNotValidException.java#L68-L71)

### 느낀점
스프링에서 제공하는 기능을 적용해보면서 과거에 개발자들이 왜 메시지 코드에 이런 순서를 두었는지도 생각해볼 수 있었다. 

실제로 개발할때는 결국 Bean Validation을 사용해서 검증을 처리하겠지만, 위 과정들을 학습하면서 인사이트를 얻는게 중요하다고 생각하다. 상황이 달라져도 공통 메시지를 어디까지 사용하고, 어떤 경우에 구체적인 메시지를 따로 둘지에 대한 판단 기준이다.  Bean Validation을 사용할 때도 이를 생각하면서 개발한다면 제공되는 기능을 사용만 하는 개발자를 넘어서 원리를 이해하며 개발을 할 수 있을거 같다. 이러한 사고를 의식하고 개발하는게 AI 시대에서는 더 중요해질거 같다는게 나의 생각이다.

강의에서 소개한 내용보다 더 깊게 알아보면서 `@Valid`가 결국 처음에 if 문으로 검증을 처리했던 부분을 계층화 및 추상화를 통해 개발자가 사용하기 쉽게 만든 것임을 알 수 있었다. 

결국 복잡한 로직도 역할과 책임에 맞춰 분리하고, 이를 사용하기 쉽도록 개선하는 과정에서 추상화가 적극적으로 사용되는 것을 알 수 있었다. 단순함이 제일 어렵다고 하는 것처럼 나도 개발할 때 복잡한 로직을 이렇게 단순화하여 사용하기 쉽고 이해하기 쉬운 코드를 작성할 수 있도록 노력해야 됨을 한번 더 상기한다.

### 참고자료
- [Spring Framework 5.3.5 공식 문서의 `@ModelAttribute` 설명](https://docs.spring.io/spring-framework/docs/5.3.5/reference/html/web.html#mvc-ann-modelattrib-method-args)
- [Designing Better Error Messages UX](https://www.linkedin.com/pulse/designing-better-error-messages-ux-vitaly-friedman/)
- 김영한, [「스프링 MVC 2편 - 백엔드 웹 개발 핵심 기술」](https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-mvc-2), 인프런.
