# 김독서 연재 데스크 (Kim Dokseo Daily Shorts Desk)

내가 읽은 책과 관심 책의 핵심 요약·한 줄 메시지를 모아 매일 1편씩 쇼츠로 내보내는 개인 서재 보드입니다.
라이브: https://kim-dokseo-desk.vercel.app/

- 18권 기본 큐레이션 (교보 2026 구매 12권 + 맞춤 추천 6권) — `data/desk-state.json`의 `books`
- 매일 05:00 스케줄이 추가하는 추천 도서 10권 — `data/desk-state.json`의 `dailyBooks` (새 추천이 맨 앞)
- 사용자가 직접 추가한 책 — `data/desk-state.json`의 `customBooks` (또는 브라우저 `localStorage`)
- 상태: `queue`(대기) · `priority`(오늘 우선) · `done`(송출 완료) — `data/desk-state.json`의 `status` 맵
- 필터 탭: 전체 / 내 서재 (교보) / 관심 추천 / 오늘 우선 / 송출 완료 / **📊 성과 & R&D**
- **📊 성과 & R&D**: 상단 요약 카드(김독서 구독자·공개·예약·누적 조회 + 최신 R&D 한 줄)와 전용 탭에서 ① 5개 채널별 현황 ② 김독서 최근 영상별 조회수·상태 ③ R&D 개선 포인트를 한눈에 봅니다.
- 각 책의 **쇼츠 요청 문구 복사** 버튼으로 요청 문구를 클립보드에 복사해 럭키에게 붙여넣을 수 있습니다.
- 페이지는 열릴 때 `data/desk-state.json`을 먼저 `fetch`해 렌더링하고(캐시 방지 쿼리 포함), 브라우저 `localStorage`에 남은 수정분(`kd_status_<id>`, `kd_custom_books`, `kd_selected_book`)이 있으면 원격 데이터를 덮어쓰기/병합합니다. `data/desk-state.json`을 못 불러오면 `data/books.json` + `data/status.json` → 내장 기본값(18권 + 오늘 확인된 성과·R&D 스냅샷) 순으로 fallback합니다.
- 미니앱(`mini-apps/kim-dokseo-series/index.html`)도 같은 UI를 가지며, 오프라인이라 내장 스냅샷을 쓰고 `localStorage`의 `kd_analytics`·`kd_rnd`가 있으면 그 값을 우선 표시합니다.

## `data/desk-state.json` 형식 (스케줄이 갱신하는 파일)

```json
{
  "version": 1,
  "updatedAt": "2026-12-17T13:06:07+09:00",
  "books": [ { "id": "...", "ep": "EP.01", "source": "owned", "sourceLabel": "교보 2026.06", "category": "...", "title": "...", "author": "...", "hook": "...", "summary": "..." } ],
  "dailyBooks": [],
  "customBooks": [],
  "status": { "zero-to-one": "done", "tech-republic": "done", "inner-strength": "done", "entropy": "priority" },
  "selectedBook": { "id": "entropy", "ep": "EP.04", "title": "엔트로피", "author": "제레미 리프킨", "hook": "..." },
  "analytics": {
    "updated_at": "2026-12-17T13:06:07+09:00",
    "source": "YouTube Studio 확인값 (2026-12-17)",
    "channels": [
      { "id": "kim-dokseo", "name": "김독서", "handle": "@김독서7", "subscribers": 1, "videos": "3 공개 + EP.04 예약", "status": "운영 중", "note": "..." }
    ],
    "top_videos": [
      { "ep": "EP.04", "book": "엔트로피", "title": "...", "views": 0, "status": "예약", "published": "2026-12-18 13:00 KST", "url": "https://www.youtube.com/shorts/l9iwlA9H8hE" }
    ]
  },
  "rnd": {
    "updated_at": "2026-12-17T13:06:07+09:00",
    "source": "work/kimdokseo_rnd_log.md",
    "latest": [ "0~1.2초 썸네일 커버: ...", "오늘의 이슈 훅: ..." ],
    "next_check": "..."
  }
}
```

- **구조를 바꾸지 말고 값만 갱신**: `dailyBooks` 배열 맨 앞에 새 추천 10권을 추가(`{id, ep:"NEW", source:"rec", sourceLabel:"MM.DD 추천", category, title, author, hook, summary}`), `status["<책 id>"]`를 `"queue" / "priority" / "done"` 중 하나로 바꾸고, `updatedAt`을 ISO 8601(+09:00)로 갱신합니다.
- 상태 변경 예: `status["entropy"] = "done"`. 대기로 되돌릴 때는 키를 지우거나 `"queue"`로 설정합니다.
- `analytics.channels`의 각 항목은 `{id, name, handle, subscribers, videos, status, note}` — 확인되지 않은 값은 문자열 `"-"`. `analytics.top_videos`는 `{ep, book, title, views, status, published, url}` (`status`: `"공개"` / `"예약"`). `rnd.latest`는 문자열 배열.
- 미니앱에서도 최신 성과를 보이게 하려면 같은 `analytics`/`rnd` JSON을 미니앱 `localStorage`의 `kd_analytics`/`kd_rnd`에 `mini-app state set`으로 저장합니다(없으면 내장 스냅샷 표시).
- 수정 후 `git add data/desk-state.json && git commit -m "..." && git push origin main` → Vercel 자동 배포 → 페이지가 다음 열람 때 바로 반영합니다.
- 페이지는 `kd_daily_books`·`kd_custom_books`·`kd_status_*` 같은 미니앱식 키나 `books.json`/`status.json` 분리 파일도 읽을 수 있게 관대하게 처리하지만, 표준은 위 `data/desk-state.json` 하나입니다.

정적 단일 페이지(`index.html`)이며 Vercel로 배포됩니다. 페이지 빌드는 `work/kim-dokseo-web-sync/build_desk.py` (템플릿 `work/kim-dokseo-web-sync/base_miniapp.html`)가 웹·미니앱 두 버전과 `data/desk-state.json`을 함께 만듭니다.
