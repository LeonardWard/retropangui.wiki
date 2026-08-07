# 블루투스

RetroPangUI에서 블루투스 기기(패드, 오디오 기기)를 페어링하는 방법입니다.

---

## ES 메뉴에서 페어링

**Start → 네트워크 설정 → 블루투스 기기**에서 주변 기기를 스캔하고 페어링할 수 있습니다. 블루투스 패드와 블루투스 오디오(이어폰/스피커) 모두 지원됩니다.

---

## SSH로 직접 제어 (고급)

```
rpui-bt live-devices [초]     # 주변 기기 실시간 스캔
rpui-bt trust-pad              # 컨트롤러 자동 스캔 + 페어링
rpui-bt trust-audio             # 오디오 기기 자동 스캔 + 페어링
rpui-bt list                   # 등록된 기기 목록
rpui-bt remove <MAC주소>        # 페어링 해제
```
