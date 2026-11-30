# 리젤 비서실

양군의 공모전·경품·전자책·일정 현황판 (모바일 PWA).

- `index.html` — 대시보드 (데이터 내장, 외부 요청 없음)
- `data.json` — 같은 데이터의 원본 (KPI·카드·바로가기)
- `assets/` — 리젤 히어로 이미지와 앱 아이콘
- `manifest.json` — 홈 화면에 추가할 때 쓰는 앱 정보

## 보는 법

아이폰 Safari에서 아래 주소를 연 뒤 **공유 → 홈 화면에 추가**하면 앱처럼 열립니다.

https://hyeonseoyang708-oss.github.io/rizel-office/

## 갱신하는 법

`data.json`을 고친 뒤 같은 내용을 `index.html`의 `dashboard-data` 스크립트 블록에 넣고 커밋하면 됩니다.
(카드 항목은 `name`·`meta`·`status` 세 칸, 바로가기는 `emoji`·`name`·`desc`·`url`.)
