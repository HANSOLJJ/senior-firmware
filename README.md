# Senior Care — Firmware Releases

Smart Frame Senior Android 앱의 **OTA 배포용 public 저장소**.
APK 바이너리만 GitHub Releases 로 호스팅하며, 기기 앱이 anonymous 로 다운로드.

## 구조

- 소스 코드 repo (private): 별도 저장소
- **이 repo**: Release 페이지의 APK 첨부 파일만 의미 있음. 소스 커밋 X

## 왜 분리되어 있나

Senior 앱은 사이드로드(키오스크) 배포라 Play Store 자동 업데이트 불가.
자체 OTA 인프라 (RTDB 메타 + GitHub Releases) 사용하며, 기기에서 anonymous
다운로드가 필요해 APK 는 public 저장소에 올려야 한다. 동시에 소스는 비공개
유지가 목표라 **바이너리 전용 public repo** 로 분리.

## 릴리스 플로우

1. 소스 repo 에서 `./gradlew :app:assembleRelease` (또는 테스트용 debug)
2. SHA-256 계산: `Get-FileHash -A SHA256 app-release.apk`
3. `gh release create vX.Y.Z <apk> --repo HANSOLJJ/senior-firmware --prerelease` (beta) 또는 `--latest` (stable)
4. Firebase RTDB `/updates/{beta|stable}/` 에 메타 입력 (versionCode, apkUrl, sha256 등)

## Downstream

- Release asset URL 패턴:
  `https://github.com/HANSOLJJ/senior-firmware/releases/download/<tag>/<filename>.apk`
- Senior 앱이 `UpdateChannelListener` 로 RTDB 감시 → `OtaDownloadService` 가 URL 로 바로 HTTP GET
- 자세한 아키텍처는 소스 repo 의 `docs/ota.md`

## 보안 주의

- APK 자체는 공개돼도 앱 서명키가 없으면 악성 변조본을 설치할 수 없음 (PackageInstaller 가 서명 검증)
- 단, `sha256` 을 Firebase RTDB 에 기록하므로 RTDB 쓰기 권한은 관리자(admin claim)로 제한 필수
- `/updates/**` 쓰기 열려있으면 → 가짜 apkUrl/sha256 삽입으로 공격 가능
