# 초기화

RetroPangUI 설정을 초기 상태로 되돌리는 방법입니다.

---

## 공장 초기화

**Start → SYSTEM SETTINGS → ADVANCED → FACTORY RESET**

확인하면 자동으로 재부팅되고, 시스템이 처음 설치했을 때 상태로 돌아갑니다.

**지워지는 것**
- 화면 해상도, 언어 등 SYSTEM SETTINGS의 모든 값 — `retropangui.conf`
- 네트워크/NAS 공유 설정 — `/boot/retropangui-boot.conf`
- 컨트롤러 매핑 — `es_input.cfg`
- RetroArch 설정 — `retroarch.cfg`

**지워지지 않는 것** (모두 `/retropangui/share/` 안의 별개 폴더)
- ROM · BIOS · 세이브 — `roms/`, `bios/`, `saves/`
- 음악, 스크린샷 — `music/`, `screenshots/`
