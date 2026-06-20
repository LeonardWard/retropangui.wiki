# Share (파일 공유)

Samba(SMB3)를 통해 네트워크로 파일을 공유합니다.

---

## 접속 방법

### Windows

탐색기 주소창에 입력:
```
\\retropangui-c5
```

또는 IP로 직접:
```
\\192.168.x.x
```

### Mac

Finder → 이동 → 서버에 연결:
```
smb://retropangui-c5
```

### Linux

```bash
# nautilus 등 파일 관리자에서 열기
smb://retropangui-c5/share
```

---

## 공유 폴더

| 공유명 | 실제 경로 | 내용 |
|--------|----------|------|
| `share` | `/retropangui/share/` | ROM, BIOS, 세이브 등 전체 |

---

## Samba 활성화/비활성화

**Start → 네트워크 설정 → Samba** 토글로 켜고 끌 수 있습니다.

또는 SSH에서:
```bash
# 활성화
/etc/init.d/S91ksmbd start

# 비활성화
/etc/init.d/S91ksmbd stop
```
