# 이미지 쓰기 (플래싱)

RetroPangUI 이미지를 SD카드나 eMMC에 쓰는 방법입니다.

---

## Balena Etcher 사용 (GUI, 권장)

1. [Balena Etcher](https://etcher.balena.io/) 다운로드 및 설치
2. **Flash from file** → `.img` 파일 선택
3. **Select target** → SD카드 선택
4. **Flash!**

---

## dd 명령어 (Linux/Mac)

```bash
# 장치 확인
lsblk

# 플래싱 (/dev/sdX 를 실제 SD카드 장치로 변경)
sudo dd if=retropangui-odroidc5-x.x.img of=/dev/sdX bs=4M status=progress conv=fsync
```

> ⚠️ 잘못된 장치를 지정하면 시스템 디스크가 덮어씌워질 수 있습니다.

---

## eMMC 플래싱

eMMC는 Odroid C5를 SD카드로 부팅한 상태에서 내부 eMMC에 직접 플래싱할 수 있습니다:

```bash
# Odroid C5에서 SSH로 접속 후
dd if=/path/to/retropangui.img of=/dev/mmcblk0 bs=4M status=progress conv=fsync
```
