# Apple II

RetroPangUI에서 Apple II(II / II+ / IIe / Enhanced IIe) 게임을 실행하는 방법입니다.

---

## 코어: linapple

Apple II는 libretro 코어가 아니라 **linapple**(standalone 에뮬레이터)로 직접 실행됩니다.
RetroArch를 거치지 않기 때문에 RetroArch의 세이브 스테이트 · 리와인드 · 핫키 메뉴는 적용되지 않습니다.

> 16비트 기종인 **Apple IIGS**는 완전히 다른 코어를 쓰는 별도 시스템입니다 → [Apple IIgs](apple-2gs) 참고.

---

## 게임 준비

1. `.dsk` 디스크 이미지를 `/retropangui/share/roms/apple2/`에 복사
2. ES에서 게임 선택 → A 버튼 (드라이브 1에 자동 삽입되어 부팅됩니다)

BIOS 파일은 필요 없습니다.

---

## 현재 상태

> 🧪 실기기 최종 검증이 진행 중입니다. 빌드는 확인됐고, 실제 기기에서의 구동 · 조이패드 입력 테스트는 아직 진행 중입니다.
