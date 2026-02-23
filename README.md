## 🕒 MySQL 지연 복제(Delayed Replication) 실습

마스터의 실수(데이터 삭제 등)가 슬레이브에 즉시 반영되지 않도록 <br>
**의도적인 지연 시간**을 설정하여 데이터 복구 골든타임을 확보하는 실습입니다.

### 1. 시연 데이터 세팅 (Master)

먼저 마스터 서버(`mysql-source`)에서 테스트용 팀원 명단을 생성합니다.

```sql
USE testdb;

-- 기존 테이블 정리 및 생성
DROP TABLE IF EXISTS team;
CREATE TABLE team (
    name VARCHAR(20)
);

-- 팀원 데이터 입력
INSERT INTO team VALUES ('jieun'), ('woojae');

-- 데이터 확인
SELECT * FROM team;
```
![alt text](Img/select_team.png)

<br>

### 2. 지연 복제 설정 (Slave)

슬레이브 서버(`mysql-replica`)가 마스터보다 **60초** 늦게 데이터를 처리하도록 설정합니다.

```sql
-- 복제 스레드 중지
STOP REPLICA;

-- 60초 지연 설정
CHANGE REPLICATION SOURCE TO SOURCE_DELAY = 60;

-- 복제 재시작
START REPLICA;

-- 설정 확인 (SQL_Delay 항목 확인)
SHOW REPLICA STATUS\G;
```
![alt text](Img/SQL_Delay_Option.png)

<br>

### 3. 데이터 삭제 사고 발생 (Master)

마스터 서버에서 실수로 모든 팀원 데이터를 삭제합니다.

```sql
DELETE FROM team;

-- 데이터가 비어있음을 확인 (Empty set)
SELECT * FROM team;
```

![alt text](Img/select_team_empty.png)

<br>

### 4. 슬레이브 데이터 보존 확인 및 보호 (Slave)

마스터에서는 삭제되었으나, 슬레이브에는 지연 시간 덕분에 데이터가 남아있음을 확인하고 복제를 즉시 중단합니다.

```sql
-- 마스터 삭제 후 60초 이내에 확인
SELECT * FROM team; 
-- 결과: jieun, woojae 데이터가 여전히 존재함
```
![alt text](Img/select_team.png)

```sql
-- 데이터가 지워지기 전 복제 중단 (골든타임 확보)
STOP REPLICA;
```

---

### 💡 핵심 학습 포인트

* **SQL_Delay**: 슬레이브의 `SQL Thread`가 릴레이 로그를 읽어 실행하는 것을 미루는 설정입니다.

* **I/O Thread vs SQL Thread**: 마스터의 삭제 로그는 이미 슬레이브에 도착(`I/O Thread`)했지만, 
실행(`SQL Thread`)만 지연시켜 데이터를 보호할 수 있습니다.

* **복구 메커니즘**: 지연 시간 내에 `STOP REPLICA`를 실행하면, 슬레이브의 데이터를 `mysqldump` 등을 통해 마스터로 다시 복구할 수 있는 시간을 벌게 됩니다.