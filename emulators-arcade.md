# 아케이드

RetroPangUI에서 아케이드(MAME류 롬셋) 게임을 실행하는 방법입니다.

---

## 코어 우선순위

아케이드는 하나의 시스템으로 통합되어 있고, 게임 롬셋에 맞는 코어가 아래 순서로 자동 시도됩니다:

| 순위 | 코어 |
|------|------|
| 1 | [FinalBurn Neo (FBNeo)](fbneo) |
| 2 | [MAME 2003-Plus](arcade-mame) |
| 3 | MAME 2010 |

대부분의 CPS1/CPS2/CPS3, 네오지오류 게임은 FBNeo로 실행되고, FBNeo가 지원하지 않는 구형/특수 롬셋은 MAME 계열이 보완합니다.

---

## ROM 배치

```
/retropangui/share/roms/arcade/
└── 게임명.zip
```

일반적인 MAME 표준 zip 롬셋 형식을 그대로 사용합니다. BIOS가 필요한 롬셋(네오지오 등)은 [네오지오](consoles-neo-geo) 페이지를 참고하세요.

---

## 참고 시스템

네오지오/네오지오 CD는 같은 FBNeo 코어를 쓰지만 별도 시스템으로 분리되어 있습니다 → [네오지오](consoles-neo-geo), [네오지오 CD](consoles-neo-geo-cd)

> ⚠️ Naomi, Atomiswave, Sega Model 3, Daphne 등 다른 배포판에 있는 별도 아케이드 기판 시스템은 RetroPangUI에서 지원하지 않습니다.

---

## 현재 상태

> 🧪 실기기 최종 검증이 진행 중입니다.
