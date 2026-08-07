# 네오지오

RetroPangUI에서 SNK 네오지오(Neo Geo) 게임을 실행하는 방법입니다.

---

## 코어 정보

| 항목 | 값 |
|------|-----|
| 코어 | FinalBurn Neo (FBNeo) |

[아케이드](emulators-arcade), [네오지오 CD](consoles-neo-geo-cd)와 같은 코어를 공유합니다.

---

## ROM 배치

```
/retropangui/share/roms/neogeo/
└── 게임명.zip
```

일반 아케이드 롬셋과 같은 형식(MAME류 zip 롬셋)을 사용합니다.

---

## BIOS (필수)

네오지오 공용 BIOS가 있어야 대부분의 타이틀이 부팅됩니다.

```
/retropangui/share/bios/fbneo/neogeo.zip
```

> `roms/arcade/` 폴더 안에 같이 넣어도 인식됩니다.

---

## 현재 상태

> 🧪 실기기 최종 검증이 진행 중입니다.
