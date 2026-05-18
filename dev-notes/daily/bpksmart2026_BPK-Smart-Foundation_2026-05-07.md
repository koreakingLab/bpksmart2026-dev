# bpksmart2026 — Dev Note: BPK-Smart-Foundation

> **📅 Date:** 2026-05-07 · **🗂️ Project:** bpksmart2026 · **🏷️ Main Task:** BPK-Smart-Foundation
> **👤 Author:** Seonje · **🔖 Tags:** foundation, spa, google-apps-script, dashboard, design-system

---

## TL;DR

BPK Smart 2026 SPA 의 토대를 정리하고 신청업체 관리 대시보드를 전면 재설계함. SWR 캐시·LockService+CacheService 폴더 관리·견적 version/isLatest 도입으로 백엔드 동시성·중복을 해소했고, 4박스 대시보드를 메트릭바(클릭 필터) + 풀폭 알림카드(중복/변경) + 한줄강제·컬럼리사이저 테이블 + 공정10/물품TOP5 차트 구조로 재구성. 견적 PDF 다운로드의 cross-origin 한계는 base64 + blob URL 패턴으로 우회.

---

## Today's Work

### ✨ `feat(performance)`: SWR 캐시 + LockService·CacheService 기반 회사 폴더 동시성

**Status:** `completed`  
**Files changed:** `공급기업_관리.html`, `신청기업_장비신청.html`, `common.js`, `api.js`, `apps_script/Code.gs`

#### Context

초기 페이지 로딩이 데이터 fetch 완료까지 빈 화면이었고, 신청 동시 제출 시 Drive 검색 인덱스 lag 로 같은 회사 폴더가 2개씩 만들어지는 버그가 있었음.

#### Implementation

(1) SWR 패턴 — 페이지 진입 시 localStorage 캐시(`SK.EQ`/`SK.APP`/`SK.QT`)로 즉시 렌더, 백그라운드 `apiCall('getAllData')` 후 재렌더 + 캐시 갱신. 첫 화면 < 200ms 보장. (2) Drive 폴더 생성은 `getOrCreateFolder` 안에서 `LockService.getScriptLock().waitLock(10000)` + `CacheService` 6시간 TTL 로 직렬화. 캐시된 폴더 ID 가 휴지통을 가리킬 수 있으므로 `isTrashed()` 확인 후 무시.

#### Key Code

**`apps_script/Code.gs`**

```javascript
function getOrCreateFolder(name, parentId) {
  const cacheKey = `folder:${parentId}:${name}`;
  const cached = CacheService.getScriptCache().get(cacheKey);
  if (cached) {
    const f = DriveApp.getFolderById(cached);
    if (!f.isTrashed()) return f;  // 휴지통 폴더는 무시
  }
  const lock = LockService.getScriptLock();
  lock.waitLock(10000);
  try {
    // 검색 → 없으면 생성 → 캐시
  } finally { lock.releaseLock(); }
}
```

_Drive 폴더 동시 생성을 LockService + CacheService 로 직렬화_

#### Architecture Decisions (ADR)

**Decision:** 초기 렌더는 SWR(localStorage 캐시) 로, 백엔드는 LockService 로 직렬화

- **Context:** GAS 단일 진입점에 동시 요청이 몰리면 Drive 검색 인덱스 lag 때문에 같은 폴더가 2개씩 생기고, 그동안 클라이언트는 빈 화면을 본다.
- **Options considered:**
  - 프론트는 spinner, 백엔드는 그대로 (간단)
  - 프론트 SWR + 백엔드 LockService + CacheService
  - Firestore 같은 별도 잠금 저장소 도입
- **Chosen:** 프론트 SWR + 백엔드 LockService + CacheService
- **Rationale:** GAS 환경 안에서 외부 의존 없이 실효성 있는 방법. SWR 은 캐시 무효화만 잘 다루면 사용자 체감 속도가 즉시. 폴더 직렬화는 6시간 캐시로 hot path 도 빠르게.
- **Consequences:** 캐시 무효화 책임이 클라이언트에 분산됨. 폴더가 휴지통으로 옮겨진 경우 캐시가 잘못된 ID 를 반환할 수 있어 `isTrashed()` 가드 필수.

#### Problems & Solutions

