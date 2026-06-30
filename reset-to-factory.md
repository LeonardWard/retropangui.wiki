# 초기화

RetroPangUI 설정을 초기 상태로 되돌립니다.

---

## 설정만 초기화

overlay 파티션의 설정 파일을 삭제하면 기본값으로 복원됩니다.

SSH로 접속 후:
```bash
rm /retropangui/share/system/retropangui.conf
reboot
```

재부팅 시 기본 설정 파일이 자동 생성됩니다.

---

## 전체 초기화 (재설치)

모든 데이터를 지우고 처음부터 다시 시작하려면 이미지를 다시 플래싱합니다.

> ⚠️ ROM, 세이브 파일, 스크린샷 등 Share 파티션의 데이터는 별도로 백업하세요.

→ [준비 및 설치](../preparation-and-installation)
