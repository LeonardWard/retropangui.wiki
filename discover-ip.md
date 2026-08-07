# IP 주소 찾기

Odroid C5의 IP 주소를 확인하는 방법입니다.

---

## mDNS 주소 사용 (권장)

같은 네트워크에 있다면 IP 주소 없이 이름으로 접속할 수 있습니다:

```
retropangui-c5.local
```

Windows에서 mDNS가 안 된다면 [Bonjour](https://support.apple.com/kb/DL999)를 설치하세요.

---

## 공유기 관리 페이지에서 확인

공유기 관리 페이지(보통 `192.168.1.1`)에 접속하면 연결된 장치 목록에서 IP를 확인할 수 있습니다.

---

## SSH 연결 후 확인

이미 접속이 된 상태라면:
```bash
ip addr show eth0
```

---

## ES에서 확인

EmulationStation 메뉴 → **Start → 네트워크 설정**에서 현재 IP를 확인할 수 있습니다.
