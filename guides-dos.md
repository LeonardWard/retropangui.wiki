# DOS

DOSBox Pure 코어를 사용해 DOS 게임을 실행하는 방법입니다.

---

## DOSBox Pure

RetroPangUI는 **DOSBox Pure** 코어를 사용합니다.
DOSBox Pure는 RetroArch에 최적화된 DOSBox 버전으로, 스테이트 저장/불러오기를 지원합니다.

---

## 게임 파일 배치

```
/retropangui/share/roms/dos/
├── 게임A/               ← 게임 폴더
│   ├── GAME.EXE
│   └── (기타 파일들)
└── 게임B.zip            ← ZIP으로 압축된 게임
```

DOSBox Pure는 폴더 또는 ZIP 파일을 직접 지원합니다.

---

## 게임 실행

ES에서 DOS 게임 폴더 또는 ZIP 파일을 선택하면 DOSBox Pure가 실행됩니다.
첫 실행 시 어떤 `.exe`/`.bat`/`.com` 파일을 실행할지 선택하는 화면이 나타납니다.

선택 후 **[Run this program every time]** 을 선택하면 다음번 실행부터는 바로 시작됩니다.

---

## 마우스 사용

DOS 게임 중 상당수는 마우스 조작이 필요합니다.

**게임패드로 조작**:
- **오른쪽 스틱**: 마우스 이동
- **R2**: 왼쪽 클릭
- **L2**: 오른쪽 클릭

**USB 마우스 직접 연결**: 기기에 직접 연결하면 인식됩니다 — 실제 마우스 움직임이 그대로 전달되어 게임패드보다 정밀한 조작이 가능합니다.
