# 세가 32X 게임 실행

32X 게임을 실행하는 자세한 방법입니다.

---

## PicoDrive

RetroPangUI는 메가드라이브 · 메가 CD와 동일한 **PicoDrive** 코어로 32X를 실행합니다.

---

## 게임 준비

1. `.32x` 파일(또는 `.zip`/`.7z`)을 `/retropangui/share/roms/sega32x/`에 복사
2. ES에서 게임 선택 → A 버튼

---

## BIOS는 선택 사항

정품 32X BIOS 파일이 없어도 PicoDrive의 내장 구현으로 대부분의 게임이 정상 실행됩니다. BIOS를 직접 구했다면 아래 경로에 넣을 수 있습니다.

```
/retropangui/share/bios/
├── 32X_G_BIOS.BIN
├── 32X_M_BIOS.BIN
└── 32X_S_BIOS.BIN
```