**Problem:** Drive 폴더가 회사당 2개씩 생성됨

- **Root cause:** Drive 검색 인덱스의 lag 로 동시 요청 시 둘 다 '없음' 응답을 받음
- **Solution:** LockService.getScriptLock() + waitLock(10000) 으로 폴더 생성 구간을 직렬화하고 CacheService 로 후속 조회 가속
- **Prevention:** isTrashed() 가드를 캐시 hit 경로에 항상 둠

#### Learnings

- GAS 환경에서는 외부 큐 없이도 LockService+CacheService 조합으로 실용적인 동시성 제어가 가능하다.
- SWR 은 첫 화면 체감 성능을 가장 싸게 끌어올리는 패턴 — 데이터 신선도는 백그라운드 갱신으로 흡수.

---

### ♻️ `refactor(ui)`: 신청업체 관리 대시보드 — 메트릭바 + 풀폭 알림카드 + 한줄강제 테이블

**Status:** `completed`  
**Files changed:** `공급기업_관리.html`

#### Context

기존 4박스 그리드(전체/신규/확정완료/검토수정중) 가 정보 위계가 불명확했고, 같은 회사가 여러 신청을 한 케이스(중복/변경) 가 테이블 안에 묻혀 운영자가 놓침. 또 신청 테이블이 `table-layout:auto` 라 컬럼 너비가 들쭉날쭉.

#### Implementation

(1) 상단을 메트릭바(전체신청/신규/확정완료 3박스) — 클릭 시 active 상태 + 하단 3px primary 라인 + 테이블 필터 동작. (2) 그 아래 풀폭 알림카드 — `groupAppsByBizno(applications)` 로 회사별 그룹화 후 hasDuplicates/hasChanges 로 분류, 좌측 7px 컬러 dot(초록/주황/보라) + vertical divider 로 시각 위계 부여. (3) 신청 테이블은 `table-layout:fixed` + colgroup + `white-space:nowrap` 으로 한 줄 강제, `_initColResizers` 로 컬럼 폭 드래그 + localStorage(`bpk_app_col_widths_v1`) 저장. (4) 기업명 컬럼 제거 — 그룹 헤더 행에 이미 회사명이 있어 중복. (5) 대시보드 차트는 공정 10종 고정 표시 + 물품 TOP 5(골드/실버/브론즈 강조).

#### Key Code

**`공급기업_관리.html`**

```css
.metric-bar { display:grid; grid-template-columns:repeat(3,1fr); gap:14px }
.metric { padding:20px 24px; min-height:104px;
          background:#fff; border:1px solid var(--g200);
          border-radius:var(--r); box-shadow:var(--sh) }
.metric:hover  { transform:translateY(-2px); box-shadow:0 6px 20px rgba(15,23,42,.08) }
.metric.active { background:#f5f8ff; border-color:var(--primary-l) }
.metric.active::after { content:''; position:absolute; left:0; right:0;
                        bottom:0; height:3px; background:var(--primary) }
```

_메트릭바 — 클릭 active 상태에 3px primary 하단 라인으로 시각 강조_

#### Architecture Decisions (ADR)

**Decision:** flex/grid 자식의 min-width:auto 기본값으로 인한 레이아웃 깨짐을 전역 안전망으로 차단

- **Context:** 메트릭바/알림카드/카드/콘텐츠가 좁은 화면에서 일부 잘려 보이는 현상. 자식 콘텐츠가 부모를 밀어내는 표준 동작 때문.
- **Options considered:**
  - 각 컴포넌트마다 max-width 개별 지정
  - 공통 안전망 CSS(.main-wrap/.content/.metric-bar 등에 min-width:0 + box-sizing:border-box)
  - JS 로 동적 width 계산
- **Chosen:** 공통 안전망 CSS
- **Rationale:** 신규 컴포넌트 추가 시에도 부모 클래스에 안전망이 적용되어 있어 자동 보호. 디자인 시스템 토큰화의 기본기.
- **Consequences:** min-width:0 이 ellipsis 처리와 결합되어 텍스트가 잘리지 않게 별도 처리 필요(table 셀의 nowrap+ellipsis).

#### Problems & Solutions

**Problem:** 신청 테이블이 wrap 되어 한 행이 여러 줄로 보임

