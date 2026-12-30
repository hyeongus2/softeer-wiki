# W1M2 - 가상 리눅스에 MySQL 설치

맥 안에 Ubuntu Server 가상 머신(VM)을 만들고 MySQL 8.4를 설치했다. 맥의 Jupyter Notebook에서 이 MySQL에 접속해 CRUD와 트랜잭션을 실습했다.

| 파일 | 내용 |
|---|---|
| `W1M2.ipynb` | 테이블 생성, CRUD, 트랜잭션, SQL Injection(보너스) |
| `.env.example` | 접속 정보 예시 (비밀번호 없음) |
| `requirements.txt` | 파이썬 패키지 목록 |

## 1. VM 환경

| 항목 | 내용 |
|---|---|
| 호스트 | 맥북 Apple M3 Pro, 메모리 18GB |
| 가상화 도구 | UTM 5.0.9 |
| 게스트 OS | Ubuntu Server 26.04 LTS (ARM64) |
| VM 사양 | CPU 2개, 메모리 4GB, 디스크 20GB |

- 미션이 Apple Silicon 맥에 권장하는 UTM을 썼다. M3 Pro가 ARM 칩이라 Ubuntu도 ARM64용으로 받았다.
- 설치할 때 `/`가 10GB만 잡혀 있어서 약 17GB로 늘렸다.
- 설치 중에 OpenSSH 서버를 함께 설치했고, 맥 터미널에서 `ssh student@192.168.64.2`로 접속했다.

### VM 정보

`cat /etc/os-release` (앞부분)
```
PRETTY_NAME="Ubuntu 26.04 LTS"
NAME="Ubuntu"
VERSION_ID="26.04"
VERSION="26.04 (Resolute Raccoon)"
```

`nproc`
```
2
```

`free -h`
```
               total        used        free      shared  buff/cache   available
Mem:           3.3Gi       370Mi       2.6Gi       5.2Mi       465Mi       2.9Gi
Swap:          3.3Gi          0B       3.3Gi
```

`df -h` (tmpfs 같은 임시 공간은 뺐다)
```
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   17G  7.1G  9.0G  45% /
/dev/vda2                          1.7G  228M  1.4G  15% /boot
/dev/vda1                          952M  6.6M  945M   1% /boot/efi
```

