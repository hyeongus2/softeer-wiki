# SQL 정리

SQL은 DB에 "어떤 데이터를 보여 줘"라고 요청하는 언어다.
전부 외우지 않고, 1~8번은 직접 쓸 수 있게 익히고 9번의 함수는 필요할 때 찾아본다.

예시는 [W1M0](../missions/w1m0.md)에서 쓴 Northwind DB(SQLite)로 실행했고, 아래 표는 실제 결과다.

SQLite와 MySQL은 둘 다 데이터를 저장하고 SQL로 꺼내 쓰는 DB 프로그램이다. SQLite는 DB 파일 하나를 바로 읽고, MySQL은 서버를 켜 두고 접속해서 쓴다.
SQL에는 국제 표준이 있고 DB마다 조금씩 다르게 따른다. 그래서 기본 문법은 거의 같지만 일부 함수는 다르다(9번).

| 테이블 | 한 행의 뜻 | 주요 컬럼 |
|---|---|---|
| Customers | 고객 한 명 | CustomerID, CustomerName, City, Country |
| Products | 상품 한 개 | ProductID, ProductName, CategoryID, Price |
| Categories | 상품 분류 한 개 | CategoryID, CategoryName |
| Orders | 주문 한 건 | OrderID, CustomerID, EmployeeID, OrderDate |
| OrderDetails | 주문에 담긴 상품 한 줄 | OrderID, ProductID, Quantity |
| Employees | 직원 한 명 | EmployeeID, LastName |
| Suppliers | 공급사 한 곳 | SupplierID, SupplierName |

## 먼저 알아 둘 것: 쓰는 순서와 실행 순서

쓰는 순서는 정해져 있다. 필요 없는 줄은 뺀다.

```text
SELECT   보여 줄 열
FROM     표
JOIN     연결할 표
WHERE    행 조건
GROUP BY 묶을 기준
HAVING   묶은 결과의 조건
ORDER BY 정렬
LIMIT    줄 수
```

DB가 처리하는 순서는 다르다.

`FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

`WHERE`는 묶기 전에 처리되어서 `COUNT(*)` 같은 집계 결과를 조건으로 쓸 수 없다. 그래서 `HAVING`이 따로 있다.

## 꼭 알아야 하는 것

### 1. 열 고르기: SELECT, FROM, LIMIT

| 문법 | 하는 일 |
|---|---|
| `SELECT 열` | 보여 줄 열을 고른다. `*`는 모든 열 |
| `FROM 표` | 데이터를 가져올 표 |
| `LIMIT n` | n줄만 본다 |
| `AS 이름` | 결과 열에 별명을 붙인다 |
| `DISTINCT` | 중복된 값을 한 번만 보여 준다 |

```sql
SELECT CustomerName AS 고객, City AS 도시
FROM Customers
LIMIT 3;
```

| 고객 | 도시 |
|---|---|
| Alfreds Futterkiste | Berlin |
| Ana Trujillo Emparedados y helados | México D.F. |
| Antonio Moreno Taquería | México D.F. |

`ORDER BY`(3번)가 없으면 행의 순서가 정해지지 않는다. 그런 예시는 순서가 표와 다를 수 있고, 위처럼 `LIMIT`까지 쓰면 나오는 행도 다를 수 있다.

```sql
-- 카테고리 번호를 중복 없이 3개만
SELECT DISTINCT CategoryID
FROM Products
ORDER BY CategoryID
LIMIT 3;
```

| CategoryID |
|---|
| 1 |
| 2 |
| 3 |

### 2. 행 고르기: WHERE

| 조건 | 뜻 | 예 |
|---|---|---|
| `=`, `<>` | 같다, 다르다 | `Country = 'UK'` |
| `>`, `>=`, `<`, `<=` | 크기 비교 | `Price >= 50` |
| `AND`, `OR`, `NOT` | 그리고, 또는, 아니다 | `Price > 10 AND Price < 20` |
| `IN (...)` | 목록 중 하나 | `Country IN ('UK', 'Spain')` |
| `BETWEEN a AND b` | a 이상 b 이하 (양 끝 포함) | `Price BETWEEN 10 AND 30` |
| `LIKE` | 글자 패턴. `%`는 아무 글자 0개 이상, `_`는 한 글자 | `ProductName LIKE 'Ch%'` |
| `IS NULL`, `IS NOT NULL` | 값이 비었다, 비지 않았다 | `o.OrderID IS NULL` (6번 예시) |

```sql
-- 이름이 Ch로 시작하고 가격이 10~20인 상품
SELECT ProductName, Price
FROM Products
WHERE ProductName LIKE 'Ch%'
  AND Price BETWEEN 10 AND 20;
