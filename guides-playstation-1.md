# 플레이스테이션 1

PCSX-ReARMed 코어를 사용해 PS1 게임을 실행하는 방법입니다.

---

## 준비물

- PS1 게임 파일 (ROM)
- PS1 BIOS 파일 (필수)

---

## BIOS 파일 준비

PS1 에뮬레이션에는 BIOS 파일이 **필수**입니다.

| 파일명 | 지역 |
|--------|------|
| `scph1001.bin` | 미국 (NTSC-U) |
| `scph5500.bin` | 일본 (NTSC-J) |
| `scph5502.bin` | 유럽 (PAL) |

모든 지역의 게임을 플레이하려면 세 개 모두 준비하는 것을 권장합니다.

```
/retropangui/share/bios/
├── scph1001.bin
├── scph5500.bin
└── scph5502.bin
```

소유한 플레이스테이션 1 본체에서 직접 BIOS를 추출해야 합니다(예: `psxbios` 도구). BIOS 파일은 Sony의 저작권 보호 대상이므로 직접 소유한 기기에서 추출하여 사용하세요.

게임 실행 후 BIOS 인트로 화면(메모리 카드/CD 아이콘)이 나타나면 정상입니다.

---

## ROM 형식

| 형식 | 설명 |
|------|------|
| `.bin` + `.cue` | 가장 일반적인 형식 |
| `.img` + `.cue` | CD 이미지 |
| `.pbp` | PSP 압축 형식 (용량 절약) |
| `.chd` | CHD 압축 형식 |

---

## ROM 배치

```
/retropangui/share/roms/psx/
├── 게임A.bin
├── 게임A.cue
├── 게임B.pbp
└── ...
```

---

## 멀티디스크 관리

**M3U** — 여러 장의 디스크로 구성된 게임을 하나의 목록으로 묶는 방법입니다.

예: 파이널 판타지 VII (3장)

```
/retropangui/share/roms/psx/
├── FFVII_disc1.bin
├── FFVII_disc1.cue
├── FFVII_disc2.bin
├── FFVII_disc2.cue
├── FFVII_disc3.bin
├── FFVII_disc3.cue
└── FFVII.m3u          ← 이 파일을 만들기
```

`FFVII.m3u` 내용:
```
FFVII_disc1.cue
FFVII_disc2.cue
FFVII_disc3.cue
```

게임 중 디스크 교체: **핫키 + A → 빠른 메뉴 → 디스크 컨트롤 → 디스크 꺼내기 → 디스크 번호 변경 → 디스크 삽입**

**PBP** — `.pbp`(PSP 압축 포맷)는 여러 장의 디스크를 파일 하나로 묶을 수 있는 포맷입니다. PCSX-ReARMed가 `.pbp`를 직접 지원하므로, 별도 설정 없이 그대로 ROM 폴더에 넣고 실행하면 됩니다.

---

## 아날로그 스틱 / 진동

DualShock 패드를 사용한다면 아날로그 스틱과 진동이 기본 활성화되어 있습니다.

일부 게임은 실행 중 컨트롤러의 **ANALOG 버튼**을 눌러야 아날로그 모드가 활성화됩니다. RetroArch에서는 **핫키 + A → 빠른 메뉴 → 컨트롤**에서 패드 타입을 변경할 수 있습니다:
- `joypad` → 디지털 패드 (아날로그 없음)
- `dualshock` → DualShock (아날로그 + 진동)
- `analog` → 아날로그 조이스틱

이 게임에만 적용하고 싶다면 [설정 오버라이드](configuration-override)의 게임별 `.retroarch.cfg` 방식을 사용하세요.

---

## 메모리 카드 관리

메모리 카드는 자동으로 생성·관리됩니다. 별도 설정 없이 게임을 저장하면 가상 메모리 카드 파일이 자동으로 만들어집니다.

저장 위치: `/retropangui/share/saves/` — 백업하려면 이 폴더를 통째로 복사하면 됩니다([백업 및 복제](backups) 참고).

---

## 디스크 파일 변환

`.bin`/`.cue` 같은 원본 CD 이미지는 용량이 크고 파일이 여러 개로 나뉘어 관리가 번거롭습니다. `.chd`(Compressed Hunks of Data) 포맷으로 변환하면 용량을 줄이고 파일 하나로 관리할 수 있습니다.

RetroPangUI가 자체 제공하는 변환 도구는 없으며, MAME 프로젝트의 표준 도구인 **chdman**으로 PC에서 미리 변환해서 넣는 방식을 사용합니다.

```bash
chdman createcd -i 게임.cue -o 게임.chd
```

변환 후 `.chd` 파일만 ROM 폴더에 넣으면 됩니다.
