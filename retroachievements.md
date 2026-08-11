# RetroAchievements

RetroArch에 내장된 RetroAchievements(업적) 기능을 사용할 수 있습니다. [retroachievements.org](https://retroachievements.org) 계정이 필요합니다.

---

## 활성화 방법

ES 메뉴에는 아직 전용 설정 화면이 없어, `retropangui.conf`를 직접 편집해야 합니다.

```
/retropangui/share/system/retropangui.conf
```

아래 줄의 주석(`#`)을 지우고 계정 정보를 입력하세요:

```
global.cheevos_enable=true
global.cheevos_username=여기에_아이디
global.cheevos_password=여기에_비밀번호
```

저장 후 재부팅하면 적용됩니다.

---

## 현재 상태

기본값은 꺼짐(비활성)입니다. RetroArch 코어가 지원하는 시스템에서 사용할 수 있습니다.
