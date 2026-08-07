# 접근 (SSH / SFTP)

네트워크를 통해 Odroid C5에 원격으로 접속하는 방법입니다.

---

## SSH 접속

| 항목 | 값 |
|------|-----|
| 주소 | `retropangui-c5.local` (또는 IP 직접 입력) |
| 사용자 | `root` (또는 `pangui`) |
| 비밀번호 | `pangui` |
| 포트 | `22` |

### Windows (PowerShell 또는 명령 프롬프트)

```powershell
ssh root@retropangui-c5.local
```

### Mac / Linux (터미널)

```bash
ssh root@retropangui-c5.local
```

---

## SFTP 파일 전송

FileZilla, WinSCP, Cyberduck 등 SFTP 클라이언트를 사용합니다.

| 항목 | 값 |
|------|-----|
| 프로토콜 | SFTP |
| 호스트 | `retropangui-c5.local` |
| 사용자 | `root` (또는 `pangui`) |
| 비밀번호 | `pangui` |
| 포트 | `22` |

> Samba(SMB) 파일공유는 계정이 다릅니다 → [파일 관리](file-management) 참고.

---

## SSH 활성화/비활성화

**Start → 네트워크 설정 → SSH** 토글로 켜고 끌 수 있습니다.

---

## 비밀번호 변경

보안을 위해 기본 비밀번호를 변경하는 것을 권장합니다:
```bash
passwd
```