```

| ProductName | Price |
|---|---|
| Chais | 18 |
| Chang | 19 |
| Chartreuse verte | 18 |
| Chocolade | 12.75 |

SQLite의 `LIKE`는 영어 대소문자를 구분하지 않아서 `'ch%'`로 써도 결과가 같다. `=`는 구분한다.
MySQL은 기본 설정에서 `LIKE`와 `=` 둘 다 구분하지 않는다.

`AND`와 `OR`를 섞으면 `AND`가 먼저 계산된다. 헷갈리지 않게 괄호를 쓴다.

```sql
SELECT ProductName, CategoryID, Price
FROM Products
WHERE (CategoryID = 1 OR CategoryID = 2)
  AND Price > 40;
```

| ProductName | CategoryID | Price |
|---|---|---|
| Côte de Blaye | 1 | 263.5 |
| Ipoh Coffee | 1 | 46 |
| Vegie-spread | 2 | 43.9 |

### 3. 정렬: ORDER BY

`ASC`는 작은 것부터(기본값), `DESC`는 큰 것부터다. 기준을 여러 개 쓰면 앞의 값이 같을 때 다음 기준으로 정렬한다.

```sql
-- 비싼 순서로, 가격이 같으면 이름 순서로
SELECT ProductName, Price
FROM Products
WHERE CategoryID = 1
ORDER BY Price DESC, ProductName ASC
LIMIT 5;
```

| ProductName | Price |
|---|---|
| Côte de Blaye | 263.5 |
| Ipoh Coffee | 46 |
| Chang | 19 |
| Chais | 18 |
| Chartreuse verte | 18 |

### 4. 집계 함수: COUNT, SUM, AVG, MIN, MAX

여러 행을 계산해서 값 하나로 만든다.

| 함수 | 하는 일 |
|---|---|
| `COUNT(*)` | 행의 개수 |
| `COUNT(열)` | 그 열이 `NULL`이 아닌 행의 개수 |
| `COUNT(DISTINCT 열)` | 중복과 `NULL`을 뺀 개수 |
| `SUM(열)`, `AVG(열)` | 합계, 평균 (`NULL`은 빼고 계산) |
| `MIN(열)`, `MAX(열)` | 가장 작은 값, 가장 큰 값 |

```sql
SELECT COUNT(*) AS 상품수,
       ROUND(AVG(Price), 2) AS 평균가격,
       MIN(Price) AS 최저가,
       MAX(Price) AS 최고가
FROM Products;
```

| 상품수 | 평균가격 | 최저가 | 최고가 |
|---|---|---|---|
| 77 | 28.87 | 2.5 | 263.5 |

```sql
SELECT COUNT(*) AS 고객수,
       COUNT(DISTINCT Country) AS 나라수
