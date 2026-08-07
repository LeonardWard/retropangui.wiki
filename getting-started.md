# 시작하기

첫 부팅 후 기본적인 사용 방법을 안내합니다.

---

## EmulationStation 둘러보기

부팅이 완료되면 EmulationStation(ES) 메인 화면이 표시됩니다.
ROM이 없으면 시스템 목록이 비어있습니다. [파일 관리](file-management) 페이지를 참고해 ROM을 추가하세요.

기본 조작:
- **방향키 / 왼쪽 스틱**: 이동
- **A (또는 ×)**: 선택 / 실행
- **B (또는 ○)**: 뒤로
- **Start**: 메뉴 열기

자세한 내용은 [EmulationStation 사용법](emulationstation)을 참고하세요.

---

## 네트워크 연결

유선 LAN 케이블을 연결하면 자동으로 IP를 할당받습니다.
접속 주소: **`retropangui.local`** (mDNS 지원 환경)

IP 주소를 직접 확인하려면 → [IP 주소 찾기](discover-ip)

---

## SSH로 접속

```
주소: retropangui.local  (또는 IP 직접 입력)
사용자: root
비밀번호: pangui
```

자세한 내용은 [접근 (SSH / SFTP)](access)를 참고하세요.

---

## ROM 추가하기

Share 파티션(`/retropangui/share/roms/`)에 ROM 파일을 넣으면 됩니다.

| 방법 | 설명 |
|------|------|
| SD카드 직접 | PC에서 SD카드의 `share` 드라이브 → `roms/` 폴더에 복사 |
| SFTP | FileZilla 등으로 `sftp://root@retropangui.local` 접속 후 전송 |
| Samba | Windows 탐색기(Win+R)에서 `\\retropangui\SHARE` 접속 |

SFTP·Samba 계정 모두 `pangui`/`pangui`입니다(SSH root 계정과는 별개). Samba는 컴퓨터 이름만으로 접속이 안 될 수 있어 공유 폴더 이름(`\SHARE`)까지 붙여야 합니다 - 자세한 내용은 [파일 관리](file-management)를 참고하세요.

ROM을 추가한 후 ES에서 **Start → 게임 목록 업데이트**를 실행하세요.

자세한 내용은 [파일 관리](file-management)를 참고하세요.

---

## 더 알아보기

- [EmulationStation 사용법](emulationstation)
- [설정 파일](retropangui-conf)
- [특수 명령어 (핫키)](special-commands)
- [업데이트](update)
