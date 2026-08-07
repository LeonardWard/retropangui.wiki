# 디스크 파일 변환

`.bin`/`.cue` 같은 원본 CD 이미지는 용량이 크고 파일이 여러 개로 나뉘어 관리가 번거롭습니다. `.chd`(Compressed Hunks of Data) 포맷으로 변환하면 용량을 줄이고 파일 하나로 관리할 수 있습니다.

RetroPangUI가 자체 제공하는 변환 도구는 없으며, MAME 프로젝트의 표준 도구인 **chdman**으로 PC에서 미리 변환해서 넣는 방식을 사용합니다.

```bash
chdman createcd -i 게임.cue -o 게임.chd
```

변환 후 `.chd` 파일만 ROM 폴더에 넣으면 됩니다. PS1/새턴/네오지오 CD 등 CD 기반 시스템에서 `.chd`를 지원합니다.
