# 업데이트 관리자 (OTA)

RetroPangUI는 네트워크를 통한 무선(OTA) 업데이트를 지원합니다.

---

## 업데이트 확인

EmulationStation 메뉴에서 업데이트를 확인할 수 있습니다:

**Start → 시스템 설정 → 업데이트 확인**

새 버전이 있으면 다운로드 및 설치 여부를 묻는 창이 표시됩니다.

---

## 업데이트 과정

1. 새 버전 파일(`retropangui.squashfs`) 다운로드
2. SHA256 무결성 검증
3. 재부팅 후 자동 적용

업데이트 완료 후 변경 내역이 팝업으로 표시됩니다.

---

## 롤백

업데이트 실패 시 이전 버전(`retropangui.squashfs.old`)으로 자동 롤백됩니다.

수동 롤백이 필요한 경우 SSH로 접속해:
```bash
mv /boot/retropangui.squashfs.old /boot/retropangui.squashfs
reboot
```

---

## 수동 업데이트

네트워크 없이 USB 등으로 수동 업데이트하는 방법은
[수동 업데이트 (OTA)](../../advanced-usage/manual-update)를 참고하세요.
