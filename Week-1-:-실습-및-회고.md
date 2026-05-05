## JDBC CRUD API + 포스트맨

### 시행착오 및 요약
<img width="600" height="362" alt="스크린샷 2026-05-05 오후 2 50 49" src="https://github.com/user-attachments/assets/b482ed32-4e28-4205-b857-74f61823bc11" />

```plain text
error log : Cannot delete or update a parent row: a foreign key constraint fails
(`my_shop`.`orders`, CONSTRAINT `fk_orders_customers` FOREIGN KEY (`customer_id`) REFERENCES `customers` (`customer_id`))
```

- 문제: `DELETE` 회원 삭제 시 500 에러 발생
- 원인: `orders`테이블에 삭제하고자 하는 고객ID(customer_id)를 참조하는 주문 데이터가 존재하는데, 해당 고객 데이터를 삭제하려고 함
- 분석: 
  - 외래키 제약 조건이 데이터 정합성을 보장하고 있다
- 회고: 실무에서는 어떤 방식을 선택할까?
  - 일반적인 방법으로는 자식 데이터를 삭제한 후 진행하거나
  - `Service`레이어에서 데이터 삭제 순서를 보장할 것 같다

#### 만약 고객 정보만 삭제하고, 주문 데이터는 그대로 남겨서 판매량 같은 척도를 확인하고자 할 경우엔 어떻게 할까?
```sql
ALTER TABLE customers 
ADD COLUMN is_deleted BOOLEAN DEFAULT FALSE,
ADD COLUMN deleted_at DATETIME DEFAULT NULL;

-- 실제 DELETE 대신 UPDATE
UPDATE customers 
SET is_deleted = TRUE, deleted_at = NOW() 
WHERE customer_id = 1;

-- 고객 데이터 조회 시 필터링 진행
SELECT * FROM customers WHERE is_deleted = FALSE;

-- 고객 식별 정보 제거 및 업데이트
UPDATE customers 
SET name = '탈퇴한 회원',
    email = CONCAT('deleted_', customer_id, '@unknown.com'),
    password = 'DELETED',
    address = '알 수 없음',
    deleted_at = NOW()
WHERE customer_id = 1;
```
- (클로드에 따르면, 실제로 아닐 수 있음) Soft Delete 방식을 사용해 삭제 대신 삭제 여부 컬럼을 추가해, 플래그를 바꾸는 방식을 활용한다고 한다
- 개인정보보호법으로 인해 고객 식별 정보만 지우고 주문 데이터를 남긴다

#### 또 다른 의문점 : 만약 고객이 데이터 파기 요청을 한다면?
```sql
ALTER TABLE orders 
MODIFY customer_id INT NULL;

ALTER TABLE orders
ADD CONSTRAINT fk_orders_customers 
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
ON DELETE SET NULL;
```
- 고객 데이터 삭제되는 시점에 `orders`테이블의 외래키인 `customer_id`를 `NULL`로 바뀌도록 한다
- 위와 같이 테이블을 설정할 경우 고객 데이터 삭제 시 자동으로 `customer_id`가 `NULL`로 바뀌며, 판매량 집계는 `customer_id`가 없어도 가능해진다

## 집계 및 그룹핑
### SQL 실행순서
```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```
- `WHERE`은 **행 단위**필터 -> 집계 전
- `HAVING`은 **그룹 단위**필터 -> 집계 후
- `WHERE`절에 집계함수 사용하면 에러난다

### 실습
```sql
-- 에러: WHERE에 집계 함수 사용할 수 없음
SELECT customer_id, SUM(total_price)
FROM orders
WHERE SUM(total_price) >= 1000000
GROUP BY customer_id;

-- HAVING으로 해야 한다
SELECT customer_id, SUM(total_price)
FROM orders
GROUP BY customer_id
HAVING SUM(total_price) >= 1000000;
```

### 실습 : 효율적인 조회
#### case 1 : `HAVING`만 사용해보기
```sql
SELECT customer_id, COUNT(*) AS 주문건수
FROM orders
GROUP BY customer_id
HAVING customer_id = 1; -- 집계 후 필터링
-- orders 전체 스캔 -> GROUP BY로 전체 그룹화 -> HAVING으로 그룹 필터링
```

#### case 2 : `WHERE` + `HAVING`
```sql
SELECT customer_id, COUNT(*) AS 주문건수
FROM orders
WHERE product_id = 1 -- 집계 전 먼저 필터링
GROUP BY customer_id
HAVING COUNT(*) >= 1; -- 줄어든 데이터 기반 그룹 필터링 진행
```
