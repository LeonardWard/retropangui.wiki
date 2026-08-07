# 파일 관리

ROM, BIOS, 세이브 파일을 Odroid C5로 전송하는 방법을 안내합니다.

---

## Share 파티션 구조

모든 사용자 파일은 Share 파티션(`/retropangui/share/`)에 저장됩니다.

```
share/
├── roms/           ← 게임 ROM 파일
│   ├── nes/
│   ├── snes/
│   ├── psx/
│   ├── dos/
│   └── scummvm/
├── bios/           ← BIOS 파일 (PS1 등)
├── saves/          ← 세이브 파일 및 스테이트
├── screenshots/    ← 스크린샷
├── music/          ← 배경음악 (mp3, ogg, flac 등)
└── system/         ← 설정 파일
    ├── retroarch/
    └── emulationstation/
```

---

## 파일 전송 방법

### 방법 1: SD카드 직접 연결

PC에 SD카드를 연결하면 `share` 드라이브로 인식됩니다 (exFAT).
`roms/` 폴더에 해당 시스템 폴더를 만들고 ROM을 복사합니다.

### 방법 2: SFTP (FileZilla 등)

| 항목 | 값 |
|------|----|
| 호스트 | `sftp://retropangui-c5.local` |
| 사용자 | `root` (또는 `pangui`) |
| 비밀번호 | `pangui` |
| 포트 | `22` |

[FileZilla](https://filezilla-project.org/) 등 SFTP 클라이언트로 네트워크를 통해 파일을 전송합니다.

### 방법 3: Samba (Windows 탐색기)

Windows 탐색기 주소창에 입력:
```
\\retropangui-c5
```
또는 IP 주소 직접 입력:
```
\\192.168.x.x
```

`share` 폴더가 보입니다. 드래그 앤 드롭으로 파일을 전송하세요.

| 항목 | 값 |
|------|----|
| 사용자 | `pangui` |
| 비밀번호 | `odroid` |

> Samba(SMB) 계정은 SSH/SFTP 계정과 다릅니다 - 위 표를 사용하세요.

---

## ROM 추가 후 목록 갱신

파일을 추가한 뒤 EmulationStation에서 목록을 갱신해야 합니다:

**Start 버튼 → 게임 목록 업데이트**

---

## BIOS 파일

일부 에뮬레이터는 BIOS 파일이 필요합니다.
`/retropangui/share/bios/` 폴더에 BIOS 파일을 넣으세요.

각 시스템별 필요한 BIOS 파일은 해당 [에뮬레이터](emulators) 페이지를 참고하세요.
