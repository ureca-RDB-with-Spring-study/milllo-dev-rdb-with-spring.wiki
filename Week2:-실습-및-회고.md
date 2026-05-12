## N+1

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
