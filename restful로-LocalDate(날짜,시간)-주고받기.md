결론 : 
```
Responst (서버 -> 클라이언트) 로 전달할 때에는 @JsonFormat 을 사용,

Request(클라이언트 -> 서버)로 전달할 때는 @DateTimeFormat 을 사용한다
```

## (서버 -> 클라이언트) @JsonFormat 썼을 때
```java
    ...
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd", timezone = "Asia/Seoul")
    private LocalDate birthDay;

    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss", timezone = "Asia/Seoul")
    private LocalDateTime registDate;  // --> 날짜와 시간사이에 있는 T는 공백대신이다.

    public HelloDTO3(Long customerId, String customerName, String cellPhone, LocalDate birthDay, LocalDateTime registDate) {
        this.customerId = customerId;
        this.customerName = customerName;
        this.cellPhone = cellPhone;
        this.birthDay = birthDay;
        this.registDate = registDate;
    }
```

## (클라이언트->서버) 날짜형 String을 LocalDateTime 으로 받기
### dto 
```java
@Getter @Setter
@NoArgsConstructor
public class HelloDTO4 {

    private Long customerId;

    private String customerName;

    @DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")
    private LocalDateTime registDateTime;

    public HelloDTO4(Long customerId, String customerName, LocalDateTime registDateTime) {
        this.customerId = customerId;
        this.customerName = customerName;
        this.registDateTime = registDateTime;
    }
}
```
### 컨트롤러
```java
@RestController
public class HelloController {

    @GetMapping("/hello4")
    public HelloDTO4 hello4(HelloDTO4 helloDTO4) {
        System.out.println(helloDTO4);
        return helloDTO4;
    }
}
```
### 테스트 결과
```
get으로 전달 : /hello4?customerId=10&customerName=장만월&registDateTime=2019-12-14T06:34:20"
결과 : {"customerId":10,"customerName":"장만월","registDateTime":"2019-12-14T06:34:20"}
```
> 정리 한 원글: https://m.blog.naver.com/PostView.nhn?blogId=varkiry05&logNo=221736856257&proxyReferer=https%3A%2F%2Fwww.google.com%2F