# 초기화

RetroPangUI 설정을 초기 상태로 되돌리는 방법입니다.

---

## 공장 초기화

**Start → SYSTEM SETTINGS → ADVANCED → FACTORY RESET**

확인 후 자동 재부팅되며, 다음 3단계가 순서대로 실행됩니다.

1. **부팅 직후(initramfs 단계)**: 오버레이(덮어쓰기 가능한 파일 시스템) 레이어 전체를 삭제하고 빈 상태로 다시 만듭니다 - 시스템 설정 파일뿐 아니라 OS 쪽에 직접 수정해둔 내용이 있었다면 전부 출고 상태로 되돌아갑니다. `/boot`에 있는 부팅 설정(`retropangui-boot.conf`)도 출고 기본값(내부 파티션 사용, NAS 공유 설정 없음)으로 다시 씌워집니다.
2. **Share 파티션 마운트 직후**: Share 파티션(`/retropangui/share/`) 안의 `system/` 폴더(`retropangui.conf`, `es_settings.cfg`, `es_input.cfg`, `retroarch.cfg` 등 앱 설정 전반)를 삭제합니다.
3. **다음 부팅**: 삭제된 설정 파일들이 기본값으로 새로 생성됩니다.

**ROM · BIOS · 세이브 · 음악 · 스크린샷은 Share 파티션의 다른(형제) 폴더에 저장되어 있어 이 과정에서 전혀 건드리지 않습니다.**
