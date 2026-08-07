# WiFi

RetroPangUI에서 WiFi를 연결하는 방법입니다.

---

## ES 메뉴에서 연결

**Start → 네트워크 설정 → WIFI 네트워크 선택**에서 주변 네트워크를 스캔하고, SSID를 선택한 뒤 비밀번호를 입력하면 연결됩니다.

설정은 `/var/lib/retropangui/wifi.conf`에 저장되어 재부팅 후에도 유지됩니다.

---

## WiFi 켜기/끄기

`retropangui.conf`의 `system.wifi.enabled` 값으로 WiFi 인터페이스 자체를 켜고 끌 수 있습니다(기본값: `true`).

---

## SSH로 직접 제어 (고급)

```
rpui-wifi list                 # 저장된 네트워크 목록
rpui-wifi scanlist              # 주변 네트워크 스캔
rpui-wifi enable <SSID> <비밀번호>
rpui-wifi disable
```
