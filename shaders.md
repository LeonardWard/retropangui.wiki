# 셰이더 설정

RetroArch는 원래 CRT 화면 느낌 등을 재현하는 셰이더 기능을 지원하지만, **RetroPangUI 이미지에는 셰이더 프리셋 파일이 기본 번들되어 있지 않고 ES 메뉴에도 셰이더 선택 UI가 없습니다.** 즉, 지금은 셰이더를 쓰려면 직접 프리셋을 준비해서 수동으로 설정해야 합니다.

---

## 수동 설정 방법

1. 원하는 `.glslp` 셰이더 프리셋 파일을 기기에 전송(예: `/retropangui/share/system/retroarch/shaders/`)
2. `/retropangui/share/system/retroarch/retroarch.cfg`에 아래 두 줄 추가:
   ```
   video_shader_enable = "true"
   video_shader = "/retropangui/share/system/retroarch/shaders/원하는파일.glslp"
   ```
3. 재부팅 또는 게임 재실행

---

## 현재 상태

> 🧪 기본 지원 기능이 아니라 수동 설정 필요. ES 메뉴 연동은 준비돼 있지 않습니다.
