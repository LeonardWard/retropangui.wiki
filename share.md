# Share (파일 공유)

Samba(SMB3, ksmbd)를 통해 네트워크로 파일을 공유합니다.

---

## 계정

| 항목 | 값 |
|------|-----|
| 사용자 | `pangui` |
| 비밀번호 | `pangui` |

> **보안을 위해 기본 비밀번호 변경을 권장합니다.** SSH([접근](access) 문서의
> `passwd`)와는 완전히 별도의 인증 저장소라 따로 바꿔야 합니다 - SSH로
> 접속해서:
> ```bash
> ksmbd.adduser -p 새비밀번호 pangui
> ```

---

## 접속 방법

### Windows

**Win + R** 키로 실행 창을 연 뒤 아래 경로를 입력하세요. 컴퓨터 이름만 입력하면(`\\retropangui`) Windows(특히 Windows 11)의 네트워크 정책 때문에 접속이 안 될 수 있어, **공유 폴더 이름까지 붙여야** 합니다.

```
\\retropangui\share
```

호스트명이 안 먹히면 IP로:
```
\\192.168.x.x\share
```

### Mac

Finder → 이동 → 서버에 연결:
```
smb://retropangui/share
```

### Linux

```bash
# nautilus 등 파일 관리자에서 열기
smb://retropangui/share
```

---

## 공유 폴더

| 공유명 | 실제 경로 | 내용 |
|--------|----------|------|
| `SHARE` | `/retropangui/share/` | ROM, BIOS, 세이브 등 전체 |

> 공유명은 대소문자를 구분하지 않습니다 - 실제 설정값은 `SHARE`(대문자)지만 `\\retropangui\share`(소문자)로 입력해도 그대로 접속됩니다(실기기 확인, 2026-08-07).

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
