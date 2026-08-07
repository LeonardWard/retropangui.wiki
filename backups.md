# 백업 및 복제

RetroPangUI에는 전용 백업 도구가 따로 있지 않습니다. 아래처럼 수동으로 백업하세요.

---

## ROM · 세이브 · BIOS (Share 파티션)

Share 파티션은 exFAT라 SD카드를 PC에 꽂으면 그대로 보이는 드라이브입니다. `roms/`, `saves/`, `bios/`, `screenshots/`, `music/` 폴더를 통째로 복사하면 됩니다. SFTP/Samba로 네트워크를 통해 백업해도 됩니다([파일 관리](file-management) 참고).

---

## 시스템 설정 (overlay 파티션)

설정 파일은 `/retropangui/share/system/`(ES/RetroArch/Kodi 설정 등)에 있습니다. 이 폴더도 Share 파티션 안에 있으므로 위와 같은 방법으로 함께 백업됩니다.

---

## 전체 SD카드 복제

기기 자체를 통째로 복제하려면 SD카드를 `dd`로 이미지화하면 됩니다(PC에서):

```bash
sudo dd if=/dev/sdX of=retropangui-backup.img bs=4M status=progress
```
