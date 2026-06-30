# GPS Helper Pro v5

대리운전용 GPS 안정화 보조 앱입니다.

## v5 주요 기능
- 앱을 닫아도 백그라운드 자동점검 유지
- Foreground Service + 상태바 알림
- 20초마다 GPS 상태 점검
- 30초 이상 위치 미갱신 시 자동 복구
- GPS 정확도 저하/끊김 음성 안내
- 현재 좌표 복사
- 속도 표시(km/h)
- LTE/5G 상태 표시
- 오늘 GPS 끊김 횟수 통계
- CSV 공유
- 재부팅 후 자동 재시작

## GitHub Actions
저장소에 업로드하면 `Build APK and AAB` 워크플로에서 APK/AAB를 생성합니다.

설치용은 `apk/debug/app-debug.apk`를 사용하세요.
`app-release-unsigned.apk`는 미서명 릴리스 APK입니다.