FROM Customers;
```

| 고객수 | 나라수 |
|---|---|
| 91 | 21 |

### 5. 묶어서 집계: GROUP BY, HAVING

`GROUP BY`는 값이 같은 행끼리 묶는다. "나라별", "월별"처럼 "~별"이 나오면 `GROUP BY`를 떠올린다.

| 문법 | 거르는 때 | 거르는 대상 |
|---|---|---|
| `WHERE` | 묶기 전 | 행 하나하나 |
| `HAVING` | 묶은 뒤 | 묶음 |

```sql
-- 10달러 이상인 상품만 세었을 때, 10개 이상인 카테고리
SELECT CategoryID, COUNT(*) AS 상품수
FROM Products
WHERE Price >= 10
GROUP BY CategoryID
HAVING COUNT(*) >= 10
ORDER BY 상품수 DESC, CategoryID;
```

| CategoryID | 상품수 |
|---|---|
| 2 | 12 |
| 3 | 11 |
| 1 | 10 |

`SELECT`에는 `GROUP BY`에 쓴 열과 집계 함수만 쓴다. 다른 열을 쓰면 묶음에서 어느 행의 값을 보여 줄지 정할 수 없다.

예를 들어 Austria 고객은 Ernst Handel과 Piccolo und mehr 두 명이다. `GROUP BY Country`로 묶으면 Austria는 한 줄이 되는데, `CustomerName`에 둘 중 누구를 쓸지 알 수 없다.
이때 SQLite는 오류 없이 한 명을 골라 보여 주고, MySQL은 기본 설정에서 오류를 낸다.

기준은 "한 묶음 안에서 이 값이 반드시 하나인가"다. MySQL에서 PK인 회원 번호로 묶으면 회원 이름은 그대로 써도 된다. 번호 하나에 이름이 하나뿐이기 때문이다.
반대로 이름으로 묶으면 동명이인의 데이터가 섞이므로, 사람별로 집계할 때는 번호로 묶는다.

### 6. 표 연결: JOIN

두 표를 같은 값(키)으로 연결한다.

| 종류 | 결과에 남는 행 |
|---|---|
| `JOIN` (`INNER JOIN`) | 양쪽에 짝이 있는 행만 |
| `LEFT JOIN` | 왼쪽 표는 전부. 짝이 없으면 오른쪽 열은 `NULL` |

```sql
-- 상품에 카테고리 이름 붙이기
SELECT p.ProductName, c.CategoryName
FROM Products p
JOIN Categories c ON p.CategoryID = c.CategoryID
ORDER BY p.ProductID
LIMIT 3;
```

| ProductName | CategoryName |
|---|---|
| Chais | Beverages |
| Chang | Beverages |
| Aniseed Syrup | Condiments |

`p`, `c`는 표의 별명이다. 두 표에 이름이 같은 열이 있어서 어느 표의 열인지 표시한다.

```sql
-- 직원별 주문 수. 주문이 없는 직원도 0으로 나온다
SELECT e.LastName, COUNT(o.OrderID) AS 주문수
FROM Employees e
LEFT JOIN Orders o ON e.EmployeeID = o.EmployeeID
GROUP BY e.EmployeeID, e.LastName
ORDER BY 주문수
LIMIT 3;
```

| LastName | 주문수 |
|---|---|
| West | 0 |
| Dodsworth | 6 |
| Buchanan | 11 |

여기서 `COUNT(*)`를 쓰면 West도 1이 된다. 짝이 없어도 행은 하나 남기 때문이다. 그 행의 `o.OrderID`는 `NULL`이라 `COUNT(o.OrderID)`로 세면 0이 된다.

`SUM`은 다르다. [W1M2](../missions/w1m2.md)의 `orders` 표로 회원별 총금액을 구할 때, 더할 값이 없으면 0이 아니라 `NULL`이 나오므로 `COALESCE(SUM(o.amount), 0)`으로 바꾼다.
`COUNT`에는 `COALESCE`를 쓰지 않는다. `COUNT(COALESCE(o.quantity, 0))`은 `NULL`을 0으로 바꿔서 세기 때문에 주문이 없어도 1이 된다.

```sql
-- 짝이 없는 것만 찾기: 주문을 한 건도 받지 않은 직원
SELECT e.LastName
FROM Employees e
LEFT JOIN Orders o ON e.EmployeeID = o.EmployeeID
WHERE o.OrderID IS NULL;
```

| LastName |
|---|
| West |

### 7. 조건과 중첩: CASE, 서브쿼리, WITH

`CASE`는 조건에 따라 다른 값을 만든다. 위에서부터 확인하고 처음 맞는 값을 쓴다.

```sql
SELECT CASE
         WHEN Price < 20 THEN '저가'
         WHEN Price < 50 THEN '중가'
         ELSE '고가'
       END AS 가격대,
       COUNT(*) AS 상품수
