# 화면 보호기

일정 시간 조작이 없으면 화면 보호기가 실행됩니다.

---

## 설정 방법

**Start → UI 설정 → SCREENSAVER SETTINGS**

| 항목 | 설명 |
|------|------|
| SCREENSAVER AFTER | 화면 보호기가 시작되기까지의 대기 시간 |
| SCREENSAVER CONTROLS | 화면 보호기 중 컨트롤러 입력 허용 여부 |
| SCREENSAVER BEHAVIOR | 아래 동작 방식 중 선택 |
| SYSTEM SLEEP AFTER | 화면 보호기와 별개로 시스템 절전 진입 시간 |

---

## 동작 방식(BEHAVIOR)

| 값 | 설명 |
|----|------|
| `dim` | 화면을 어둡게 표시 |
| `random video` | 게임 목록의 플레이 영상을 무작위 재생(영상 없으면 어둡게 대체) |
| `slideshow` | 게임 스크린샷 슬라이드쇼 |
| `web stream external` | 외부 URL 웹페이지 표시 |
| `web stream ondevice` | 기기에서 직접 웹페이지 렌더링 |
| `news ticker` | 뉴스 티커 표시 |

> ⚠️ `web stream ondevice`는 현재 Mali GPU 드라이버 버그로 보류 상태입니다 - 실행하면 크래시할 수 있으니 다른 모드를 사용하세요.

`random video`/`slideshow` 선택 시 각각 **VIDEO SCREENSAVER SETTINGS**, **SLIDESHOW SCREENSAVER SETTINGS** 하위 메뉴에서 세부 옵션을 조정할 수 있습니다.
