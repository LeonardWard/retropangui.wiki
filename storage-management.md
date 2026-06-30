# 저장장치 관리

RetroPangUI는 내장 eMMC 외에 USB 드라이브와 외장 SD카드를 share 파티션으로 사용할 수 있습니다.  
저장장치 감지·선택·전환은 **storage-mgr** 데몬이 담당하며, EmulationStation은 UI만 표시합니다.

---

## 지원 장치

| 유형 | 예시 | 비고 |
|------|------|------|
| 내장 eMMC | `/dev/mmcblk1p3` | 기본 share 파티션 |
| USB 드라이브 | `/dev/sda1` | 핫플러그 지원 |
| 외장 SD카드 | `/dev/mmcblk0p1` | 핫플러그 지원 |

---

## 외부 장치 연결 시

USB 드라이브 또는 외장 SD카드를 꽂으면 자동으로 감지되고, 다음 팝업이 표시됩니다.

```
USB (64GB) 이(가) 감지됐습니다.
게임과 세이브 파일을 여기에 저장하시겠습니까?

    [ 예 ]   [ 아니오 ]
```

- **예** — 저장장치 선택 메뉴로 이동합니다.
- **아니오** — 팝업을 닫고 현재 share를 유지합니다.

---

## 저장장치 선택 메뉴

메뉴에서 직접 저장장치를 선택할 수도 있습니다.

**Start → 시스템 설정 → 저장장치 선택**

목록에는 현재 감지된 모든 장치가 표시됩니다.

```
저장장치 선택

  > 내장 eMMC (112GB) (/dev/mmcblk1p3)
    USB (64GB) (/dev/sda1)
```

선택 후 저장하면 재부팅 여부를 묻는 창이 표시됩니다.

```
재부팅 후 새 저장장치로 share가 전환됩니다.
지금 재부팅하시겠습니까?

    [ 예 ]   [ 아니오 ]
```

---

## 전환 과정

저장장치 전환을 확인하면 다음 순서로 처리됩니다.

1. **storage-mgr**가 선택 명령을 수신
2. 대상 파티션에 `share/` 디렉토리 구조 생성 (최초 1회)
3. `/boot/retropangui-boot.conf`의 `sharedevice` 항목 업데이트
4. 재부팅 시 S61share 스크립트가 새 장치를 `/retropangui/share`에 마운트

> **주의**: 기존 share의 게임·세이브 파일은 자동으로 복사되지 않습니다.  
> 이전 데이터를 유지하려면 재부팅 전에 수동으로 복사하세요.

---

## 내부 동작 (참고)

storage-mgr는 부팅 시 init 스크립트(`S62storage-mgr`)에 의해 시작되는 C 데몬입니다.

- 부팅 시 `/sys/block`을 스캔해 장치 목록을 `/tmp/retropangui-storage-devices.json`에 기록
- udev netlink를 직접 수신해 핫플러그를 상시 감지
- 이벤트 발생 시 `/tmp/retropangui-storage-event`에 JSON 1줄 추가
- ES가 이벤트 파일을 5초마다 폴링해 팝업 표시
- 사용자 선택은 `/tmp/retropangui-storage-cmd`를 통해 storage-mgr에 전달

부트 디바이스(`/proc/mounts`의 `/boot` 마운트포인트 기준)는 목록에서 자동 제외됩니다.
