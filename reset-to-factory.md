# 초기화

RetroPangUI 설정을 초기 상태로 되돌리는 방법입니다.

---

## 공장 초기화

**Start → SYSTEM SETTINGS → ADVANCED → FACTORY RESET**

확인하면 자동으로 재부팅되고, 시스템이 처음 설치했을 때 상태로 돌아갑니다.

| 항목 | 파일/폴더 | 초기화 여부 |
|------|-----------|:---:|
| 화면 해상도, 언어 등 SYSTEM SETTINGS | `retropangui.conf` | ✅ |
| 네트워크/NAS 공유 설정 | `/boot/retropangui-boot.conf` | ✅ |
| 컨트롤러 매핑 | `es_input.cfg` | ✅ |
| RetroArch 설정 | `retroarch.cfg` | ✅ |
| ROM · BIOS · 세이브 | `roms/`, `bios/`, `saves/` | ❌ 유지 |
| 음악, 스크린샷 | `music/`, `screenshots/` | ❌ 유지 |

파일/폴더는 모두 `/retropangui/share/` 아래에 있습니다(단, `retropangui-boot.conf`만 `/boot`).
