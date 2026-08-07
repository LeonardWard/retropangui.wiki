# Apple IIgs

RetroPangUI에서 Apple IIGS(16비트) 게임을 실행하는 방법입니다.

---

## 코어: gsplus

Apple IIGS는 libretro 코어가 아니라 **gsplus**(KEGS 계열 standalone 에뮬레이터)로 직접 실행됩니다.
RetroArch를 거치지 않기 때문에 RetroArch의 세이브 스테이트 · 리와인드 · 핫키 메뉴는 적용되지 않습니다.

> 8비트 기종인 **Apple II**는 완전히 다른 코어를 쓰는 별도 시스템입니다 → [Apple II](apple-2) 참고.

---

## BIOS 준비 (필수)

Apple IIGS는 저작권이 있는 Apple 순정 펌웨어 ROM이 있어야 부팅됩니다. 직접 구해서 아래 경로에 넣어야 합니다.

```
/retropangui/share/bios/apple2gs.rom
```

이 파일이 없으면 에뮬레이터는 실행되지만 부팅 화면까지 도달하지 못합니다.

---

## 게임 준비

1. 디스크 이미지(`.2mg`, `.dsk` 등)를 `/retropangui/share/roms/apple2gs/`에 복사
2. ES에서 게임 선택 → A 버튼

> 디스크는 항상 슬롯 7(범용 슬롯)에 삽입되도록 고정돼 있습니다. 대부분의 디스크 포맷을 자동 인식합니다.

---

## 현재 상태

> 🧪 실기기 최종 검증이 진행 중입니다. 빌드는 확인됐고, 실제 기기에서의 구동 · 조이패드 입력 테스트는 아직 진행 중입니다.
