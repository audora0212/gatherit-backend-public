# Hibernate를 바꿔도 기존 일정을 읽을 수 있을까?

버전을 올린 서버가 예전 데이터를 제대로 읽어야 한다. 배포를 되돌릴 때는 그 반대도 필요하다. 이 테스트에서는 두 버전의 Hibernate가 같은 MySQL에 번갈아 데이터를 쓰고, 상대가 쓴 내용을 읽어 본다.

| 실행 환경 | Hibernate | Connector/J |
| --- | --- | --- |
| 변경 전 | 6.5.3 | 8.3 |
| 변경 후 | 7.4.13 | 9.7 |

MySQL 8.4.9 컨테이너에 데이터가 없는 데모 테이블 21개를 만든다. 두 버전은 별도 JVM에서 실행하며, 앱이 기동할 때 도는 작업과 스케줄러는 실행하지 않는다.

## 실행

MySQL 테스트는 GitHub Actions에서만 실행한다. 아래는 워크플로에서 쓰는 명령이다.

```sh
./gradlew classes --no-daemon
GATHERIT_RUN_DB_COMPAT=true DB_COMPAT_EXPECT_JAVA=17 \
  ./gradlew -p deploy/db-compat runCompatibility --no-daemon
```

GitHub가 설정하는 `GITHUB_ACTIONS=true`와 `GATHERIT_RUN_DB_COMPAT=true`가 모두 필요하다. 자식 JVM을 직접 실행해도 두 값을 확인한다. 로컬에서는 MySQL 테스트용 Docker 컨테이너를 시작하지 않는다.

컴파일 대상은 Java 17이다. 실행할 때는 테스트를 조율하는 프로세스와 두 자식 JVM 모두 `JAVA_HOME`의 JDK를 쓴다. CI에서는 JDK 17과 `UTC`, JDK 21과 `Asia/Seoul`을 짝지어 각각 실행한다. `DB_COMPAT_JVM_TIMEZONE`에는 이 두 시간대만 지정할 수 있고, JDBC 시간대는 두 경우 모두 `Asia/Seoul`이다.

### 로컬에서 빠르게 확인하기

Docker 없이 컴파일과 테스트 데이터 준비 과정만 확인하려면 `./gradlew -p deploy/db-compat runH2Smoke --no-daemon`을 실행한다. 두 JVM이 동일한 파일 형식을 쓰도록 이 테스트에서만 H2 2.2.224를 고정했다. H2로는 MySQL 호환 여부를 판단할 수 없다.

## 두 버전이 번갈아 확인하는 것

1. **테이블 구조** — 두 버전에서 각각 엔티티 21개를 `validate`로 검사하고 스키마 구조를 요약한 해시를 비교한다.
2. **데이터와 응답** — 기존 버전으로 계정, 해시, 일정, 그룹, 투표, 사진, 세션 데이터를 만들어 새 버전에서 읽는다. 이후 쓰기와 읽기 순서를 뒤집어 같은 항목을 비교한다. 실제 DTO를 JSON으로 변환한 결과도 확인한다.
3. **날짜와 반복 일정** — 한국 시간으로 자정, 월말, 연말을 지나는 경우를 넣어 날짜와 마이크로초 단위 시각이 그대로인지 살핀다. 종일 일정, 반복 규칙과 제외일(`RRULE`, `EXDATE`), enum, `null`, 유니코드도 비교한다.
4. **로그인 유지** — [RefreshTokenStore](../../src/main/java/com/gatherit/api/auth/service/RefreshTokenStore.java)와 DB 행 잠금을 사용한다. 동시에 토큰 갱신을 요청해도 한 번만 교체되는지, 반대편 버전에서도 세션이 이어지는지 확인한다. 유예 시간이 지난 뒤 같은 요청을 다시 보냈을 때는 세션과 만료 시각이 그대로여야 한다.

구조 검사, 읽기, 세션 테스트 중 JDBC가 DDL을 한 번이라도 실행하거나 스키마 구조가 바뀌면 실패한다. 읽기와 복구 단계에서는 테스트 데이터 전체의 해시도 전후가 같아야 한다.

## 테스트용 MySQL 설정

전용 스키마와 테스트용 계정만 사용한다. 컨테이너의 포트는 `127.0.0.1`에만 열고 각 JVM의 JDBC 연결도 루프백 주소와 해당 스키마로 제한한다. 앱의 Spring 프로필, 운영 데이터와 인증 정보는 읽지 않는다. MySQL에서 `create` 모드는 허용하지 않는다.

테스트에서는 SQL 모드, 대소문자 처리 규칙, 문자 집합과 정렬 규칙을 확인한다. 컨테이너의 TLS 연결은 검사하지 않는다.

서버의 전역 SQL 모드와 JDBC 세션의 SQL 모드는 따로 기록한다. 서버 전역 설정은 `NO_ENGINE_SUBSTITUTION`이다. Connector/J 8.3과 9.7 모두 기본 `jdbcCompliantTruncation` 설정에 따라 세션에 `STRICT_TRANS_TABLES`를 추가한다. 그래서 JDBC 세션은 두 모드가 정확히 설정돼 있는지 확인하고, CLI 세션과 직접 비교하지 않는다.

## 결과를 읽을 때

통과 결과는 `compatible-only-with-ddl-auto-validate`다. **스키마, 데이터, 세션 중 하나라도 호환되지 않으면 배포를 중단한다.** 통과한 경우에도 환경 변수와 명령행 인수, 설정 파일의 우선순위를 확인해 최종 설정이 `ddl-auto=validate`인지 확인한다.

두 버전의 `update` 동작은 기본 검사가 끝난 후 폐기할 DB에서만 살펴본다. 인덱스를 지웠다가 다시 만들면 최종 구조만 봐서는 변경 사실을 알기 어렵다. 그래서 시도한 DDL의 개수와 해시도 기록한다. 이 결과로 운영 환경의 자동 DDL을 허용하지 않는다.

테스트 과정에서 운영 서버를 기동하지 않는다. 테스트용 데이터에 없는 운영 데이터의 변형이나 OAuth, S3 연동은 별도로 확인해야 한다. 구버전 의존성은 격리된 자식 JVM에서만 쓰고 앱 JAR에는 포함하지 않는다.

## 보고서와 테스트 데이터

- CI에 올려도 되는 파일은 `build/reports/compatibility.json`과 `build/reports/phases/*.json`이다.
- **`build/private/`는 업로드하지 않는다.** 테스트용 JWT와 비밀번호, 자식 프로세스 로그가 들어 있다.
- 엔티티가 바뀌면 [기준 스키마](schema/reference-structure.sql)도 확인한다. 테이블 열의 `AUTO_INCREMENT` 속성은 남겼고 현재 카운터 값, 실제 행, 호스트, DB 이름, `DEFINER`는 제외했다.
