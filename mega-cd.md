# 메가 CD / 세가 CD

RetroPangUI에서 세가 메가 CD(Sega CD) 게임을 실행하는 방법입니다.

---

## 코어 정보

| 항목 | 값 |
|------|-----|
| 코어 | PicoDrive |

[메가드라이브](megadrive), [세가 32X](consoles-32x)와 같은 코어를 공유합니다.

---

## ROM 배치

```
/retropangui/share/roms/segacd/
└── 게임명.cue + 게임명.bin   (또는 .iso, .chd, .zip)
```

---

## BIOS (필수, 지역별)

메가 CD는 지역에 맞는 BIOS 파일이 **반드시** 있어야 게임이 부팅됩니다. 플레이할 게임의 지역에 맞는 파일을 준비하세요.

```
/retropangui/share/bios/
├── bios_CD_U.bin   ← 북미(U) 타이틀
├── bios_CD_E.bin   ← 유럽(E) 타이틀
└── bios_CD_J.bin   ← 일본(J) 타이틀
```
