# SDL2 jstest로 컨트롤러 테스트

컨트롤러가 제대로 인식되는지 확인하는 방법입니다.

---

## gamepad-test 도구

RetroPangUI에는 내장 테스트 도구가 포함되어 있습니다.

SSH로 접속 후:
```bash
gamepad-test
```

각 버튼을 누르면 입력 이벤트가 실시간으로 출력됩니다.

---

## 장치 목록 확인

```bash
cat /proc/bus/input/devices
```

`RetroPangUI P1` ~ `RetroPangUI P4` 항목이 보이면 가상 패드가 정상 동작 중입니다.

---

## jstest로 직접 테스트

```bash
# jstest 설치 여부 확인
ls /dev/input/js*

# js0 번 장치 테스트
jstest /dev/input/js0
```

버튼과 축 값이 화면에 표시됩니다. **Ctrl+C** 로 종료합니다.

---

## 컨트롤러가 인식 안 될 때

1. USB를 다시 꽂아보세요
2. `dmesg | tail -20` 으로 커널 인식 로그를 확인하세요
3. [문제 해결](tutorials-troubleshooting)을 참고하세요
