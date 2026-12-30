# MySQL

표를 설계하고, 파이썬에서 접속해 데이터를 안전하게 바꾸는 방법이다. 조회 문법은 [SQL 정리](sql.md)에 있다.

예시는 MySQL 8.4에서 실행했다. 실습 과정은 [W1M2](../missions/w1m2.md)에 있다.

## 표 만들기

컬럼마다 `이름 → 타입 → 제약조건` 순서로 쓴다. 제약조건끼리는 순서가 바뀌어도 된다.

```sql
CREATE TABLE practice (
    id    INT AUTO_INCREMENT PRIMARY KEY,
    name  VARCHAR(5)  NOT NULL,
    email VARCHAR(50) UNIQUE,
    qty   INT         NOT NULL DEFAULT 1 CHECK (qty > 0)
);
```

### 타입
- `VARCHAR(5)`의 5는 바이트가 아니라 **글자 수**다. 한글도 영어도 5글자까지 들어간다. 여섯 글자를 넣으면 `Data too long` 오류가 난다.
- `DATE`는 날짜만, `DATETIME`은 날짜와 시간을 저장한다.
- 금액이 원 단위면 `INT`, 소수점이 있으면 `DECIMAL(10,2)`를 쓴다.

### 제약조건
제약조건은 잘못된 값이 들어오지 못하게 표에 걸어 두는 규칙이다.

| 제약조건 | 하는 일 | 어기면 |
|---|---|---|
| `NOT NULL` | 비워 두기 금지 | 1048 (컬럼을 생략하면 1364) |
| `UNIQUE` | 같은 값 금지 | 1062 |
| `CHECK (조건)` | 조건에 맞는 값만 허용 | 3819 |
| `PRIMARY KEY` | 행을 구분하는 값. `NOT NULL`과 `UNIQUE`가 포함된다 | 1048, 1062 |
| `FOREIGN KEY` | 다른 표에 있는 값만 허용 | 1451, 1452 |

헷갈리기 쉬운 것이 있다.

- **`UNIQUE`, `CHECK`, `FOREIGN KEY`는 NULL을 막지 않는다.** NULL은 "모르는 값"이라 같은 값인지, 조건에 맞는지 판단하지 않고 받아 준다. 막으려면 `NOT NULL`도 쓴다.
- **`DEFAULT`는 컬럼을 생략했을 때만 쓰인다.** NULL을 직접 넣으면 기본값이 아니라 NULL이 들어간다. 이것도 막으려면 `NOT NULL`이 필요하다.

### 자동 증가 번호
`AUTO_INCREMENT`는 1부터 번호를 매긴다. **한 번 쓴 번호는 다시 쓰지 않는다.** 행을 지우거나 넣은 것을 취소(`ROLLBACK`)해도 다음 번호로 넘어간다. 그래서 중간에 빈 번호가 있어도 정상이다. 단, `TRUNCATE TABLE`로 표를 통째로 비우면 1부터 다시 시작한다.

넣다가 실패했을 때는 이유에 따라 다르다. 실행해 보니 `UNIQUE`에 걸린 행은 번호를 썼고, `CHECK`에 걸린 행은 번호를 쓰지 않았다.

지운 회원의 번호를 새 회원이 받으면 예전 기록과 섞일 수 있어서, 다시 쓰지 않는 편이 안전하다.

## 외래키 (FK)

```sql
FOREIGN KEY (member_id) REFERENCES member (member_id)
```

`orders`에 이 줄을 쓰면 `orders.member_id`에는 `member`에 있는 번호만 넣을 수 있다. FK는 타입이 아니라 규칙이라서 컬럼의 타입은 따로 정하고, 가리키는 컬럼과 같게 맞춘다.

막는 것은 하나다. **없는 회원을 가리키는 주문이 생기는 일**이다. 그래서 없는 번호로 주문을 넣는 것도, 주문이 있는 회원을 지우는 것도 막힌다.

| 하려는 일 | 결과 |
|---|---|
| 없는 회원 번호로 주문 넣기 | 오류 1452 |
| 주문이 있는 회원 삭제, 번호 수정 | 오류 1451 |
| 주문이 없는 회원 삭제, 번호 수정 | 됨 |
| 주문 삭제 | 됨 |

- 표를 지울 때도 가리키는 쪽(`orders`)부터 지운다. 둘 다 비어 있어도 `member`를 먼저 지울 수 없다.
- MySQL 8.4에서 컬럼 옆에 `REFERENCES`만 붙이면 오류는 없지만 FK가 걸리지 않는다. 꼭 `FOREIGN KEY`로 따로 한 줄을 쓴다.

### 가리켜지는 행을 지우는 방법

| 방법 | 하는 일 | 주문 기록 |
|---|---|---|
| 주문 먼저 삭제 | 주문을 지운 뒤 회원을 지운다 | 사라짐 |
| `ON DELETE CASCADE` | 회원을 지우면 주문도 자동으로 지워진다 | 사라짐 |
| 탈퇴일시 컬럼 | 지우지 않고 `withdrawn_at`에 시각을 적는다 | 남음 |

앞의 둘은 행을 실제로 지우는 **물리 삭제**, 마지막은 지웠다고 표시만 하는 **논리 삭제**다.
논리 삭제는 기록이 남는 대신, 조회할 때마다 `WHERE withdrawn_at IS NULL`을 붙여야 하고 개인정보도 남는다.

`CASCADE`는 MySQL이 직접 지운 행만 세어 알려 준다. 작가 한 명을 지워 책 두 권이 함께 사라져도 "1행"이라고 나온다.

## 트랜잭션

