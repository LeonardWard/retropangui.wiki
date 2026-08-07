# Moonlight (원격 화면 스트리밍)

> ⚠️ 이 페이지는 "PC 게임을 이 기기로 스트리밍해서 플레이"하는 기능이 **아닙니다.** 방향이 반대입니다 - 이 기기의 화면을 다른 기기(PC/브라우저)로 내보내서 원격으로 보고 조작하는 **디버깅/확인용 도구**입니다.

---

## 이게 뭔가요

RetroPangUI는 [Sunshine](https://github.com/LizardByte/Sunshine)(Moonlight 호환 스트리밍 서버)을 내장하고 있어, 다른 기기에서 Moonlight 클라이언트나 브라우저로 이 기기의 화면을 원격으로 볼 수 있습니다. 화면 확인이 어려운 상황(예: TV 없이 원격 점검)에서 쓰기 위한 용도입니다.

---

## 활성화 방법

기본적으로 꺼져 있습니다. `retropangui.conf`에서 켤 수 있습니다.

```
/retropangui/share/system/retropangui.conf
```

```
system.remote_streaming=true
```

저장 후 재부팅하면 다음 두 서비스가 시작됩니다:

| 서비스 | 접속 방법 |
|--------|----------|
| Sunshine | Moonlight 클라이언트 앱으로 접속 |
| moonlight-web-stream | 브라우저로 접속(앱 설치 불필요, WebRTC 중계) |

---

## 참고

일반 사용을 위한 기능이 아니라 원격 디버깅용 도구이므로, 평소에는 꺼둔 상태로 두는 것을 권장합니다.
