# GatherIt Backend

[서비스 소개](https://www.gatherit.co.kr/) | [App Store](https://apps.apple.com/kr/app/gatherit/id6767410085) | [Google Play](https://play.google.com/store/apps/details?id=com.audora.gatherit)

GatherIt은 친구들과 모임 날짜를 정하고 일정을 공유하는 앱입니다. 모임을 만든 사람이 투표 링크를 보내면 앱을 설치하지 않은 친구도 가능한 날을 고를 수 있습니다. 날짜가 정해지면 내 달력에서 다른 약속과 함께 볼 수 있습니다.

앱과 웹, 서버를 직접 만들어 출시했고 AWS에서 운영하고 있습니다. 여기에는 서버 코드와 테스트, 개발하면서 따로 적어 둔 글을 모았습니다.

## 개발 기록

- [앱을 다시 열었더니 로그인이 풀려 있던 문제](docs/cases/auth-refresh-recovery.md)  
  서버는 새 토큰을 발급했는데 앱에는 이전 토큰만 남아 있었습니다. 다음 날 앱을 열어도 같은 갱신 요청을 재시도할 수 있게 했습니다.
- [헬스 체크에서 놓친 Metaspace OOM](docs/cases/metaspace-oom.md)  
  자동 재시작 기록과 JVM 로그를 대조해 Metaspace가 부족했던 시점을 확인했습니다.
- [복합 인덱스를 다시 뺀 이유](docs/cases/index-benchmark-recheck.md)  
  실험 결과를 검토하다가 한쪽 테이블에서만 통계를 갱신한 걸 발견했습니다. 양쪽 조건을 맞춰 보니 처음과 결과가 달랐습니다.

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

Java 17과 Spring Boot로 개발했고 Spring Security와 JPA/Hibernate를 사용합니다. `com.gatherit.api` 아래에서 인증, 일정, 투표, 그룹, 사진을 패키지별로 나눴습니다. 배포할 때는 JAR 하나로 묶습니다. [서버를 하나로 유지한 이유와 분리를 검토한 부분](docs/adr/README.md)을 따로 적었습니다.

- **일정 공유** — 일정을 여러 그룹에 공유할 수 있습니다. 사용자가 그중 한 그룹에라도 속하면 [달력 조회 결과](src/main/java/com/gatherit/api/event/repository/EventRepository.java)에 그 일정이 보입니다.
- **투표 확정** — 같은 투표에 일정이 두 번 연결되지 않도록 [투표 모델](src/main/java/com/gatherit/api/poll/entity/Poll.java)에서 `@Version`과 `linkEventOnce`를 사용합니다. [투표 테스트](src/test/java/com/gatherit/api/poll/service/PollServiceTest.java)에서 낙관적 락 충돌과 중복 연결을 다룹니다.
- **[AI로 일정 가져오기](docs/ai-schedule-import.md)** — 일정 후보를 추출한 뒤 사용자가 고른 항목만 등록합니다. 등록 요청을 같은 키로 다시 보내면 앞서 저장한 결과를 반환합니다. 로컬에서 Gemini 키를 설정하지 않으면 추출 요청에는 `503`을 반환합니다.
- **[알림](docs/perf/polling-to-fcm.md)** — 푸시를 받으면 앱에서 알림을 다시 조회합니다. 푸시를 놓칠 때도 있어 주기적인 조회는 간격을 늘려 남겨 뒀습니다.

## 로컬에서 실행하기

### Docker Compose로 실행

Docker Engine과 Compose가 설치돼 있다면 저장소 루트에서 다음 명령을 실행하세요. 처음에 만든 `.env.demo`는 같은 MySQL 볼륨을 쓰는 동안 그대로 둡니다.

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

API는 `127.0.0.1:8080`에서 열리고 MySQL은 Compose 네트워크 안에서만 접근할 수 있습니다. 포트가 겹치면 `.env.demo`에 `DEMO_API_PORT=8084`를 추가하고 위 `curl` 명령의 포트도 바꿔 주세요.

`docker compose --env-file .env.demo down`으로 종료하면 MySQL 볼륨은 남지만 컨테이너에 저장된 데모 사진은 삭제됩니다.

### JDK 17과 MySQL 8.4로 직접 실행

로컬 MySQL에 빈 스키마와 TLS로 접속할 계정을 만듭니다. `<local DB password>`는 로컬에서 쓸 새 비밀번호로 바꿔 주세요.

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

다른 터미널에서 `curl -fsS http://127.0.0.1:8080/actuator/health`를 실행해 `UP`이 나오면 [Swagger UI](http://127.0.0.1:8080/swagger-ui.html)를 엽니다. 회원가입 후 로그인하고 발급받은 액세스 토큰을 인증란에 넣으면 개인 달력에 일정을 등록하고 조회할 수 있습니다.

Windows에서는 같은 설정 파일을 복사하고 환경 변수를 지정한 뒤 `gradlew.bat`으로 실행합니다.

## 테스트

```sh
./gradlew test check
python3 -m unittest discover -s deploy -p 'test_*.py'
```

단위 테스트에는 Mockito를 쓰고, JPA 트랜잭션은 H2에서 확인합니다. Docker가 없는 환경에서는 MySQL 통합 테스트를 건너뜁니다.

[GitHub Actions](.github/workflows/ci.yml)에서는 JDK 17로 빌드하고 MySQL 통합 테스트와 JaCoCo 리포트 생성을 진행합니다. JAR에 빌드 정보가 들어갔는지, 로컬 설정 파일이 빠졌는지도 확인합니다. Compose로 데모 서버를 띄운 뒤에는 상태 확인 요청, 인증이 필요한 API, OpenAPI 경로, DB 테이블을 점검합니다.

- [빌드와 배포 전 확인하는 항목](deploy/README.md)
- [같은 MySQL 데이터를 두 버전의 Hibernate로 읽고 쓰는 테스트](deploy/db-compat/README.md)
- [JAR에 포함된 라이브러리를 OSV와 대조하는 작업](.github/workflows/security.yml)

[변경 기록](CHANGELOG.md) | [보안 문제 제보](SECURITY.md)
