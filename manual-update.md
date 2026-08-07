# 수동 업데이트 (OTA)

네트워크 서버 없이 USB로 직접 업데이트하는 방법입니다.

---

## 준비물

`.squashfs` 업데이트 파일 — 배포처(예: GitHub Releases)에서 받은 파일의 이름을 정확히 다음과 같이 맞춰야 합니다(버전 번호 없이):

```
retropangui-odroidc5.squashfs
retropangui-odroidc5.sha256   ← 무결성 검증용, 있으면 자동으로 확인됨(선택)
```

---

## 적용 방법

1. 위 파일들을 USB 드라이브 **루트**에 복사
2. USB를 Odroid C5에 꽂기
3. ES에서 **Start → SYSTEM SETTINGS → UPDATES & DOWNLOADS** 진입 — USB 파일을 자동으로 발견해서 설치 여부를 물어봅니다
4. "설치" 선택 → 완료 후 자동 재부팅

SSH 접속이나 수동 파일 복사가 필요 없습니다. 자세한 흐름은 [업데이트 관리자 (OTA)](update-manager)를 참고하세요.
