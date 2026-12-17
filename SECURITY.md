# 보안 문제 제보

GitHub의 **Security** 탭에 **Report a vulnerability**가 보이면 해당 메뉴로 비공개 제보를 보내 주세요. 버튼이 없으면 저장소 관리자에게 먼저 비공개로 연락할 방법을 문의해 주세요.

제보할 때는 확인한 소스 버전, 어떤 조건에서 문제가 발생했는지, 어디까지 영향을 미치는지 알려 주세요. 재현 방법은 로컬이나 격리된 환경에서 테스트용 데이터로 설명해 주세요. 공개 이슈나 PR에는 재현 절차, 접속 정보, 사용자 데이터, 토큰을 올리지 마세요.

## JAR에 포함된 라이브러리 확인

[Dependency security](.github/workflows/security.yml)는 실행 JAR에 들어 있는 라이브러리를 Gradle이 확인한 Maven 좌표와 대조해 소프트웨어 구성 목록(SBOM)을 만듭니다. 그런 다음 공개 패키지 이름과 버전만 [OSV](https://google.github.io/osv.dev/api/)에 보냅니다. 소스 코드, JAR 내용, 설정 파일은 전송하지 않습니다.

라이브러리와 Maven 좌표가 맞지 않거나 검사 중 오류가 발생하면 작업이 실패합니다. 알려진 취약점의 영향을 받는 버전을 발견한 경우에도 실패합니다.

저장소 루트에서 아래 명령으로 같은 검사를 실행할 수 있습니다. 서버나 DB를 띄울 필요는 없습니다. 의존성을 내려받고 OSV를 조회할 때는 네트워크 연결이 필요합니다.

```sh
./gradlew --no-daemon -I security/runtime-inventory.init.gradle bootJar securityRuntimeInventory
python3 -m unittest discover -s security -p 'test_*.py' -v
python3 security/scan_jar.py --jar build/libs/gatherit-server-0.0.1-SNAPSHOT.jar --resolved build/security/resolved-runtime.json --output-dir build/security
```

결과는 이번에 빌드한 JAR의 의존성에만 해당합니다. 호스트 OS와 JDK, 배포된 바이너리, 운영 설정과 비밀값은 따로 점검해야 합니다.
