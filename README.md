# 리젤 · 양군 AI 오피스

양군의 AI 비서실 — 아이소메트릭 오피스 맵 · 대시보드 · 일정 · 작업실 · 바로가기 (모바일 PWA).

- `index.html` — 앱 전체 (데이터 내장, 외부 요청 없음 · `data.json`이 있으면 최신값으로 갱신)
- `data.json` — 원본 데이터 (KPI·카드·바로가기·오피스 구역/요원·작업실 시드)
- `assets/office-map.png` — 아이소메트릭 미니어처 오피스 배경 (3:2)
- `assets/` — 앱 아이콘
- `manifest.json` — 홈 화면에 추가할 때 쓰는 앱 정보

## 탭

| 탭 | 내용 |
| --- | --- |
| 🗺️ 오피스 맵 | 대회의실 · 리젤 지휘실 · 라운지 3구역 + 요원 5명. 구역·요원을 탭하면 상세 시트 |
| 📊 대시보드 | KPI 4칸 + 공모전·설문·전자책·일정 카드 |
| 📅 일정 | 일정·발표 11건 타임라인 |
| 📝 작업실 | 대기/진행/완료 카운터 + 새 지시 입력 + 상태 전환 (브라우저 `localStorage` 저장) |
| 🔗 바로가기 | 채널·도구 링크 12개 |

## 보는 법

아이폰 Safari에서 아래 주소를 연 뒤 **공유 → 홈 화면에 추가**하면 앱처럼 열립니다.

https://hyeonseoyang708-oss.github.io/rizel-office/

## 갱신하는 법

1. `data.json`을 고친다. (카드 항목은 `name`·`meta`·`status`, 바로가기는 `emoji`·`name`·`desc`·`url`)
2. `index.html`의 `<script id="dashboard-data">` 블록을 같은 JSON으로 바꾼다. (압축형 한 줄)
3. `main`에 커밋·푸시하면 GitHub Pages에 30~60초 뒤 반영된다.

작업실 항목은 사용자가 화면에서 추가·전환한 값이 `localStorage`(`yanggunOffice.tasks.v1`)에 우선하므로,
`data.json`의 `tasks.seed`는 "처음 상태"이고 화면의 **기본값 복원**으로 되돌린다.

## 공개 범위

공개 페이지이므로 실명·학교·은행·연락처는 넣지 않고 필명 `양군`만 쓴다.
