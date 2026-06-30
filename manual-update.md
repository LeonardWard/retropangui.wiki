# 수동 업데이트 (OTA)

네트워크 없이 수동으로 업데이트하는 방법입니다.

---

## 업데이트 파일 준비

GitHub Releases에서 `.squashfs` 파일을 다운로드합니다.

---

## USB로 전송 후 적용

1. `.squashfs` 파일을 USB에 복사
2. Odroid C5에 USB 연결 후 SSH 접속
3. 아래 명령 실행:

```bash
# USB 마운트 (자동 마운트 안 된 경우)
mkdir -p /mnt/usb
mount /dev/sda1 /mnt/usb

# 업데이트 파일 복사
cp /mnt/usb/retropangui-odroidc5-x.x.squashfs /boot/update/retropangui.update

# SHA256 검증 파일도 복사 (있는 경우)
cp /mnt/usb/retropangui-odroidc5-x.x.squashfs.sha256 /boot/update/retropangui.update.sha256

# 재부팅하면 자동 적용
reboot
```

---

## 롤백

업데이트 실패 시 이전 버전으로 복구:
```bash
mv /boot/retropangui.squashfs.old /boot/retropangui.squashfs
reboot
```