- **Root cause:** table-layout 의 기본값 auto + 셀 텍스트가 nowrap 아님
- **Solution:** table-layout:fixed + colgroup 으로 너비 고정 + tbody td 에 white-space:nowrap; overflow:hidden; text-overflow:ellipsis
- **Prevention:** _initColResizers 로 사용자가 컬럼 폭을 조정하고 LS 에 저장 — 다른 데이터셋에서도 자동 적응

**Problem:** 알림 카드의 회사가 100+ 일 때 화면을 가림

- **Root cause:** max-height 미설정
- **Solution:** max-height:160px + 내부 스크롤

#### Learnings

- 정보 위계는 '같은 행에 모두 두기' 보다 '풀폭 분리' 가 훨씬 효과적이다. 메트릭과 알림은 의미가 다르므로 시각적으로도 분리해야 인지된다.
- 단색 SVG `<symbol>`+`<use>` 패턴은 currentColor 상속으로 톤 일관성을 보장하면서 컬러 이모지 의존을 끊는다.

---

### ✨ `feat(quote)`: 견적 version/isLatest + base64 cross-origin PDF 다운로드

**Status:** `completed`  
**Files changed:** `apps_script/Code.gs`, `공급기업_관리.html`, `신청기업_장비신청.html`

#### Context

(1) 견적 재발급 시 이전 버전을 잃지 않으면서 항상 '최신만' 노출해야 함. (2) 고객 페이지의 `<a download>` 가 Drive 의 cross-origin 응답으로 인해 다운로드 대신 새 탭만 열림.

#### Implementation

(1) `QT_COLS` 에 `version`/`isLatest`/`pdfHash`/`equipPdfHash` 추가. `saveQuoteWithVersion` 이 같은 appId 의 이전 버전 `isLatest=false` 로 토글 후 새 버전 +1 로 insert. (2) `getLatestQuotePdf({appId, includeBase64:true})` 가 PDF 를 base64 로 함께 반환 → 클라이언트가 `b64toBlob` + `URL.createObjectURL` + `<a download>` 패턴으로 진짜 다운로드. (3) 같은 회사에 견적이 여러 appId 에 흩어진 경우 우선 최신 신청의 appId 에서 검색, miss 면 회사 폴더 전체에서 `BPK_견적서_*.pdf` 최신 시간순 fallback. (4) pdfHash 동일 시 Drive 재업로드 skip 으로 속도 개선.

#### Key Code

**`공급기업_관리.html`**

```javascript
// GAS 측 — base64 인코딩된 데이터를 함께 반환
// getLatestQuotePdf({appId, includeBase64:true}) → { ok:true, url, base64:'JVBERi...' }
const blob = b64toBlob(res.base64, 'application/pdf');
const url = URL.createObjectURL(blob);
const a = document.createElement('a');
a.href = url; a.download = `BPK_견적서_${company}.pdf`;
a.click();
```

_Drive cross-origin 우회 — base64 → Blob → object URL → a.click_

#### Architecture Decisions (ADR)

**Decision:** PDF 다운로드는 항상 base64+blob 경로로 통일

- **Context:** Drive 의 직접 링크 다운로드는 호스트 환경(외부 도메인) 에서 cross-origin 으로 차단되거나 새 탭만 열림.
- **Options considered:**
  - Drive 직접 링크 + window.open
  - GAS 가 base64 로 PDF 를 반환 → 클라이언트가 blob URL 생성 + a.click
  - 프록시 서버 도입
- **Chosen:** GAS base64 + 클라이언트 blob URL
- **Rationale:** 추가 인프라 없이 호스트 환경에 무관하게 동작. base64 인코딩 비용은 평균 PDF 1MB 수준이라 무시 가능.
- **Consequences:** 응답 크기가 base64 만큼 늘어 ~33% 오버헤드. PDF prefetch 패턴으로 사용자 체감 다운로드 시간을 0 에 가깝게 줄임(다음날 작업).

#### Problems & Solutions

**Problem:** 같은 회사가 여러 신청을 했는데 잘못된 PDF 가 다운로드됨

- **Root cause:** apps.find(... bizno) 가 첫 번째 매칭만 반환 — 가장 최신 신청이 아님
- **Solution:** apps.filter + sort(date DESC) → [0]. 그 appId 에 견적이 없으면 회사 폴더 전체에서 BPK_견적서_*.pdf 최신 시간순 fallback

