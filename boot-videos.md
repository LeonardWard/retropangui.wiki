# 부팅 영상

RetroPangUI는 커널 부팅 직후, EmulationStation이 뜨기 전에 짧은 스플래시 영상을 재생합니다.

---

## 동작 방식

| 항목 | 값 |
|------|-----|
| 기본 파일 | `/usr/share/retropangui/splash/splash.mp4` |
| 사용자 폴더 | `/retropangui/share/splash/` |
| 재생 방식 | `mpv --vo=drm`(하드웨어 DRM 출력) |
| 해상도 | 항상 720p60Hz 고정 |

사용자가 설정한 최종 해상도(4K 등)로 재생하면 기기 성능상 끊겨서, 항상 검증된 안전한 720p60Hz로 고정 재생합니다.

---

## 커스터마이징

`/retropangui/share/splash/`에 `.mp4` 파일을 하나 이상 넣으면, 부팅할 때마다 그중 하나를 무작위로 골라 재생합니다. 폴더가 비어 있으면 기본 영상이 재생됩니다.

```
/retropangui/share/splash/
├── intro1.mp4
├── intro2.mp4
└── intro3.mp4
```

[SD카드 직접 연결·SFTP·Samba](file-management) 어느 방법으로든 파일을 넣을 수 있습니다.
