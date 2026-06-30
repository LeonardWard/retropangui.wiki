# 멀티디스크 관리 (M3U)

여러 장의 디스크로 구성된 PS1 게임을 편리하게 관리하는 방법입니다.

---

## M3U 파일이란?

`.m3u` 파일은 여러 디스크 파일을 하나의 목록으로 묶는 텍스트 파일입니다.
ES와 RetroArch에서 M3U를 사용하면 디스크 교체가 편리합니다.

---

## M3U 파일 만들기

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

---

## 디스크 교체

게임 중 디스크 교체가 필요하면:
**핫키 + A → 빠른 메뉴 → 디스크 컨트롤 → 디스크 꺼내기 → 디스크 번호 변경 → 디스크 삽입**
