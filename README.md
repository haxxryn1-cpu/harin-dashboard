# 하린님의 하루 · Daily Dashboard

매일 아침 브리핑에 맞춰 업데이트되는, 하린님만의 모바일 대시보드입니다.
정적 HTML 한 장이라 GitHub에 올리고 Netlify에 연결하면 폰 홈 화면에 앱처럼 설치할 수 있어요.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 대시보드 본체 (HTML + CSS + JS, 외부 라이브러리 없음) |
| `manifest.json` | 홈 화면 추가 시 앱 이름·아이콘·테마색 |
| `icon-180.png` / `icon-192.png` / `icon-512.png` | 홈 화면 아이콘 |

## 매일 업데이트하는 방법

`index.html` 안의 `const DATA = { ... }` 블록 **하나만** 고치면 화면 전체가 갱신됩니다.

- `updatedAt` / `updatedLabel` / `fullLabel` — 갱신 시각 표시
- `weather` — 현재 기온, 최고/최저, 강수확률, 습도, 미세먼지 등급
- `events[]` — D-Day 목록
  - `start` : 카운트다운 기준 시각 (ISO 8601, `+09:00`)
  - `end` : 기간 일정의 끝 (하루짜리면 `null`)
  - `tone` : `mint` `rose` `lav` `sun` `accent` 중 하나
- `todoGroups[]` — 체크리스트 (브라우저에 체크 상태 저장)
- `flight` — 제주 항공권 최저가

D-Day 숫자는 방문할 때마다 JS가 실시간으로 다시 계산하므로,
날짜만 맞으면 며칠이 지나도 자동으로 줄어듭니다. (`start` 이전이면 `D-n`,
기간 중이면 `진행 중`/`오늘 마감`, 지나면 `종료`)

## 매일 브리핑 후 갱신 절차

1. `index.html`의 `DATA` 블록에서 아래를 갱신
   - `updatedAt` / `updatedLabel` / `fullLabel` — 그날 브리핑 시각
   - `weather` — 구로구 현재·최고·최저·강수·습도·미세먼지
   - `events[]` — 지난 일정은 지우거나 `end`를 그대로 두면 자동으로 `종료` 표시
   - `todoGroups[]` — 끝난 항목은 `state: "done"`, 새 항목 추가
   - `flight` — 그날 조회한 최저가
2. 아래를 실행 (Netlify가 자동으로 다시 배포)

```bash
cd dashboard
git add -A && git commit -m "daily update: YYYY-MM-DD" && git push
```

3. 배포는 1~2분 뒤 반영되고, 폰 홈 화면 앱은 새로 열 때 최신 화면을 받습니다.

## 개인정보

이 파일에는 **주민등록번호, 상세 주소, 전화번호, 계좌·카드번호를 넣지 않습니다.**
일정 날짜, 기관명, 금액, 점수 같은 것만 담습니다. 저장소는 비공개로 유지하세요.

## Netlify 연결 (최초 1회)

1. https://app.netlify.com → `Add new site` → `Import an existing project`
2. `GitHub` 선택 → 이 저장소(`harin-dashboard`) 선택
   - 비공개 저장소라면 GitHub 권한 화면에서 이 저장소만 허용하면 됩니다.
3. Build command 비움, Publish directory `/` (또는 `.`)
4. 배포되면 `https://<사이트이름>.netlify.app` 주소가 생깁니다.

## 아이폰 홈 화면에 추가

1. 사파리에서 Netlify 주소 열기
2. 하단 공유 버튼 → `홈 화면에 추가`
3. 홈 화면 아이콘으로 열면 주소창 없이 앱처럼 뜹니다.
