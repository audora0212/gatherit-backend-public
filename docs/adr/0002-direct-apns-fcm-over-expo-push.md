# ADR 0002 · Expo 앱에서 APNs와 FCM으로 직접 푸시 보내기

**채택**

앱은 Expo 기반 React Native로 만들었다. 앱이 네이티브 기기 토큰을 서버에 등록하면 서버에서 iOS 기기에는 APNs로, Android 기기에는 FCM으로 직접 푸시를 보낸다. Expo Push Service를 거치는 단계를 줄이고 플랫폼별 응답을 보고 전송 오류를 처리하고 싶었다. 앱 아이콘이나 브랜드 표시를 Expo에서 지원하는지는 이 선택의 기준에 넣지 않았다.

기존 필드 이름은 `expoPushToken` 그대로지만 지금은 여기에 네이티브 토큰을 저장한다. `ExpoPushService` 클래스도 남아 있지만 [`NotificationService`](../../src/main/java/com/gatherit/api/notification/service/NotificationService.java)에서 호출하는 쪽은 `ApnsService`와 `FcmService`다.

## 알림 목록에는 있는데 푸시가 안 오는 경우

먼저 사용자와 그룹의 알림 설정을 보고 알림을 저장할지 정한다. 방해금지 시간에 들어온 알림이나 사진을 연달아 올려 중복으로 판정한 알림은 목록에 남기고 푸시만 건너뛴다.

푸시를 보낼 때는 두 발송기의 `sendToUser`를 모두 호출한다. 각 메서드가 `@Async`로 실행되면서 저장된 `pushPlatform`을 확인하고 자기 플랫폼에 해당하는 기기만 처리한다.

- iOS에서는 [ApnsService](../../src/main/java/com/gatherit/api/notification/service/ApnsService.java)가 `.p8` 키로 ES256 방식의 인증 토큰(provider token)을 서명하고 APNs HTTP/2로 전송한다.
- Android에서는 [FcmService](../../src/main/java/com/gatherit/api/notification/service/FcmService.java)가 서비스 계정의 RSA 키로 RS256 JWT를 서명한다. 이 JWT를 OAuth 액세스 토큰으로 교환한 뒤 FCM HTTP v1을 호출한다.

인증 토큰은 프로세스 안에 캐시하고 전송 요청에는 타임아웃을 뒀다. 인증 파일 경로를 설정하지 않은 발송기는 비활성 상태로 시작한다. 직접 전송하면서 키 보관, 인증 토큰 갱신, 플랫폼별 메시지 형식과 응답 처리, 만료된 기기 토큰 정리까지 서버에서 맡게 됐다.

## DB 저장과 푸시 발송 사이

알림을 `save`한 다음 바로 비동기 발송을 요청한다. DB 커밋을 기다리지 않기 때문에 푸시가 먼저 나가고 트랜잭션이 롤백될 수 있다. 반대로 DB에 알림이 남아도 발송 전에 JVM이 종료되면 해당 작업은 사라질 수 있다.

작업은 [같은 JVM의 비동기 풀](../../src/main/java/com/gatherit/api/config/AsyncConfig.java)에서 실행하며 [풀과 큐의 크기](../../src/main/resources/application.yml)에도 한도가 있다. `@Async`만으로 발송 과정의 모든 실패를 메인 트랜잭션과 격리할 수는 없다. 아웃박스나 영속 재시도 큐, 실패한 메시지를 따로 보관하는 DLQ는 구현하지 않았다. 정확히 한 번 전달된다는 보장도 없다.

APNs나 FCM이 요청을 수락해도 사용자의 기기까지 도착했는지는 알 수 없다. 앱은 원격 푸시를 받으면 캐시를 갱신하고, 알림 목록과 읽지 않은 개수(`unread-count`)는 계속 주기적으로 조회한다. [폴링 주기를 늘린 과정과 당시 운영 기록](../perf/polling-to-fcm.md)을 따로 적었다.
