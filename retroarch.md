# RetroArch

RetroArch의 고급 설정을 안내합니다.

---

## RetroArch 메뉴 진입

게임 실행 중 **핫키(Select) + A** 를 누르면 RetroArch 메뉴가 열립니다.

---

## 주요 설정 경로

| 설정 | 경로 |
|------|------|
| 비디오 | 설정 → 비디오 |
| 오디오 | 설정 → 오디오 |
| 입력 / 핫키 | 설정 → 입력 |
| 코어 옵션 | 빠른 메뉴 → 옵션 |
| 치트 | 빠른 메뉴 → 치트 |
| 세이브 / 스테이트 | 빠른 메뉴 → 세이브 |

---

## 설정 파일 위치

```
/retropangui/share/system/retroarch/retroarch.cfg
```

---

## 오디오 설정

| 설정 | 값 | 비고 |
|------|-----|------|
| 오디오 드라이버 | `alsathread` | 비블로킹, 권장 |
| 오디오 레이턴시 | `64ms` | 너무 낮으면 끊김 |

---

## 설정 오버라이드

특정 코어나 게임에만 설정을 다르게 적용하려면 →
[설정 오버라이드](configuration-override/retroarch-overrides) 참고
