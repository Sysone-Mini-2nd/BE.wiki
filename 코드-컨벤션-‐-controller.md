# 공통 응답 객체 (`ApiResponse`) 사용

```java
@PostMapping("")
public ApiResponse<OrderResponseDto> createOrder(@RequestBody @Valid OrderCreateRequestDto requestDto) {
    OrderResponseDto responseDto = orderService.createOrder(requestDto);

    return ApiResponse.ok(201, responseDto, "상품 주문 성공")    
}
return ApiResponse.ok(200, responseDto, "주문 조회 성공"); //응답 성공
return ApiResponse.ok("주문 취소 성공"); //반환할 데이터 없을때

```