함께 성공하거나 함께 취소되어야 하는 작업을 묶은 것이다. 송금이라면 "내 돈 빼기"와 "친구 돈 더하기"를 묶는다.

| 명령 | 하는 일 |
|---|---|
| `COMMIT` | 지금까지 한 일을 저장한다 |
| `ROLLBACK` | **아직 커밋하지 않은 것을 전부** 취소한다. 이미 커밋한 것은 되돌리지 못한다 |

| 한 일 | 나 | 친구 |
|---|---|---|
| 처음 (커밋됨) | 30000 | 0 |
| 내 돈 10000원 빼기 (커밋 안 함) | 20000 | 0 |
| 친구 돈 더하기에서 실패 → `ROLLBACK` | 30000 | 0 |

`ROLLBACK` 없이 커밋하면 내 돈만 빠진 상태가 저장된다.

### 자동 커밋 (autocommit)
켜져 있으면 문장 하나가 끝날 때마다 바로 저장된다. 주문 2건을 `INSERT` 두 문장으로 넣다가 두 번째에서 실패한 뒤 `ROLLBACK`하면 결과가 다르다.

| 자동 커밋 | 첫 번째 주문 |
|---|---|
| 꺼짐 | 취소됨 |
| 켜짐 | 이미 저장되어 남음 |

- MySQL은 기본이 켜짐, PyMySQL로 접속하면 기본이 꺼짐이다. 그래서 파이썬에서는 `conn.commit()`을 불러야 저장된다.
- 커밋하지 않고 접속이 닫히면 취소된다.
- `CREATE TABLE`, `ALTER TABLE` 같은 구조 변경은 설정과 상관없이 바로 커밋된다. **그 앞에서 커밋하지 않은 작업도 함께 커밋되어** 되돌릴 수 없다.
- 자동 커밋이 켜져 있어도 `START TRANSACTION`으로 시작하면 여러 문장을 한 트랜잭션으로 묶을 수 있다.

## 파이썬에서 접속하기

```python
with pymysql.connect(...) as conn, conn.cursor() as cursor:
    cursor.execute("INSERT INTO book (title, price) VALUES (%s, %s)", ("모모", 12000))
    conn.commit()
```

| 코드 | 하는 일 |
|---|---|
| `connect()` | MySQL에 접속한다 |
| `cursor()` | SQL을 보내고 결과를 받을 도구를 만든다 |
| `execute(sql, 값)` | SQL을 한 번 실행한다 |
| `executemany(sql, 값 목록)` | 같은 SQL에 값 여러 벌을 넣어 실행한다. `INSERT`는 여러 행을 한 문장으로 합쳐 보낸다. 행마다 값의 개수가 같아야 한다 |
| `with` | 블록이 끝나면 접속을 자동으로 닫는다 |

파이썬의 `None`은 SQL의 `NULL`이 된다.

비밀번호는 코드에 쓰지 않고 `.env` 파일에 적은 뒤 코드가 읽게 한다. `.env`는 Git에 올리지 않고, 값을 비운 `.env.example`을 대신 올린다.

## SQL Injection

입력값에 SQL 조각을 넣어 의도하지 않은 SQL을 실행하게 만드는 공격이다. 이메일 칸에 `' OR '1'='1`을 넣으면 이렇게 된다.

| 방법 | 실행되는 조건 | 결과 |
|---|---|---|
| f-string이나 `+`로 조립 | `email = '' OR '1'='1'` | **전체 회원**이 나온다 |
| `%s`로 값을 따로 넘김 (파라미터 바인딩) | `email = '\' OR \'1\'=\'1'` | 0명 |

입력한 따옴표가 이메일 칸을 닫아 버려서 뒷부분이 SQL이 된다. 바인딩은 입력 전체를 값으로만 다룬다. 사용자 입력이 들어가는 SQL은 항상 바인딩으로 쓴다.

## 사용자와 권한

```sql
CREATE USER 'app_user'@'192.168.0.%' IDENTIFIED BY '<비밀번호>';
GRANT ALL PRIVILEGES ON shop.* TO 'app_user'@'192.168.0.%';
SHOW GRANTS FOR 'app_user'@'192.168.0.%';
```

- MySQL 계정은 `'이름'@'접속해 오는 컴퓨터의 주소'`가 한 쌍이다. 이름이 같아도 주소가 다르면 다른 계정이다.
- `192.168.0.%`는 `192.168.0.`으로 시작하는 모든 주소다.
- `shop.*`는 `shop` DB의 모든 표라는 뜻이다. 필요한 DB에만 권한을 준다.
- 모든 권한이 있는 `root`는 서버 안에서만 쓰고 원격 접속을 막는다.

## 백업과 복원

`mysqldump`는 DB를 SQL 파일로 뽑는다. 파일에는 `CREATE TABLE`과 `INSERT INTO`가 들어 있고, 복원은 그 SQL을 다시 실행하는 것이다.

```bash
sudo mysqldump shop > shop_backup.sql               # 백업
sudo mysql -e "CREATE DATABASE shop_restore"        # 빈 DB 만들기
sudo mysql shop_restore < shop_backup.sql           # 복원
```

파일에는 `DROP TABLE IF EXISTS`도 있다. 같은 이름의 표가 있는 DB에 복원하면 **그 표를 지우고 다시 만들므로**, 빈 DB에 먼저 복원해 본다.
복원한 뒤에는 원본과 행 수를 비교한다.

## 참고
[MySQL 8.4 CREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html), [MySQL 8.4 외래키](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html), [MySQL 8.4 autocommit과 커밋](https://dev.mysql.com/doc/refman/8.4/en/innodb-autocommit-commit-rollback.html), [PyMySQL](https://pymysql.readthedocs.io/)

---
[목차로](../README.md)
