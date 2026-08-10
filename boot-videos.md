# 부팅 영상

RetroPangUI는 커널 부팅 직후, EmulationStation이 뜨기 전에 짧은 스플래시 영상을 재생합니다.

---

## 동작 방식

| 항목 | 값 |
|------|-----|
| 기본 파일 | `/usr/share/retropangui/splash/splash.mp4` |
| 사용자 폴더 | `/retropangui/share/splash/` |
| 재생 방식 | `mpv --vo=drm`(하드웨어 DRM 출력) |
| 해상도 | 720p60Hz 고정 |

---

## 커스터마이징

`/retropangui/share/splash/`에 `.mp4` 파일을 하나 이상 넣으면, 부팅할 때마다 그중 하나를 무작위로 골라 재생합니다. 폴더가 비어 있으면 기본 영상이 재생됩니다.

```
/retropangui/share/splash/
├── intro1.mp4
├── intro2.mp4
└── intro3.mp4
```