# 플레이스테이션 1

PCSX-ReARMed 코어를 사용해 PS1 게임을 실행하는 방법입니다.

---

## 준비물

- PS1 게임 파일 (ROM)
- PS1 BIOS 파일 (필수)

---

## BIOS 파일 준비

PS1 에뮬레이션에는 BIOS 파일이 **필수**입니다.

→ [BIOS 파일 준비](bios) 참고

---

## ROM 형식

| 형식 | 설명 |
|------|------|
| `.bin` + `.cue` | 가장 일반적인 형식 |
| `.img` + `.cue` | CD 이미지 |
| `.pbp` | PSP 압축 형식 (용량 절약) |
| `.chd` | CHD 압축 형식 |

멀티디스크 게임은 → [멀티디스크 관리](multidisc-m3u) 참고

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

## 아날로그 스틱 / 진동

DualShock 패드를 사용한다면:
- 아날로그 스틱과 진동이 기본 활성화되어 있습니다
- 아날로그 모드가 필요한 게임은 → [아날로그 모드 활성화](analog-mode) 참고

---

## 관련 페이지

- [BIOS 파일 준비](bios)
- [멀티디스크 관리 (M3U)](multidisc-m3u)
- [아날로그 모드 활성화](analog-mode)
