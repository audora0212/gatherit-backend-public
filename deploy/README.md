# 빌드 결과 확인하기

저장소 루트에서 실행합니다.

```sh
./gradlew check bootJar
python3 -m unittest discover -s deploy -p 'test_*.py'
```

## JAR에 무엇이 들어갔는지 확인할 때

- [inspect-build-provenance.py](inspect-build-provenance.py)로 실행 JAR을 만든 커밋과 빌드 정보를 확인합니다.
- [inspect-artifact-safety.py](inspect-artifact-safety.py)는 로컬 설정이나 인증 정보가 담길 수 있는 파일이 JAR에 들어갔는지 파일명으로 확인합니다.
- [scan-public-secrets.py](scan-public-secrets.py)는 Gitleaks로 현재 파일과 커밋 이력을 확인합니다. 의심되는 값은 출력하지 않고 위치만 표시합니다.

## Hibernate 버전을 바꿀 때

기존 버전이 저장한 일정을 새 버전에서 읽고, 새 버전이 저장한 일정도 기존 버전에서 다시 읽어 봅니다. [MySQL 호환 테스트](db-compat/README.md)에는 데이터가 없는 스키마와 테스트용으로 만든 행을 사용합니다.