#### Learnings

- Drive 같은 다른 도메인 자원을 다운로드 시키려면 항상 자체 응답 + blob 우회가 필요하다. window.open 은 새 탭만 연다.
- 버전 컬럼만 두는 게 아니라 `isLatest` 플래그를 같이 두면 '최신만' 쿼리가 O(N) 스캔 없이 가능.

---

## Changes Summary

### Added

- SWR 패턴 + LockService/CacheService 폴더 동시성
- 견적 version/isLatest/pdfHash 컬럼 + 재발급 흐름
- 메트릭바(클릭 필터) + 풀폭 알림카드 + 한줄강제 테이블 + 컬럼 리사이저
- 공정 10종 고정 차트 + 물품 TOP5 순위 강조
- 단색 SVG <symbol>+<use> 아이콘 시스템

### Changed

- 신청 테이블 layout fixed + colgroup, 기업명 컬럼 제거
- 사이드바 컬러 톤 → 라이트 + 단색 아이콘

### Fixed

- Drive 회사 폴더 동시 생성 시 중복 폴더 생성
- 휴지통 폴더가 캐시에 남는 케이스(isTrashed 가드)
- 견적 v2 PDF cross-origin 다운로드 실패
- 같은 회사 다중 신청 시 잘못된 PDF 반환

---

## Next Steps

- [ ] 공정 10종 정의를 별도 JS 파일로 분리해 고객·공급사 양쪽 import (SSOT)
- [ ] 물품 빈도 차트 카운팅 정책(raw vs 확정만 vs 회사별 unique) 결정
- [ ] 메트릭바 모바일 반응형 (3컬럼 → 줄바꿈)

---

## References & Links

- [초기 발견 이슈](PROBLEMS.md)
- [적용 수정 사항](FIXES.md)
- [원본 dev note](docs/dev-notes/2026-05-07_BPK_Smart_2026_개발노트.md)

---

## Claude Code Hints

> **For future Claude Code sessions reading this note:**
> bpksmart2026 은 Vanilla HTML/JS + Google Apps Script + Google Sheets/Drive 만 사용하는 SPA 2개(공급기업_관리.html / 신청기업_장비신청.html) 구조. 외부 자원(Drive 등) 응답은 항상 cross-origin 차단을 가정하고 base64+blob URL 우회 패턴을 디폴트로 쓰자. Drive 폴더 조작은 반드시 getOrCreateFolder + LockService + CacheService + isTrashed 가드로. 신규 컴포넌트는 메트릭바와 동일한 안전망(min-width:0 + box-sizing:border-box) 을 부모에 두어 레이아웃 깨짐을 방지.

**Reusable patterns introduced today:**

- `SWR(localStorage) 즉시 렌더 + 백그라운드 갱신` — 페이지 진입 시 LS 캐시(SK.EQ/APP/QT)로 즉시 화면 그리고, getAllData 응답이 오면 재렌더 + 캐시 갱신. 첫 화면 < 200ms 보장. (see `공급기업_관리.html`)
- `LockService + CacheService + isTrashed 가드` — GAS 환경에서 Drive 폴더/리소스의 동시 생성 직렬화 + 캐시. 캐시 hit 경로에서 휴지통 체크 필수. (see `apps_script/Code.gs`)
- `base64 + Blob URL cross-origin PDF 다운로드` — Drive 같은 외부 도메인 자원을 진짜 다운로드 시키려면 GAS 가 base64 로 반환 → 클라가 b64toBlob+URL.createObjectURL+a.click. (see `공급기업_관리.html`)
- `version + isLatest 이중 키 버전 관리` — 같은 appId 의 이전 버전 isLatest=false 토글 후 새 버전 +1 insert. 모든 버전 보존 + '최신만' O(N) 스캔 없이 조회. (see `apps_script/Code.gs`)
- `단색 SVG <symbol> + <use> 아이콘 시스템` — 한 곳에 <symbol> 정의, currentColor 상속으로 부모 color CSS 가 색 결정. 컬러 이모지 의존 차단 + 톤 일관성. (see `공급기업_관리.html`)
