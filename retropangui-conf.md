# 설정 파일 (retropangui.conf)

RetroPangUI의 시스템 설정은 `retropangui.conf` 파일에 저장됩니다.

---

## 파일 위치

```
/retropangui/share/system/retropangui.conf
```

Share 파티션에 있으므로 PC에서 SD카드를 연결해 직접 편집할 수도 있습니다.

---

## 주요 설정 항목

| 항목 | 설명 | 기본값 |
|------|------|--------|
| `system.language` | 시스템 언어 | `ko_KR.UTF-8` |
| `system.timezone` | 시간대 | `Asia/Seoul` |
| `system.ssh` | SSH 서버 활성화 | `true` |
| `system.samba` | Samba 파일 공유 활성화 | `true` |
| `global.audio_enable` | 오디오 출력 | `true` |
| `emulationstation.Language` | ES UI 언어 | `ko` |
| `emulationstation.BackgroundMusic` | 배경음악 | `true` |

---

## 설정 변경 방법

EmulationStation 메뉴에서 대부분의 설정을 변경할 수 있습니다.
(**Start** 버튼 → 각 설정 메뉴)

변경 사항은 재부팅 후에도 유지됩니다 (overlay 파티션에 영구 저장).
