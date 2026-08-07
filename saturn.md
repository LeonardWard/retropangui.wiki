# 세가 새턴

RetroPangUI에서 세가 새턴(Sega Saturn) 게임을 실행하는 방법입니다.

---

## 코어 정보

| 항목 | 값 |
|------|-----|
| 코어 | YabaSanshiro |

---

## ROM 배치

```
/retropangui/share/roms/saturn/
└── 게임명.cue + 게임명.bin   (.iso, .chd, .ccd, .mds 등도 지원)
```

---

## BIOS (택 1, 필수)

아래 중 하나가 있어야 게임이 부팅됩니다. 직접 구해서 배치하세요.

```
/retropangui/share/bios/
├── saturn_bios.bin   ← 1순위 탐색
├── sega_101.bin      ← 일본 리전용
└── mpr-17933.bin     ← 북미/유럽 리전용
```

---

## 알려진 제약

- **멀티디스크(m3u) 미지원**: 코어 자체에 디스크 교체 기능이 없습니다. 여러 장으로 구성된 게임은 1번 디스크의 `.cue`를 직접 실행하세요.
- **하드웨어 가속(Vulkan) 미지원**: OpenGL/GLES 렌더링만 지원합니다. 평소 성능은 양호하지만 인트로 영상(FMV) 구간에서 다소 끊길 수 있습니다.

---

## 현재 상태

실기기에서 정상 동작이 확인됐습니다.
