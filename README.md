# GatherIt · 백엔드

[서비스 소개](https://www.gatherit.co.kr/) · [App Store](https://apps.apple.com/kr/app/gatherit/id6767410085) · [Google Play](https://play.google.com/store/apps/details?id=com.audora.gatherit)

모임 날짜를 정할 때 링크를 보내면 앱을 설치하지 않은 친구도 가능한 날에 투표할 수 있습니다. 날짜가 정해지면 모임 일정을 개인 일정과 같은 달력에서 확인할 수 있습니다.

서비스를 기획하고 앱과 웹, 백엔드를 개발해 출시했습니다. AWS에 서버를 배포하고 운영하면서 겪은 문제와 관련 코드, 테스트를 이 저장소에 정리했습니다.

## 개발 기록

### [복합 인덱스를 추가했다가 다시 뺀 이유](docs/cases/index-benchmark-recheck.md)

일정 조회가 빨라진 줄 알았는데, 복합 인덱스를 만든 쪽에서만 테이블 통계를 갱신한 상태였습니다. 로컬 MySQL에서 양쪽의 통계를 모두 갱신하고 실행 계획을 다시 비교했습니다.

### [자동 재시작에 가려진 Metaspace OOM을 찾기까지](docs/cases/metaspace-oom.md)

서버가 정상적으로 응답하는데도 프로세스가 주기적으로 다시 뜨고 있었습니다. 종료 시각과 JVM 로그를 맞춰 보고 힙과 Metaspace에 할당한 메모리를 조정했습니다.

### [서버는 토큰을 갱신했는데 앱이 응답을 받지 못한다면](docs/cases/auth-refresh-recovery.md)

앱을 다시 열었더니 로그인이 풀렸다는 제보에서 시작했습니다. 토큰 갱신 도중 응답이 끊겼을 때 같은 요청을 다시 보내면 이미 발급한 토큰을 받을 수 있도록 했습니다.

[설계 결정 기록](docs/adr/README.md) · [AI 일정 추출과 등록](docs/ai-schedule-import.md) · [알림을 폴링에서 푸시로 바꾼 과정](docs/perf/polling-to-fcm.md)

## 서버 구조

```text
iOS / Android / Web
        │ HTTPS
Spring Boot REST API
        ├── JPA / MySQL
        ├── 사진 저장: 로컬 디스크 / S3
        ├── 푸시: APNs / FCM
        ├── 일정 후보 추출: Gemini
        └── Actuator / Micrometer
```

Java 17, Spring Boot, Spring Security, JPA/Hibernate를 사용합니다. 인증, 일정, 투표, 그룹, 사진 등은 `com.gatherit.api`의 도메인별 패키지에 있고 서버는 JAR 하나로 배포합니다.

- 일정 접근 범위는 연결된 그룹의 멤버십으로 판정합니다. [일정 조회 코드](src/main/java/com/gatherit/api/event/repository/EventRepository.java)
- 투표 확정과 일정 연결은 `@Version`과 `linkEventOnce`를 사용합니다. 테스트에서는 낙관적 락 충돌과 중복 연결을 확인합니다. [투표 모델](src/main/java/com/gatherit/api/poll/entity/Poll.java), [투표 테스트](src/test/java/com/gatherit/api/poll/service/PollServiceTest.java)
- AI로 추출한 일정을 저장할 때는 같은 요청 키로 재시도하면 이전 결과를 돌려줍니다. 추출은 Gemini 키가 필요하며 키가 없는 로컬 서버는 추출 요청에 `503`을 반환합니다. [AI 일정 설계](docs/ai-schedule-import.md)

## 로컬 데모

### Docker Compose

Docker Engine과 Compose가 있다면 저장소 루트에서 실행합니다. `.env.demo`는 최초 한 번 만들고, 같은 MySQL 볼륨을 다시 사용할 때는 같은 값을 사용합니다.

```sh
if [ ! -e .env.demo ]; then
  (
    umask 077
    printf 'DEMO_DB_PASSWORD=%s\n' "$(openssl rand -hex 24)"
    printf 'DEMO_JWT_SECRET=%s\n' "$(openssl rand -hex 32)"
  ) > .env.demo
fi
docker compose --env-file .env.demo up --build -d
docker compose --env-file .env.demo ps
curl -fsS http://127.0.0.1:8080/actuator/health
```

API는 `127.0.0.1:8080`에 표시되고, MySQL은 Compose 네트워크 안에서 접근합니다. 다른 포트가 필요하면 `.env.demo`에 `DEMO_API_PORT=8084`를 추가한 뒤 health 주소도 맞춥니다. `docker compose --env-file .env.demo down`은 MySQL 볼륨을 보존합니다. 데모 사진은 컨테이너를 제거하면 사라집니다.

### JDK 17과 MySQL 8.4

로컬에서 실행 중인 MySQL 8.4에 빈 스키마와 TLS로 접속할 전용 사용자를 준비합니다. 다음 SQL의 비밀번호 자리에는 새 로컬 비밀번호를 입력합니다.

```sql
CREATE DATABASE gatherit CHARACTER SET utf8mb4;
CREATE USER 'gatherit'@'127.0.0.1' IDENTIFIED BY '<local DB password>' REQUIRE SSL;
GRANT ALL PRIVILEGES ON gatherit.* TO 'gatherit'@'127.0.0.1';
```

```sh
cp -n src/main/resources/application-local.example.yml src/main/resources/application-local.yml
printf 'Local MySQL password: '
read -r -s LOCAL_DB_PASSWORD
printf '\n'
export LOCAL_DB_PASSWORD
export JWT_SECRET="$(openssl rand -hex 32)"
./gradlew bootRun --args='--spring.profiles.active=local'
```

별도 터미널에서 `curl -fsS http://127.0.0.1:8080/actuator/health`를 실행하고 `UP`을 확인합니다. [Swagger UI](http://127.0.0.1:8080/swagger-ui.html)에서 회원가입과 로그인, 개인 캘린더 일정 생성과 조회를 실행할 수 있습니다. 발급된 access token은 Swagger의 인증 입력에 사용합니다. Windows에서는 설정 파일을 복사해 같은 환경 변수를 지정한 다음 `gradlew.bat`을 사용합니다.

## 테스트

```sh
./gradlew test check
python3 -m unittest discover -s deploy -p 'test_*.py'
```

- Mockito 단위 테스트와 H2 기반 JPA 트랜잭션 회귀 테스트가 있습니다. MySQL 통합 테스트는 Docker가 필요하며 로컬에 Docker가 없으면 해당 테스트 클래스는 생략됩니다.
- CI는 JDK 17 빌드, MySQL 통합 검사, JaCoCo 커버리지, JAR의 빌드 정보와 로컬 설정 파일 제외 여부를 확인합니다. Docker Compose 데모에서는 health, 인증이 필요한 경로, OpenAPI 경로와 실제 DB 테이블이 데모 계약과 맞는지 검사합니다. [기능 CI](.github/workflows/ci.yml)
- [MySQL 호환 검증](deploy/db-compat/README.md)은 샘플 스키마와 합성 데이터로 두 Hibernate 세대의 호환성을 검사합니다. [런타임 의존성 검사](.github/workflows/security.yml)는 패키징된 JAR의 라이브러리를 OSV와 대조합니다.
