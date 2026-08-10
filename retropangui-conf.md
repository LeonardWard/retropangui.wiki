# 설정 파일 (retropangui.conf)

RetroPangUI의 시스템 설정은 `retropangui.conf` 파일에 저장됩니다.

---

## 파일 위치

```
/retropangui/share/system/retropangui.conf
```

Share 파티션(exFAT)에 있으므로 재부팅해도 유지되고, PC에서 SD카드를 연결해 직접 편집할 수도 있습니다.

---

## 시스템

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `emulationstation.Language` | 시스템 언어(OS 로케일 + RetroArch 언어도 여기서 파생) | `ko_KR` |
| `system.timezone` | 시간대 | `Asia/Seoul` |
| `system.hdmi_resolution` | HDMI 출력 해상도 (`auto` 또는 `odroid-drm-fbset -showmodes`로 확인한 고정 모드명) | `auto` |
| `system.hostname` | 호스트명 | `retropangui` |
| `system.autoupdate` | 자동 업데이트 (0=비활성, 1=활성) | 미설정(비활성) |
| `system.bundlegame_show` | 번들 게임(사전 설치 ROM) 목록 표시 여부 | `true` |
| `system.debug` | ES/RetroArch 디버그 로그 | `false` |

## 네트워크

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `system.ssh` | SSH 원격 접속 | `true` |
| `system.samba` | Samba 파일 공유 | `true` |
| `system.wifi.enabled` | WiFi 사용 (SSID/비밀번호는 ES WiFi 메뉴에서 별도 설정) | `true` |
| `system.remote_streaming` | 원격 화면 스트리밍(Sunshine/Moonlight) | `false` |

## 오디오

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `emulationstation.AudioCard` | 오디오 출력 디바이스(ALSA) | `default` |
| `global.audio_enable` | 오디오 출력 | `true` |
| `global.audio_latency` | 오디오 레이턴시(ms, 낮을수록 반응 빠르나 끊김 위험) | `32` |
| `system.volume` | 볼륨(0-100) | `80` |
| `emulationstation.AudioDevice` | ES 볼륨 컨트롤 ALSA mixer element | `Master` |

## EmulationStation

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `emulationstation.ThemeSet` | UI 테마 | `retropangui-slate` |
| `emulationstation.TransitionStyle` | 화면 전환 효과(`instant`/`fade`/`slide`) | `instant` |
| `emulationstation.ButtonLayout` | 버튼 방식(`nintendo`/`xbox`/`sony`) | `nintendo` |
| `emulationstation.ScreenSaverTime` | 스크린세이버 대기 시간(초, 0=비활성) | `300` |
| `emulationstation.ScreenSaverBehavior` | 스크린세이버 동작(`dim`/`black`/`slideshow`/`video`) | `dim` |
| `emulationstation.GamelistViewStyle` | 게임 목록 뷰 스타일(`automatic`/`basic`/`detailed`/`video`/`grid`) | `detailed` |
| `emulationstation.SaveGamelistsMode` | gamelist.xml 저장 시점(`always`/`on exit`/`never`) | `always` |
| `emulationstation.BackgroundMusic` | 배경음악(`/retropangui/share/music`) | `true` |
| `emulationstation.MenuRumble` | 메뉴 이동/선택 시 패드 진동 | `true` |
| `emulationstation.MenuRumbleStrength` | 메뉴 진동 세기(%) | `80` |
| `emulationstation.SaveStatePreview` | 게임 실행 전 세이브 스테이트 미리보기 | `true` |

## RetroArch (전역)

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `global.video_driver` | 비디오 드라이버(`vulkan`/`gl`) | `vulkan` |
| `global.video_aspect_ratio_auto` | 화면 비율 자동 조정 | `true` |
| `global.video_scale_integer` | 정수 스케일링(픽셀 퍼펙트) | `false` |
| `global.video_smooth` | 비디오 스무딩 | `false` |
| `global.video_vsync` | 수직 동기화 | `true` |
| `global.rewind_enable` | 되감기 기능(성능 영향 큼) | `false` |
| `global.savestate_auto_save` | 게임 종료 시 자동 저장 | `false` |
| `global.savestate_auto_load` | 게임 시작 시 자동 불러오기 | `false` |
| `global.menu_driver` | RetroArch 메뉴 드라이버(`ozone`/`rgui`) | `ozone` |

## 시스템별 코어 선택

시스템마다 `system.<시스템명>.core=<코어 디렉토리명>` 형식으로 지정합니다(값은 `/usr/lib/libretro/` 하위 디렉토리명과 일치해야 함). 예:

| 항목 | 기본값 |
|------|--------|
| `system.nes.core` | `lr-nestopia` |
| `system.snes.core` | `lr-snes9x` |
| `system.psx.core` | `lr-pcsx-rearmed` |
| `system.pc.core` | `lr-dosbox-pure` |
| `system.scummvm.core` | `lr-scummvm` |

---

## 설정 변경 방법

EmulationStation 메뉴에서 대부분의 설정을 변경할 수 있습니다.
(**Start** 버튼 → 각 설정 메뉴)

파일을 직접 편집했다면 재부팅하거나 `apply_retropangui_conf.sh`를 실행해야 반영됩니다.
