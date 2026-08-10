# 설정 파일 (retropangui.conf)

RetroPangUI의 시스템 설정은 `retropangui.conf` 파일에 저장됩니다.

---

## 파일 위치

```
/retropangui/share/system/retropangui.conf
```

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

## 오디오

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `global.audio_enable` | 오디오 출력 | `true` |
| `global.audio_latency` | 오디오 레이턴시(ms, 낮을수록 반응 빠르나 끊김 위험) | `32` |
| `system.volume` | 볼륨(0-100) | `80` |

오디오 출력 장치 선택은 ES **SOUND SETTINGS → AUDIO CARD** 메뉴에서 PulseAudio sink 목록을 직접 조회해서 처리하므로(선택 즉시 `pactl set-default-sink`), 이 conf 파일에 별도로 저장되는 항목이 없습니다.

## EmulationStation

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `emulationstation.ThemeSet` | UI 테마 | `retropangui-slate` |
| `emulationstation.TransitionStyle` | 화면 전환 효과(`instant`/`fade`/`slide`) | `instant` |
| `emulationstation.ButtonLayout` | A/B 버튼 교체 여부(`nintendo`=교체, `xbox`=교체 안 함). ES 메뉴에선 CONTROLLER SETTINGS → SWAP BUTTONS A/B 토글로 노출 | `nintendo` |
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

## 코어(에뮬레이터) 선택

코어 선택은 두 계층으로 나뉩니다 - **게임별 개별 설정**과 **시스템 전체 설정값**은 서로 완전히 별개입니다.

| 계층 | 어디서 바꾸나 | 저장 위치 | 적용 범위 |
|------|--------------|-----------|-----------|
| 게임별 개별 설정 | 게임 목록에서 **X** → 게임 정보 화면의 **EMULATOR** 항목 | 그 게임의 `gamelist.xml` | 그 게임 하나만 |
| 시스템 전체 설정값 | **Start → EMULATOR SETTINGS** | `retropangui.conf`의 `system.<시스템명>.core=<코어>` | 그 시스템의, 개별 설정 안 한 모든 게임 |

시스템 전체 설정값은 그 시스템에 게임이 하나도 없어도(EMULATOR SETTINGS 목록엔 게임 유무와 무관하게 코어가 있는 시스템이 전부 표시됨) 바로 바꿀 수 있습니다.

실제 게임을 실행할 때 코어는 이 순서로 결정됩니다:

1. 게임별 개별 설정이 있으면 그 코어
2. 없으면 시스템 전체 설정값(위 표의 두 번째 줄)이 있으면 그 코어
3. 그것도 없으면 **default**(아래 참고)

두 화면 모두 목록에 `(Default)`가 붙은 코어가 하나 보이는데, 이건 **그 시스템에 내장된 고정 기준값**(빌드 시점에 정해짐, 시스템 전체 설정값을 바꿔도 이 표시는 안 움직임)입니다. "지금 실제로 뭐가 적용돼 있는지"는 목록에서 현재 선택돼 있는 항목(커서 위치)으로 표시되고, `(Default)`는 별개로 "원래 기준이 뭐였는지" 참고용입니다.

---

## 설정 변경 방법

EmulationStation 메뉴에서 대부분의 설정을 변경할 수 있습니다.
(**Start** 버튼 → 각 설정 메뉴)

파일을 직접 편집했다면 재부팅하거나 `apply_retropangui_conf.sh`를 실행해야 반영됩니다.