FROM Products
GROUP BY 가격대
ORDER BY 상품수 DESC;
```

| 가격대 | 상품수 |
|---|---|
| 저가 | 39 |
| 중가 | 31 |
| 고가 | 7 |

실행 순서로는 `GROUP BY`가 `SELECT`보다 먼저지만, SQLite와 MySQL은 `GROUP BY`에 `SELECT`의 별명(`가격대`)을 쓸 수 있게 해 준다. 안 되는 DB도 있다.

서브쿼리는 쿼리 안에 넣은 쿼리다. 안쪽 결과를 바깥쪽에서 쓴다.

```sql
-- 평균보다 비싼 상품 중 가장 싼 3개
SELECT ProductName, Price
FROM Products
WHERE Price > (SELECT AVG(Price) FROM Products)
ORDER BY Price
LIMIT 3;
```

| ProductName | Price |
|---|---|
| Uncle Bob's Organic Dried Pears | 30 |
| Ikura | 31 |
| Gumbär Gummibärchen | 31.23 |

`WITH`는 중간 결과에 이름을 붙인다. 이것을 CTE(Common Table Expression)라고 하고, 이름은 그 쿼리 안에서만 쓸 수 있다. 서브쿼리가 길어질 때 위에서 아래로 읽을 수 있다.

```sql
-- 주문별 상품 수량을 먼저 구하고, 그 평균을 구하기
WITH order_total AS (
    SELECT OrderID, SUM(Quantity) AS 수량
    FROM OrderDetails
    GROUP BY OrderID
)
SELECT COUNT(*) AS 주문수, ROUND(AVG(수량), 1) AS 주문당_평균수량
FROM order_total;
```

| 주문수 | 주문당_평균수량 |
|---|---|
| 196 | 65.0 |

### 8. 윈도우 함수: OVER

`GROUP BY`는 묶음마다 한 행만 남기지만, 윈도우 함수는 **행을 그대로 두고** 계산 결과를 옆에 붙인다.
예를 들어 `GROUP BY CategoryID`로 평균 가격을 구하면 카테고리 8줄만 남는다. `AVG(Price) OVER (PARTITION BY CategoryID)`를 쓰면 상품 77줄이 그대로 있고, 줄마다 카테고리 평균이 붙는다.

`OVER`는 윈도우 함수라는 표시다. 괄호 안에 어떤 행들을 보고 계산할지 쓰고, 이 행들의 범위를 윈도우(창)라고 한다.

- `PARTITION BY`: 어떤 기준으로 나눠서 계산할지
- `ORDER BY`: 그 안에서 어떤 순서로 계산할지
- `OVER ()`처럼 비우면 전체 행을 한 범위로 보고 계산한다

| 함수 | 하는 일 |
|---|---|
| `ROW_NUMBER()` | 값이 같아도 다른 번호 (1, 2, 3, 4) |
| `RANK()` | 같으면 같은 순위, 다음 순위는 건너뜀 (1, 2, 2, 4) |
| `DENSE_RANK()` | 같으면 같은 순위, 건너뛰지 않음 (1, 2, 2, 3) |
| `LAG(열)`, `LEAD(열)` | 앞 행, 뒤 행의 값 |
| `SUM(열) OVER (ORDER BY ...)` | 누적 합계 |

```sql
-- 음료(CategoryID = 1)를 비싼 순서로 순위 매기기
SELECT ProductName, Price,
       ROW_NUMBER() OVER (ORDER BY Price DESC, ProductName) AS row_num,
       RANK()       OVER (ORDER BY Price DESC) AS rank_num,
       DENSE_RANK() OVER (ORDER BY Price DESC) AS dense_num
FROM Products
WHERE CategoryID = 1
ORDER BY row_num
LIMIT 8;
```

| ProductName | Price | row_num | rank_num | dense_num |
|---|---|---|---|---|
| Côte de Blaye | 263.5 | 1 | 1 | 1 |
| Ipoh Coffee | 46 | 2 | 2 | 2 |
| Chang | 19 | 3 | 3 | 3 |
| Chais | 18 | 4 | 4 | 4 |
| Chartreuse verte | 18 | 5 | 4 | 4 |
| Lakkalikööri | 18 | 6 | 4 | 4 |
| Steeleye Stout | 18 | 7 | 4 | 4 |
| Outback Lager | 15 | 8 | 8 | 5 |

```sql
-- 카테고리마다 가장 비싼 상품 (앞의 3개 카테고리만)
SELECT CategoryID, ProductName, Price
FROM (
    SELECT CategoryID, ProductName, Price,
           RANK() OVER (PARTITION BY CategoryID ORDER BY Price DESC) AS 순위
    FROM Products
) AS ranked
WHERE 순위 = 1
ORDER BY CategoryID
LIMIT 3;
```

| CategoryID | ProductName | Price |
|---|---|---|
| 1 | Côte de Blaye | 263.5 |
| 2 | Vegie-spread | 43.9 |
| 3 | Sir Rodney's Marmalade | 81 |

윈도우 함수는 `WHERE`보다 나중에 계산되어서 `WHERE`에 바로 쓸 수 없다. 그래서 서브쿼리로 감싼 뒤 바깥에서 거른다.

```sql
-- 월별 주문 수, 지난달 주문 수, 누적 주문 수
WITH monthly AS (
    SELECT strftime('%Y-%m', OrderDate) AS 월, COUNT(*) AS 주문수
    FROM Orders
    GROUP BY 월
)
SELECT 월, 주문수,
       LAG(주문수) OVER (ORDER BY 월) AS 지난달,
       SUM(주문수) OVER (ORDER BY 월) AS 누적
