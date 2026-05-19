## N+1 문제
### 정의
- ORM 기술에서 특정 객체를 대상으로 수행한 쿼리가 해당 객체가 가지고 있는 연관관계 또한 조회하게 되면서 N번의 추가적인 쿼리가 발생하는 문제를 말한다
- 즉, 한 번의 쿼리로 N개의 결과를 가져온 후 각 결과마다 추가 쿼리를 N번 실행하는 문제
### 실습 프로젝트
#### N+1 문제 재현 쿼리문(장바구니 목록 기반 상품 정보 조회)
```sql
-- 1번: 장바구니 목록 조회
SELECT * FROM carts WHERE customer_id = 1;
-- 결과: 5행 (cart_id: 1, 2, 3, 4, 5)

-- N번: 각 장바구니 항목마다 상품 정보 따로 조회
-- 총 6번 (1 + 5) 쿼리 실행
SELECT * FROM products WHERE product_id = 1; -- cart_id 1번
SELECT * FROM products WHERE product_id = 3; -- cart_id 2번
SELECT * FROM products WHERE product_id = 2; -- cart_id 3번
SELECT * FROM products WHERE product_id = 5; -- cart_id 4번
SELECT * FROM products WHERE product_id = 4; -- cart_id 5번
```

#### `JOIN`을 활용한 조회 방법
```sql
-- 1번으로 끝
-- 총 1번 쿼리 실행
SELECT
    ca.cart_id,
    ca.customer_id,
    c.name AS customer_name,
    p.name AS product_name,
    p.price,
    ca.quantity,
    p.price * ca.quantity AS total_price
FROM carts ca
INNER JOIN customers c ON ca.customer_id = c.customer_id
INNER JOIN products p ON ca.product_id = p.product_id
WHERE ca.customer_id = 1;
```
- JDBCTemplate에서는 구현할 수 있지만 구현 방법론에서 문제가 있다고 판단, 단순 쿼리문을 활용해 검증
  - N+1 문제를 의도적으로 만들어야 함
- `JOIN`은 단순히 "여러 테이블을 합치기 위해"가 아닌, "N+1 문제를 예방하기 위해"라는 관점으로 접근해봄

## `LEFT JOIN`
### 실습 목적
- `INNER JOIN` : 양쪽 다 있는 것 (교집합)
- `LEFT JOIN` : 왼쪽 테이블 기준, 오른쪽 테이블에 없어도 포함

-> `LEFT JOIN`은 왼쪽 테이블 기준으로 모든 행을 포함 / 오른쪽 테이블에 매칭되는 행이 없으면 NULL로 채워진다

### 실습 내용
장바구니에 상품을 담지 않은 고객 조회 -> 상품 구매 촉진을 위한 상품 구매 독려 대상 고객
- `customers LEFT JOIN carts`
- `WHERE ca.cart_id IS NULL`

#### Q1. `NOT IN`으로도 같은 결과를 낼 수 있는데 왜 LEFT JOIN을 사용할까?

```sql
-- NOT IN
SELECT customer_id, name, email
FROM customers
WHERE customer_id NOT IN(
 SELECT customer_id FROM carts
);

-- LEFT JOIN
SELECT c.customer_id, c.name, c.email
FROM customers c
LEFT JOIN carts ca ON c.customer_id = ca.customer_id
WHERE ca.cart_id IS NULL;
```
- 데이터가 많아질수록 NOT IN은 서브쿼리 전체를 매번 실행한다
- `LEFT JOIN` 이 성능상 유리한 경우가 많다
   - 단, 서브쿼리에 `NULL`이 있으면 `NOT IN`은 결과가 달라질 수 있다

## 좋은 API 설계
### 좋은 API 설계
- 클라이언트가 예측 가능하게 사용할 수 있고, 서버 내부 변경에 영향받지 않으며, 시스템이 성장해도 무너지지 않는 계약을 만드는 것

### 예시
```
❌ POST /getUserById
❌ POST /createUser
❌ GET  /deleteUser?id=1

✅ GET    /users/{id}
✅ POST   /users
✅ DELETE /users/{id}
✅ GET    /users/{id}/orders
```
- URL은 동작이 아닌 **자원**을 표현해야 한다. HTTP 메서드가 동작을 담당하기 때문
- 자원 간 관계도 URL 계층으로 자연스럽게 드러난다 (`/users/{id}/orders`)

#### HTTP 표준
- 좋은 API는 HTTP 스펙을 거스르지 않는다
- 즉, 메서드의 의미를 지킨다
  - `GET` : 조회, 멱등(idempotent)
  - `POST` : 생성, 비멱등
  - `PUT` : 전체 교체, 멱등
  - `PATCH` : 부분 수정
  - `DELETE` : 삭제, 멱등

#### 일관성 있는 응답 구조
- 클라이언트가 한 번 파싱 로직을 설계하면, 모든 엔드포인트에 재사용할 수 있어야 한다

#### 페이지네이션, 정렬, 필터링 표준화
```
GET /users?page=0&size=20&sort=createdAt,desc&status=ACTIVE
```
- 대규모 데이터에서는 offset 기반보다 cursor 기반 페이지네이션이 안정적이다
  - offset은 데이터가 중간에 삽입/삭제되면 결과가 흔들리고, 깊은 페이지에서 성능이 급격히 나빠짐

#### 도메인 모델과 API 모델의 분리 (DTO)
Entity를 그대로 응답으로 내려보내면 안된다. 
- 민감 필드(`password`, `internalNote`)가 노출될 수 있다
- DB 스키마 변경이 곧 API 변경이 되어버린다
- JPA 양방향 연관관계가 순환 참조 직렬화 문제를 일으킨다
- 클라이언트마다 필요한 필드가 다를 수 있다

```java
// Cart (Entity)
public class Cart {
    private Integer cartId;
    private Integer customerId;
    private Integer productId;
    private Integer price;
    private Integer quantity;
    private LocalDateTime createdAt;
}

// CartResponseDTO
public class CartResponseDTO {
    private Integer cartId;
    private Integer customerId;
    private String customerName;
    private Integer productId;
    private String productName;
    private Integer productPrice;
    private Integer cartQuantity;
    private Integer totalPrice;
}
```
- DTO 분리를 통해 도메인 객체를 오염시키지 않고, 입력 및 출력이 비대칭인 경우 자연스럽게 표현됨

#### 요약정리
- 좋은 백엔드 API는 결국 **예측 가능성(Predictability), 일관성(Consistency), 견고함(Robustness)** 이 세 가지로 수렴한다
- 즉, 클라이언트 개발자가 문서를 한 번 읽고 다음 엔드포인트의 동작을 미리 짐작하고, 운영자가 로그만 보고도 무슨 일이 일어났는 지 알 수 있도록 설계하는 것이 좋은 API 설계라고 생각한다