# 초기화

RetroPangUI 설정을 초기 상태로 되돌리는 방법입니다.

---

## 공장 초기화

**Start → SYSTEM SETTINGS → ADVANCED → FACTORY RESET**

확인하면 자동으로 재부팅되고, 시스템이 처음 설치했을 때 상태로 돌아갑니다.

| 항목 | 경로 | 삭제 유무 |
|------|------|:---:|
| 화면 해상도, 언어 등 SYSTEM SETTINGS | `/retropangui/share/system/retropangui.conf` | ✅ |
| RetroArch 설정 | `/retropangui/share/system/retroarch/retroarch.cfg` | ✅ |
| 네트워크/NAS 공유 설정 | `/boot/retropangui-boot.conf` | ✅ |
| ES 자체 설정(테마·스크린세이버 등) | `/root/.emulationstation/es_settings.cfg` | ✅ |
| 컨트롤러 매핑 | `/root/.emulationstation/es_input.cfg` | ✅ |
| ROM | `/retropangui/share/roms/` | ❌ |
| BIOS | `/retropangui/share/bios/` | ❌ |
| 세이브 | `/retropangui/share/saves/` | ❌ |
| 음악 | `/retropangui/share/music/` | ❌ |
| 스크린샷 | `/retropangui/share/screenshots/` | ❌ |
