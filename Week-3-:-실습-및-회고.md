# Week 3 Subquery

## Q1. Subquery VS JOIN?
### 논제: 주체가 되는 테이블의 데이터가 방대할 경우 서브 쿼리와 조인 중 어떤 것을 사용해야 좋을까?
- 서브 쿼리는 메인 쿼리와 내부 쿼리가 있는 구조
  - 서브 쿼리의 경우 메인 쿼리의 `WHERE`절을 비교할 때마다 내부 쿼리가 실행돼, 조회하고자 하는 데이터가 방대할 경우 성능이 낮아질 수 밖에 없다.
- 조인은 여러 개의 쿼리를 필요로 하지 않는다
  - 조인은 2개 혹은 그 이상의 테이블을 연결하고, 연결한 테이블로부터 필요한 열을 조회할 수 있도록 한다
- 서브 쿼리를 조인으로 대체할 수 있는 경우 : 중첩 서브 쿼리(`WHERE`절에 서브쿼리를 사용하는 것 - 단일 행 / 복수 행)일 경우 대체할 수 있다
  - 복수 행일 경우 서브쿼리는 `IN` 또는 `NOT IN`, `EXISTS`, `NOT EXISTS` 연산자를 활용해 구현할 수 있다
  - 여기서 `EXISTS`는 상황에 따라 `JOIN`보다 수행 시간이 더 빠를 수 있다 -> `EXISTS`는 쿼리 포커싱이 다른 것 같다.(결과값이 아닌 존재 여부만 체크) 

### 실습 : 전체 상품 평균 가격 이상인 상품을 조회해보기
#### 서브쿼리

<img width="797" height="661" alt="스크린샷 2026-05-18 오후 7 22 30" src="https://github.com/user-attachments/assets/e6e7d2a0-0d8f-4f1f-9e01-f561c840b9c8" />

```java
public List<ProductResponseDto> findAboveAveragePrice() {
        String query = """
                SELECT
                    p.product_id,
                    p.name,
                    p.description,
                    p.price,
                    p.stock_quantity,
                    c.name AS category_name
                FROM products p
                INNER JOIN categories c ON p.category_id = c.category_id
                WHERE p.price >= (SELECT AVG(price) FROM products)
                """;
        return jdbcTemplate.query(query, productResponseDtoRowMapper);
    }
```
#### `JOIN`

<img width="796" height="659" alt="스크린샷 2026-05-18 오후 7 22 49" src="https://github.com/user-attachments/assets/82de908a-f3b7-4a49-80f4-7a69d8b4e65a" />

```java
public List<ProductResponseDto> findAvoveAveragePriceWithJoin() {
        String query = """
                SELECT
                    p.product_id,
                    p.name,
                    p.description,
                    p.price,
                    p.stock_quantity,
                    c.name AS category_name
                FROM products p
                INNER JOIN categories c ON p.category_id = c.category_id
                INNER JOIN (
                    SELECT AVG(price) AS avg_price FROM products
                ) avg_p ON p.price >= avg_p.avg_price
                """;
        return jdbcTemplate.query(query, productResponseDtoRowMapper);
    }
```

<img width="158" height="47" alt="스크린샷 2026-05-18 오후 7 23 53" src="https://github.com/user-attachments/assets/e5d1fbdb-d89c-4c29-b4d0-d931118f2ca2" />


- 10,000건의 상품 데이터를 기반으로 실 테스트를 진행해보니, 유의미한 시간 차이를 보이진 않는다
  - MySQL 옵티마이저가 캐싱해서 최적화를 진행한다고 한다
- 위 예시에서 `JOIN`의 경우 서브쿼리를 1번 실행해 임시 테이블을 생성 -> `AVG()`는 1번만 실행된다 -> 그 결과를 `JOIN`으로 활용
- 결론적으로, JOIN의 경우 여러 테이블의 데이터를 결합해야 하는 상황에서 선택하고, 서브쿼리의 경우 특정 조건을 필터링하거나 집계값을 활용할 때 적합할 것 같다. 