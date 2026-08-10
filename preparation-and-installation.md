# 준비 및 설치

RetroPangUI를 Odroid C5에 설치하는 방법을 안내합니다.

---

## 필요한 것

- Odroid C5 보드
- microSD 카드 (16GB 이상 권장) 또는 eMMC 모듈
- SD카드 리더기 (PC에서 플래싱 시)
- HDMI 케이블 + 모니터
- USB 컨트롤러

---

## 1단계: 이미지 준비

[GitHub Releases](https://github.com/LeonardWard/retropangui/releases) 페이지에서 최신 `.img` 파일을 다운로드합니다.

---

## 2단계: 이미지 플래싱

### Balena Etcher 사용 (Windows/Mac/Linux, GUI 권장)

1. [Balena Etcher](https://etcher.balena.io/) 설치
2. **Flash from file** → 다운로드한 `.img` 파일 선택
3. **Select target** → SD카드 선택
4. **Flash!**

### dd 명령어 (Linux)

```bash

sudo dd if=retropangui-odroidc5-x.x.img of=/dev/sdX bs=4M status=progress conv=fsync
```

> ⚠️ `of=` 에 잘못된 장치를 지정하면 데이터가 손실됩니다. 반드시 확인 후 진행하세요.
> /dev/sdX 는 실제 SD카드 장치로 변경 (lsblk 로 확인)

---

## 3단계: 첫 부팅

1. 플래싱된 SD카드를 Odroid C5에 삽입
2. HDMI 케이블과 컨트롤러 연결 후 전원 인가
3. **첫 부팅**: share 파티션(exFAT)을 자동 생성하고 재부팅합니다 (약 30초 소요)
4. **두 번째 부팅**: EmulationStation 메인 화면이 표시됩니다

---

## 파티션 구조

플래싱 후 SD카드는 세 개의 파티션으로 구성됩니다:

| 파티션 | 파일시스템 | 크기 | 용도 |
|--------|-----------|------|------|
| p1 | FAT32 | 3GB | 부트 (커널, initramfs) |
| p2 | ext4 | 1GB | overlay (설정 영구 저장) |
| p3 | exFAT | 나머지 | Share (ROM, BIOS, 세이브) |

p3(Share)는 Windows/Mac에서 SD카드 연결 시 `share` 드라이브로 인식됩니다.

---

## 재설치하려면?

별도의 "재설치" 절차는 없습니다 - 위 과정대로 SD카드에 이미지를 다시 플래싱하면 됩니다.

- 설정만 초기 상태로 되돌리고 싶다면 재설치 대신 [공장 초기화](reset-to-factory)를 먼저 시도해보세요.
- 재설치 전 ROM, 세이브, BIOS 등 Share 파티션의 데이터는 [백업](backups)해두세요.

---

## 다음 단계

- [시작하기](getting-started) — 첫 부팅 후 기본 사용법
- [파일 관리](file-management) — ROM, BIOS 파일 전송 방법