FROM monthly
ORDER BY 월
LIMIT 4;
```

| 월 | 주문수 | 지난달 | 누적 |
|---|---|---|---|
| 1996-07 | 22 | NULL | 22 |
| 1996-08 | 25 | 22 | 47 |
| 1996-09 | 23 | 25 | 70 |
| 1996-10 | 26 | 23 | 96 |

`strftime`은 SQLite 함수다. MySQL에서는 `DATE_FORMAT(OrderDate, '%Y-%m')`으로 쓴다.

## 알면 좋은 것

### 9. 자주 쓰는 함수

SQLite와 MySQL 8.4에서 모두 실행해 확인했다. 날짜 차이만 SQLite는 `2.0`, MySQL은 `2`로 나오고 나머지 결과는 같다.

| 종류 | 하는 일 | SQLite | 결과 | MySQL |
|---|---|---|---|---|
| 문자 | 앞뒤 공백 없애기 | `TRIM('  ab ')` | `ab` | `TRIM('  ab ')` |
| 문자 | 일부만 자르기 (첫 글자가 1번) | `SUBSTR('softeer', 1, 4)` | `soft` | `SUBSTRING('softeer', 1, 4)` |
| 문자 | 바꾸기 | `REPLACE('a-b', '-', '/')` | `a/b` | `REPLACE('a-b', '-', '/')` |
| 문자 | 대문자로 (소문자는 `LOWER`) | `UPPER('ab')` | `AB` | `UPPER('ab')` |
| 문자 | 글자 수 | `LENGTH('자전거')` | `3` | `CHAR_LENGTH('자전거')` |
| 문자 | 이어 붙이기 | `'a' \|\| 'b'` | `ab` | `CONCAT('a', 'b')` |
| 숫자 | 반올림 | `ROUND(3.14159, 2)` | `3.14` | `ROUND(3.14159, 2)` |
| 숫자 | 절댓값 | `ABS(-5)` | `5` | `ABS(-5)` |
| 숫자 | 나머지 | `7 % 3` | `1` | `7 % 3` |
| 날짜 | 연-월만 꺼내기 | `strftime('%Y-%m', '2026-12-29')` | `2026-12` | `DATE_FORMAT('2026-12-29', '%Y-%m')` |
| 날짜 | 7일 뒤 | `date('2026-12-29', '+7 days')` | `2027-01-05` | `DATE_ADD('2026-12-29', INTERVAL 7 DAY)` |
| 날짜 | 며칠 차이 | `julianday('2026-12-31') - julianday('2026-12-29')` | `2.0` | `DATEDIFF('2026-12-31', '2026-12-29')` |
| NULL | 비었으면 다른 값 | `COALESCE(NULL, '없음')` | `없음` | `COALESCE(NULL, '없음')` |
| NULL | 두 값이 같으면 NULL | `NULLIF(0, 0)` | `NULL` | `NULLIF(0, 0)` |
| 형 변환 | 글자를 정수로 | `CAST('12' AS INTEGER)` | `12` | `CAST('12' AS SIGNED)` |

이름이 같아도 뜻이 다른 것이 있다. MySQL의 `LENGTH`는 글자 수가 아니라 바이트 수이고, `||`는 기본 설정에서 이어 붙이기가 아니라 `OR`다.

```sql
-- 이름을 대문자로 바꾸고 글자 수 세기
SELECT UPPER(ProductName) AS 대문자, LENGTH(ProductName) AS 글자수
FROM Products
ORDER BY ProductID
LIMIT 2;
```

| 대문자 | 글자수 |
|---|---|
| CHAIS | 5 |
| CHANG | 5 |

### 10. 결과 합치기: UNION

두 쿼리의 결과를 위아래로 붙인다. 열의 개수가 같아야 한다.
`UNION`은 중복을 없애고, `UNION ALL`은 그대로 둔다.

```sql
SELECT '고객' AS 구분, COUNT(*) AS 수 FROM Customers
UNION ALL
SELECT '공급사', COUNT(*) FROM Suppliers;
```

| 구분 | 수 |
|---|---|
| 고객 | 91 |
| 공급사 | 29 |

### 11. 표를 만들고 고치기

조회(`SELECT`)와 달리 **데이터가 실제로 바뀐다.** 연습은 새 표를 만들어서 한다.

| 문법 | 하는 일 |
|---|---|
| `CREATE TABLE` | 표 만들기 |
| `INSERT INTO` | 행 추가 |
| `UPDATE ... SET` | 값 고치기 |
| `DELETE FROM` | 행 지우기 |
| `DROP TABLE` | 표 없애기 |

```sql
CREATE TABLE practice (id INTEGER PRIMARY KEY, name TEXT NOT NULL, score INTEGER);
INSERT INTO practice VALUES (1, '가', 70), (2, '나', 80), (3, '다', NULL);
UPDATE practice SET score = 75 WHERE id = 1;
DELETE FROM practice WHERE id = 2;
SELECT * FROM practice;
```

| id | name | score |
|---|---|---|
| 1 | 가 | 75 |
| 3 | 다 | NULL |

`UPDATE`와 `DELETE`에서 `WHERE`를 빼면 **모든 행**이 바뀌거나 지워진다. 같은 `WHERE`로 `SELECT`를 먼저 해서 대상을 확인한다.

타입, 제약조건, 외래키, 트랜잭션은 [MySQL](mysql.md)에 정리했다.

## SQLite와 MySQL

| | SQLite | MySQL |
|---|---|---|
| 서버 | 없음. 프로그램이 DB 파일을 직접 읽고 쓴다 | 서버가 계속 떠 있고 클라이언트가 접속한다 |
| 준비 | Python의 `sqlite3`로 바로 사용 | 설치, 계정, 포트 설정 필요 |
| 맞는 곳 | 실습, 앱 내부 저장소 | 여러 사용자가 동시에 쓰는 서비스 |

SQLite는 한 번에 하나의 쓰기만 처리해서, 동시에 쓰는 사용자가 많은 서비스에는 맞지 않는다.

## 자주 하는 실수

| 실수 | 바르게 |
|---|---|
| `WHERE OrderID = NULL` | `WHERE OrderID IS NULL`. `NULL`은 `=`로 비교할 수 없다 |
| `WHERE COUNT(*) >= 5` | `HAVING COUNT(*) >= 5` |
| `WHERE Country = "UK"` | `WHERE Country = 'UK'`. 문자열은 작은따옴표로 쓴다. 표준 SQL에서 큰따옴표는 열이나 표의 이름을 감싸는 기호다 |
| `LEFT JOIN` 뒤 `WHERE`에 오른쪽 표 조건 쓰기 | 짝이 없는 행이 사라진다. 조건을 `ON`에 쓴다. 짝이 없는 행을 찾는 `IS NULL`은 `WHERE`에 쓴다 |
| `ORDER BY` 없이 `LIMIT` | 어떤 행이 나올지 정해져 있지 않다 |
| `5 / 2` | SQLite에서는 `2`, MySQL에서는 `2.5000`. SQLite에서는 `5 / 2.0`으로 쓴다 |

## 참고
- [W3Schools SQL Tutorial](https://www.w3schools.com/sql/)
- [SQLite 내장 함수](https://www.sqlite.org/lang_corefunc.html), [SQLite 날짜 함수](https://www.sqlite.org/lang_datefunc.html)
- [MySQL 8.4 함수](https://dev.mysql.com/doc/refman/8.4/en/functions.html), [MySQL 8.4 대소문자 구분](https://dev.mysql.com/doc/refman/8.4/en/case-sensitivity.html), [MySQL 8.4 GROUP BY](https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html)

---
[목차로](../README.md)
