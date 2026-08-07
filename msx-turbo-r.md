# MSX Turbo-R

RetroPangUI에서 MSX turboR 게임을 실행하는 방법입니다.

---

## 코어: blueMSX (MSX1 / MSX2와 공유)

MSX turboR은 별도 코어가 아니라 **lr-bluemsx**(MSX1 · MSX2와 동일한 libretro 코어)를 재사용합니다.
실행 시 코어 옵션이 자동으로 `MSXturboR` 기종으로 설정되므로 사용자가 따로 설정할 필요는 없습니다.

---

## 게임 준비

1. 게임 파일을 `/retropangui/share/roms/msxturbor/`에 복사
2. ES에서 게임 선택 → A 버튼

BIOS는 코어에 내장된 기종 정의를 그대로 사용하므로 따로 준비할 필요가 없습니다. 다만 MSX1/MSX2에 쓰이는 무료 재배포용 C-BIOS와 달리, turboR은 코어 자체의 번들 정의를 그대로 쓰기 때문에 호환되는 게임 범위가 MSX1/MSX2보다 좁을 수 있습니다.

---

## MSX1 / MSX2와 차이

| | MSX1 | MSX2 | MSX turboR |
|---|---|---|---|
| 코어 | lr-bluemsx | lr-bluemsx | lr-bluemsx |
| ROM 폴더 | `msx1` | `msx2` | `msxturbor` |
| 기종 옵션 | `MSX` | `MSX2` | `MSXturboR` |

---

## 현재 상태

MSX1 · MSX2는 실기기에서 정상 구동이 이미 확인됐습니다.
MSX turboR 기종 옵션 추가는 최근 반영된 내용이라, 실기기 최종 검증이 진행 중입니다.
