# 설정 오버라이드

특정 시스템 또는 게임 하나에만 다른 RetroArch 설정(비디오, 코어 옵션 등)을 적용하는 방법입니다.

> RetroArch 자체의 "빠른 메뉴 → 오버라이드 저장" 기능이 아니라, **ROM 폴더 안에 숨김 설정 파일을 직접 만들어두는 방식**입니다. 게임을 실행할 때마다 런처(`rpui-launcher`)가 이 파일들을 자동으로 찾아 적용합니다.

> 이 문서는 "그 코어가 어떻게 동작할지"(설정값)만 다룹니다. "어떤 코어(에뮬레이터)를 쓸지" 자체는 완전히 별개 주제로 [retropangui-conf](retropangui-conf#코어에뮬레이터-선택)에 정리돼 있습니다. 게임 하나를 실행할 때 전체 흐름은 이렇습니다:
>
> ```
> 1단계 - 어떤 코어를 쓸지 (retropangui-conf 문서 참고)
> 2단계 - 그 코어가 어떤 설정으로 동작할지 (이 문서)
> ```

---

## 오버라이드 파일 만들기

| 범위 | 파일 위치 | 예시 |
|------|----------|------|
| 시스템 전체 | `roms/<시스템>/.retroarch.cfg` | `roms/snes/.retroarch.cfg` |
| 하위 폴더 | `roms/<시스템>/<폴더>/.retroarch.cfg` | `roms/snes/Homebrew/.retroarch.cfg` |
| 게임 하나 | `<롬 파일 전체 이름>.retroarch.cfg` | `roms/snes/Super Mario World.zip.retroarch.cfg` |

파일 내용은 일반 `retroarch.cfg`와 같은 `키 = "값"` 형식입니다. 필요한 키만 적으면 됩니다 - 예를 들어 비디오 스무딩만 끄고 싶으면 파일에 `video_smooth = "false"` 한 줄만 있으면 됩니다. 코어 옵션(예: `snes9x_gfx_hires = "false"`)도 같은 파일에 같이 적으면 병합됩니다.

숨김 파일(`.`으로 시작)이라 SFTP/Samba 클라이언트에서 "숨김 파일 표시"를 켜야 보입니다.

---

## 적용 순서(우선순위)

여러 파일이 동시에 존재하면, **뒤에 적용되는 값이 앞의 값을 덮어씁니다**(같은 키를 여러 곳에서 지정했을 때만 의미가 있고, 겹치지 않는 키는 전부 합쳐져서 적용됩니다).

```
① /etc/retroarch.cfg (기본값, 읽기 전용)
        ↓
② 시스템 자동 설정 (해상도·세이브 경로 등, 매 실행마다 자동 계산 - 사용자가 만드는 파일 아님)
        ↓
③ 컨트롤러 핫키 자동 설정 (연결된 패드에 맞춰 자동 계산 - 마찬가지로 자동)
        ↓
④ retropangui.conf의 global.* 값 (SYSTEM SETTINGS에서 바꾸는 값들)
        ↓
⑤ roms/<시스템>/.retroarch.cfg  →  roms/<시스템>/<하위폴더>/.retroarch.cfg (바깥→안쪽 순서)
        ↓
⑥ <롬 파일>.retroarch.cfg  ← 가장 구체적, 최종 우선순위
```

①~④는 시스템 전체에 적용되는 기본값이고, 사용자가 직접 만드는 오버라이드는 **⑤(폴더 단위)와 ⑥(게임 단위)** 두 가지뿐입니다. 둘 다 만들어뒀다면 게임별 파일(⑥)이 최종적으로 이깁니다.

---

## 예시

`roms/snes/Super Mario World.zip`을 실행할 때 아래 파일이 전부 있다면:

```
roms/snes/.retroarch.cfg              → video_smooth = "true"
roms/snes/Super Mario World.zip.retroarch.cfg → video_smooth = "false"
```

이 게임만 `video_smooth`가 `false`로 실행되고, SNES의 다른 게임들은 `.retroarch.cfg`의 `true`가 적용됩니다.

---

## RetroArch 자체 오버라이드를 쓰고 싶다면

RetroArch에는 원래 "빠른 메뉴 → 오버라이드 저장"이라는 자체 기능이 있습니다. 이 프로젝트는 위에서 설명한 방식(`.retroarch.cfg` 체인)을 기본으로 쓰기 때문에 **이 기능은 기본적으로 꺼져 있습니다**(`auto_overrides_enable = "false"`).

켜고 싶다면 `retropangui.conf`의 `global.auto_overrides_enable`을 `true`로 설정하세요. 단, 켜면 아래 사항에 주의하세요:

- 저장 위치는 코어가 자체 보고하는 이름(예: `Snes9x`, `PCSX-ReARMed`) 기준 폴더입니다 - 위에서 설명한 `.retroarch.cfg`와는 완전히 다른 파일입니다.
- **RA 자체 오버라이드가 저장되어 있으면, 위의 `.retroarch.cfg` 체인 전체보다 항상 나중에 적용되어 최종적으로 이깁니다.** ROM 폴더에 `.retroarch.cfg`를 만들어도 반영 안 되는 것처럼 보인다면 이게 원인일 수 있습니다.
- 정확한 저장 경로는 RetroArch 설정의 `rgui_config_directory` 값에 따라 달라지므로, 켜서 쓰려면 이 값을 원하는 경로로 직접 지정해두는 걸 권장합니다.