`ip addr` (IPv4 부분)
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
2: enp0s1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    inet 192.168.64.2/24 metric 100 brd 192.168.64.255 scope global dynamic enp0s1
```

## 2. 네트워크 구성

UTM에서는 네트워크 모드를 바꿀 수 있다. 여러 모드 중 기본값인 **Shared Network**를 그대로 쓰기로 했다. 맥은 `192.168.64.1`, VM은 `192.168.64.2`다.

```
맥 (192.168.64.1)  --- 22 (SSH), 3306 (MySQL) --->  VM (192.168.64.2)  --->  인터넷
```

Shared Network에서는 **맥이 VM의 공유기 역할**을 한다. 맥이 VM에 사설 주소를 주고, VM의 인터넷 연결을 대신 내보낸다. 반대로 브리지는 VM이 실제 공유기에 직접 붙는 방식이다.

**고른 이유**: VM에서 `apt`로 MySQL을 받으려면 인터넷이 되어야 하고, 맥에서는 VM의 MySQL에 접속할 수 있어야 한다. Shared Network는 추가 설정 없이 둘 다 된다. Shared Network도 NAT로 인터넷에 나가지만, 맥이 VM 주소로 바로 접속할 수 있어서 포트포워딩이 필요 없다.

| 방식 | 연결되는 모습 | VM → 인터넷 | 맥 → VM | 고르거나 고르지 않은 이유 |
|---|---|---|---|---|
| **Shared Network** | 맥이 공유기 역할을 한다. | 됨 | 됨 (VM 주소로 바로) | **골랐다.** 추가 설정이 필요 없다. |
| NAT + 포트포워딩 | VM은 맥 뒤에 숨어 있고, 맥의 정해진 포트로 온 연결만 VM에 넘긴다. | 됨 | 정한 포트만 됨 | 22, 3306처럼 쓰는 포트마다 규칙을 만들어야 한다. |
| Host-only | 맥과 VM끼리만 이어진다. | 안 됨 | 됨 | `apt`로 MySQL을 설치할 수 없다. |
| 브리지 | VM이 실제 공유기에 별도 컴퓨터처럼 붙는다. | 됨 | 됨 | 교육장과 집처럼 와이파이가 바뀌면 VM 주소도 바뀌고, 같은 네트워크의 다른 기기에도 VM이 보인다. |

UTM에서 NAT + 포트포워딩을 쓰려면 네트워크 모드를 `에뮬레이트된 VLAN`으로 바꿔야 한다. UTM이 VM마다 따로 만들어 주는 가상 네트워크다.

## 3. MySQL 설치와 설정

`mysql --version`
```
mysql  Ver 8.4.13-0ubuntu0.26.04.1 for Linux on aarch64 ((Ubuntu))
```

### 설치

```bash
sudo apt update
sudo apt install -y mysql-server
mysql --version
systemctl status mysql --no-pager
sudo mysql_secure_installation
```

`systemctl status`에서 `active (running)`과 `enabled`를 확인했다.

`mysql_secure_installation`에서는 익명 사용자와 test DB를 지우고 root의 원격 로그인을 막았다.

### DB와 사용자

`sudo mysql`로 들어가서 실행했다.

```sql
CREATE DATABASE softeer;
CREATE USER 'softeer_user'@'192.168.64.%' IDENTIFIED BY '<비밀번호>';
GRANT ALL PRIVILEGES ON softeer.* TO 'softeer_user'@'192.168.64.%';
SHOW GRANTS FOR 'softeer_user'@'192.168.64.%';
SELECT user, host FROM mysql.user;
```

- `softeer_user`는 `softeer` DB에만 권한이 있고, `192.168.64`로 시작하는 주소에서만 접속할 수 있다.
- `root`는 `localhost`로만 등록되어 있어서 원격으로 접속할 수 없다.

### 맥에서 접속할 수 있게 하기

처음에는 MySQL이 VM 안에서 오는 연결(`127.0.0.1`)만 받았다. `bind-address`를 `0.0.0.0`으로 바꿔 맥에서 오는 연결도 받게 했다.

```bash
cp /etc/mysql/mysql.conf.d/mysqld.cnf ~/mysqld.cnf.bak
sudo sed -i '31s/127.0.0.1/0.0.0.0/' /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql
sudo ss -tlnp | grep 3306
```

`31`은 내 파일에서 `bind-address`가 있던 줄 번호다. 다를 수 있으니 `grep -n bind-address /etc/mysql/mysql.conf.d/mysqld.cnf`로 먼저 확인한다.

```
바꾸기 전  LISTEN 0  151  127.0.0.1:3306  0.0.0.0:*  users:(("mysqld",pid=2475,fd=22))
바꾼 뒤    LISTEN 0  151    0.0.0.0:3306  0.0.0.0:*  users:(("mysqld",pid=8312,fd=21))
```

맥의 DBeaver에서 `softeer_user`로 접속되는 것을 먼저 확인한 뒤 노트북을 만들었다.

## 4. 노트북 실행 방법

맥에서 실행한다. Python 3.9.6에서 확인했다. VM이 켜져 있어야 하고, VM 주소가 다르면 `.env`의 `DB_HOST`를 고친다.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env    # DB_PASSWORD를 채운다
jupyter notebook W1M2.ipynb
```

처음부터 다시 실행할 수 있도록 노트북이 `member`와 `orders` 테이블을 지우고 새로 만든다.

## 5. 실습하면서 정한 것

