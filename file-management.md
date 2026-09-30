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
| 호스트 | `sftp://retropangui.local` |
| 사용자 | `root` (또는 `pangui`) |
| 비밀번호 | `pangui` |
| 포트 | `22` |

[FileZilla](https://filezilla-project.org/) 등 SFTP 클라이언트로 네트워크를 통해 파일을 전송합니다.

### 방법 3: Samba (Windows 탐색기)

컴퓨터 이름만 입력하면(`\\retropangui`) Windows(특히 Windows 11)의 네트워크 검색·게스트 폴백 정책 때문에 접속이 안 되는 경우가 많습니다. **공유 폴더 이름까지 붙여서** 접속하세요.

1. **Win + R** 키를 눌러 실행 창을 엽니다
2. 아래 경로를 입력하고 Enter:
   ```
   \\retropangui\share
   ```
   호스트명이 안 먹히면 IP로:
   ```
   \\192.168.x.x\share
   ```
3. 계정 정보를 물어보면 아래 표 값을 입력

| 항목 | 값 |
|------|----|
| 사용자 | `pangui` |
| 비밀번호 | `pangui` |

> Samba(SMB) 계정은 SSH/SFTP와 동일한 `pangui`/`pangui`를 씁니다. 기본
> 비밀번호는 보안을 위해 바꾸는 걸 권장하며, [Share](share) 문서에 방법이
> 있습니다 - SSH `passwd`로는 안 바뀌니 주의하세요.

---

## ROM 추가 후 목록 갱신

파일을 추가한 뒤 EmulationStation에서 목록을 갱신해야 합니다:

**Start 버튼 → 게임 목록 업데이트**

---

## BIOS 파일

일부 에뮬레이터는 BIOS 파일이 필요합니다.
`/retropangui/share/bios/` 폴더에 BIOS 파일을 넣으세요.

각 시스템별 필요한 BIOS 파일은 해당 [에뮬레이터](emulators) 페이지를 참고하세요.
