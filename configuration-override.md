# 설정 오버라이드

특정 시스템 또는 게임 하나에만 다른 RetroArch 설정(비디오, 코어 옵션 등)을 적용하는 방법입니다.

> RetroArch 자체의 "빠른 메뉴 → 오버라이드 저장" 기능이 아니라, **ROM 폴더 안에 숨김 설정 파일을 직접 만들어두는 방식**입니다. 게임을 실행할 때마다 런처(`rpui-launcher`)가 이 파일들을 자동으로 찾아 적용합니다.

> 어떤 코어(에뮬레이터)를 쓸지는 여기가 아니라 [retropangui-conf](retropangui-conf#코어에뮬레이터-선택)에서 다룹니다.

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
② 시스템 자동 설정 (해상도·세이브 경로 등, 자동 계산)
        ↓
③ 컨트롤러 핫키 자동 설정 (연결된 패드에 맞춰 자동 계산)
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

## RA 자체 오버라이드 기능

RetroArch의 "빠른 메뉴 → 오버라이드 저장"은 기본적으로 꺼져 있습니다(`auto_overrides_enable = "false"`). 켜려면 `retropangui.conf`에 `global.auto_overrides_enable = true`를 추가하세요.

**켜면**:
- 저장 위치는 코어 자체 이름(`Snes9x` 등) 기준 폴더 - `.retroarch.cfg`와는 다른 파일입니다.
- 위 `.retroarch.cfg` 체인 전체보다 항상 나중에 적용되어 최종적으로 이깁니다.