- **회원 삭제**: 행을 지우지 않고 탈퇴일시(`withdrawn_at`)를 적는 논리 삭제를 골랐다. 나중에 어느 시점에 보더라도 그 당시의 정보가 그대로 남아 있어야 기록의 의미가 있다고 생각했다.
- **금액**: 상품 1개 가격이 아니라 주문 총액으로 정했다. 사은품처럼 무료인 주문도 있을 수 있어 0원을 허용했다.
- **한계**: 지금 구조는 주문 한 건에 상품을 하나만 담을 수 있다. 여러 상품을 담으려면 주문 상세 테이블을 나눠야 한다. 이번에는 미션이 정한 컬럼을 따랐다.

컬럼마다 타입과 제약조건을 정한 이유는 노트북에 적었다.

## 6. 보너스

### SQL Injection
노트북의 "7. 보너스"에서 재현하고, 파라미터 바인딩으로 막히는 것을 확인했다.

### 재부팅 후 MySQL 자동 시작
`sudo reboot`으로 VM을 재부팅한 뒤, MySQL을 직접 켜지 않고 상태를 확인했다.

```
$ uptime -s
2026-12-30 16:13:58

$ systemctl status mysql --no-pager
● mysql.service - MySQL Community Server
     Loaded: loaded (/usr/lib/systemd/system/mysql.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-12-30 16:14:03 UTC; 1min 24s ago
```

VM이 켜지고 5초 뒤에 MySQL이 자동으로 시작됐다. `enabled`는 VM이 켜질 때 함께 시작하도록 등록되어 있다는 뜻이다. 재부팅한 뒤에도 맥에서 바로 접속됐고 데이터도 그대로였다.

### mysqldump 백업과 복원
`softeer` DB를 SQL 파일로 백업하고, 새 DB `softeer_restore`에 복원했다.

```bash
sudo mysqldump softeer > softeer_backup.sql
sudo mysql -e "CREATE DATABASE softeer_restore"
sudo mysql softeer_restore < softeer_backup.sql
```

백업 파일을 열어 보니 테이블을 만드는 `CREATE TABLE`과 데이터를 넣는 `INSERT INTO`가 들어 있었다. 복원은 이 SQL을 새 DB에서 실행하는 것이다.

| 테이블 | `softeer` (원본) | `softeer_restore` (복원) |
|---|---|---|
| `member` | 6행 | 6행 |
| `orders` | 13행 | 13행 |

## 7. 겪은 문제와 해결

### DBeaver: `Public Key Retrieval is not allowed`
- **원인**: MySQL 8.4의 기본 인증 방식(`caching_sha2_password`)은 암호화되지 않은 연결에서 비밀번호를 서버의 공개 키로 암호화해서 받는다. DBeaver의 드라이버는 가짜 서버의 키일 수 있어서 허락 없이는 키를 받지 않는다.
- **해결**: `Driver properties`에서 `allowPublicKeyRetrieval`을 `true`로 바꿨다. 내 맥 안의 VM이라 허용했다.

### `GRANT` 실행 중 `ERROR 1064`
- **원인**: `'softeer_user'@` 뒤에서 줄을 바꿔서 문법 오류가 났다.
- **해결**: `'이름'@'접속하는 곳'`을 한 줄에 붙여 썼다.

### VM의 시각이 맥보다 약 31분 느림
- **발견**: 노트북에서 `NOW()`를 조회하다가 알았다. 그대로 두면 가입일시와 주문일시가 틀리게 저장된다.
- **원인(추정)**: 맥이 잠자기에 들어간 동안 VM의 시계도 멈춘 것으로 보인다.
- **해결**: `sudo systemctl restart chrony`로 시간 동기화를 다시 시작하니 차이가 없어졌다.
- VM은 UTC를 쓰므로, 노트북에서는 접속할 때 시간대를 한국 시간(`+09:00`)으로 맞췄다.
