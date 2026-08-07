# 수정

RetroPangUI의 루트 파일시스템은 읽기 전용(squashfs) + overlay 구조입니다. 설정 파일 대부분은 Share 파티션(`/retropangui/share/system/`)에 있어 [SSH](access)로 접속해 직접 편집할 수 있습니다.

---

## 유의할 점

- `/retropangui/share/` 아래의 사용자 설정 파일은 자유롭게 수정 가능합니다.
- 그 외 시스템 영역(`/etc`, `/usr` 등)도 overlay를 통해 수정은 되지만, **공식적으로 지원·검증된 방법은 아닙니다.** OTA 업데이트나 재부팅 시 예기치 않게 되돌아가거나 충돌할 수 있습니다.
- 시스템 자체를 바꾸고 싶다면 소스([GitHub 레포지토리](useful-links))를 수정해서 직접 빌드하는 방법을 권장합니다.
