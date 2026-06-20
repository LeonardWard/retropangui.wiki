# 플레이스테이션 1

PCSX-ReARMed 코어를 사용해 PS1 게임을 실행합니다.

---

## 지원 ROM 형식

| 형식 | 설명 |
|------|------|
| `.bin` + `.cue` | 일반적인 CD 이미지 |
| `.img` + `.cue` | CD 이미지 |
| `.pbp` | PSP 압축 형식 |
| `.chd` | RetroArch CHD 압축 |

---

## ROM 배치

```
/retropangui/share/roms/psx/
├── 게임명.bin
├── 게임명.cue
└── ...
```

---

## BIOS (필수)

PS1 게임은 BIOS 파일이 **반드시 필요**합니다.

```
/retropangui/share/bios/
└── scph1001.bin  (또는 scph5500.bin)
```

→ [BIOS 파일 준비](../../tutorials/games/guides/playstation-1/bios) 참고

---

## 코어 정보

| 항목 | 값 |
|------|-----|
| 코어 | PCSX-ReARMed |
| 버전 | r26l |
| 진동 | DualShock 진동 지원 |
| 아날로그 | DualShock 아날로그 스틱 지원 |

---

## 튜토리얼

- [BIOS 파일 준비](../../tutorials/games/guides/playstation-1/bios)
- [멀티디스크 관리](../../tutorials/games/guides/playstation-1/multidisc-m3u)
- [아날로그 모드 활성화](../../tutorials/games/guides/playstation-1/analog-mode)
