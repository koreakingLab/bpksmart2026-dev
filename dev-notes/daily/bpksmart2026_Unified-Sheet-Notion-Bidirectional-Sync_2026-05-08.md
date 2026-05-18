# bpksmart2026 — Dev Note: Unified-Sheet-Notion-Bidirectional-Sync

> **📅 Date:** 2026-05-08 · **🗂️ Project:** bpksmart2026 · **🏷️ Main Task:** Unified-Sheet-Notion-Bidirectional-Sync
> **👤 Author:** Seonje · **🔖 Tags:** notion, google-sheets, bidirectional-sync, unified-schema, ux, subagent-driven

---

## TL;DR

신청·견적 데이터를 통합정보 시트(44컬럼) 하나로 일원화하고 Notion DB(39속성) 와 양방향 실시간 동기화. 시트는 raw 저장소로 후방화하고 관리자는 견적 웹페이지·노션 두 곳만 보면 운영 가능. 시트→노션은 즉시 push, 노션→시트는 5분 폴링 + 즉시 동기화 버튼. 운영 4필드 양방향, 나머지는 단방향 '되돌리기' 정책. 무한루프 방지는 bidirectional hash 로. 사진 업로드 시점도 step 5(완료 직전) → step 3(매칭 시작) 으로 옮기고 차단 모달 도입해 silent failure 차단.

---

## Today's Work

### ✨ `feat(schema)`: 통합정보 시트(44컬럼) + upsertUnified 사업자번호 매칭 + _safeSync 후크

**Status:** `completed`  
**Files changed:** `apps_script/Code.gs`, `apps_script/NotionSync.gs`

#### Context

신청 28컬럼 + 견적 16컬럼이 별도 시트라 운영자가 같은 회사의 신청·견적을 한 화면에서 보기 어렵고, 노션 동기화 대상 단위가 모호했음. '회사 단위' 단일 표가 필요했고, 같은 사업자가 재신청해도 페이지/노트가 보존되어야 했음.

#### Implementation

UNIFIED_COLS 44개(신청 28 + 견적 16, 충돌은 `quote*` prefix) 정의. `bizno` 가 unique 매칭 키. `upsertUnified(app, quote?)` 가 사업자번호로 row 매칭 후 insert/update. `doPost` 5개 case(saveApp/saveQt/updateApp/updateQt/deleteApps) 끝에 `_safeSync(label, fn)` 후크로 upsertUnified + pushToNotion 을 호출하되 try-catch 로 격리 — 노션 호출이 실패해도 시트 저장은 성공. `_enforceTextDate` 가 optional `colName` 을 받아 quoteDate 같은 추가 date 컬럼도 텍스트로 강제. `serializeRow` 가 빈 배열은 빈 셀로 저장(가독성), `_loadUnifiedByBizno` 가 number 컬럼의 빈 셀을 0 이 아닌 빈 문자열로 유지. `rebuildUnified()` 로 신청+견적에서 통합정보를 일괄 재구축(장애 복구용).

#### Key Code

**`apps_script/Code.gs`**

```javascript
// doPost 후크 표준 패턴 — 시트 저장은 성공, sync 는 격리
function _safeSync(label, fn) {
  try {
    fn();
  } catch (e) {
    Logger.log('[' + label + '] sync 실패 (격리): ' + e);
  }
}

// saveApp case 내부
appendRow(SN.APP, ...);
_safeSync('upsertUnified after saveApp', () => upsertUnified(data));
_safeSync('pushToNotion after saveApp', () => {
  var row = _loadUnifiedByBizno(data.bizno);
  if (row) pushToNotion(row);
});
```

__safeSync — 노션 실패가 시트 저장을 막지 않도록 격리_

#### Architecture Decisions (ADR)

**Decision:** 매칭 키는 사업자번호 (신청ID 가 아님)

- **Context:** 같은 사업자가 재신청할 때마다 신청ID 는 새로 발급되는데, 노션 페이지/메모는 회사 단위로 보존되어야 함.
- **Options considered:**
  - 신청 ID 키 (재신청 시 페이지 새로 생성)
  - 사업자번호 키 (재신청 시 같은 페이지 PATCH)
- **Chosen:** 사업자번호 키
- **Rationale:** 운영자가 회사별 히스토리/메모를 한 페이지에서 추적할 수 있어야 함. 재신청 시 같은 페이지 PATCH 로 운영자 메모 보존.
- **Consequences:** 사업자번호가 비어있거나 잘못 입력된 신청은 sync miss → silent skip. 검증 헬퍼(_check*) 가 이를 검출.

#### Problems & Solutions

**Problem:** 같은 사업자 재신청 시 통합정보의 견적 컬럼이 0/[] 로 잘못 표시

- **Root cause:** _loadUnifiedByBizno 가 빈 셀을 Number('')===0 으로 변환. serializeRow 가 빈 배열을 [] JSON 으로 직렬화
- **Solution:** _loadUnifiedByBizno 의 number 컬럼은 빈 셀이면 빈 문자열 유지, serializeRow 는 빈 배열을 빈 셀로 저장, formatItemsForNotion 도 빈 견적이면 빈 문자열 반환
- **Prevention:** _diagnoseLastQuoteSync(_force) 진단 함수로 누락 검출

**Problem:** 통합정보의 quoteDate 가 자동으로 datetime 변환되어 시간 잘림

- **Root cause:** _enforceTextDate 가 date 컬럼만 처리
- **Solution:** optional colName 파라미터 추가하고 quoteDate 도 호출

#### Learnings

- '회사 단위' 통합 표가 있어야 외부(노션) 와의 sync 단위도 자연스럽게 회사로 정의된다. 시트 분리 채로 sync 를 짜면 단위 충돌이 계속 생긴다.
- 후크는 항상 try-catch 격리. 부수 효과 실패가 본 작업(시트 저장) 을 막으면 안 된다.

---

### ✨ `feat(notion-sync)`: Notion 양방향 sync (39속성, 5분 폴링, 무한루프 방지, _sync_queue retry)

**Status:** `completed`  
**Files changed:** `apps_script/NotionSync.gs`

#### Context

운영자가 노션과 시트 양쪽을 봐야 했고, 노션 변경이 시트로 안 흘러 들어와 동기 부재. Notion Webhook 은 베타라 무료 플랜에서 못 씀. 양방향 sync 의 무한루프(시트→노션→시트→노션...) 도 차단해야 함.

#### Implementation

(1) `NOTION_PROP_MAP` 39속성 단일 매핑(영문 시트 컬럼 ↔ 한글 노션 속성). `BIDIRECTIONAL_FIELDS = ['status','manager','memo','quoteMemo']` 양방향. 나머지는 단방향 '되돌리기' — 노션에서 수정해도 매 sync 마다 시트값으로 자동 복원. (2) `ensureNotionSchema()` — 빈 DB 에 누락 속성을 GAS 가 자동 보충(옵션 C). (3) 시트→노션 push 는 `_safeSync` 후크로 즉시(<3초). 노션→시트는 GAS Time Trigger(5분) `syncFromNotion()` 이 `last_edited_time > LAST_SYNC_AT` 만 query → `_applyNotionPageToSheet` 가 양방향 4필드만 시트 cell 단위 setValue + 신청·견적 시트 동기 갱신 + 단방향 컬럼 되돌리기 push. (4) **무한루프 방지** — `pushToNotion` 성공 시 양방향 4필드 hash 를 `Script Properties: hash_<bizno>` 에 저장. `_applyNotionPageToSheet` 가 시트 hash 와 마지막 push hash 를 비교 — 같으면 노션 변경 적용(notion wins), 다르면 시트 우선(sheet wins) + 노션 덮어쓰기. (5) `_sync_queue` 시트(자동 생성) — Notion API 실패 시 적재, 다음 5분 폴링에서 재처리, 3회 실패 시 drop. (6) 즉시 동기화 버튼(`syncNotionNow`) — 사이드바에서 운영자가 폴링 안 기다리고 즉시 트리거.

#### Key Code

**`apps_script/NotionSync.gs`**

```javascript
// 무한루프 방지 — bidirectional hash 로 last-write-wins
function _bidirectionalHash(unifiedRow) {
  const subset = {};
  BIDIRECTIONAL_FIELDS.forEach(f => subset[f] = unifiedRow[f]);
  return Utilities.computeDigest(
    Utilities.DigestAlgorithm.MD5,
    JSON.stringify(subset)
  ).map(b => (b<0?b+256:b).toString(16).padStart(2,'0')).join('').slice(0,16);
}

// pushToNotion 성공 시 hash 저장
PropertiesService.getScriptProperties().setProperty('hash_'+bizno, _bidirectionalHash(row));

// _applyNotionPageToSheet 에서 비교
const sheetHash = _bidirectionalHash(currentSheetRow);
const lastPushHash = PropertiesService.getScriptProperties().getProperty('hash_'+bizno);
if (sheetHash === lastPushHash) {
  // 시트가 push 이후 변경 안 됨 → 노션 wins
} else {
  // 시트가 그 사이 변경됨 → sheet wins + 노션 덮어쓰기
}
```

_bidirectional hash 로 last-write-wins — 무한루프 차단의 핵심_

#### Architecture Decisions (ADR)

**Decision:** 양방향 범위는 운영 4필드(status/manager/memo/quoteMemo), 나머지는 단방향 '되돌리기'

- **Context:** 전체 39필드를 양방향으로 두면 노션의 자유로운 편집이 시트 raw 데이터를 오염시킴. 단방향만 두면 운영자가 노션에서 상태/메모를 못 바꿔 답답함.
- **Options considered:**
  - 전체 양방향 (편집 자유, 데이터 오염 위험)
  - 전체 단방향 (안전, 운영 답답)
  - 운영 4필드만 양방향 + 나머지는 되돌리기
- **Chosen:** 운영 4필드만 양방향 + 나머지는 되돌리기
- **Rationale:** 운영 단순화 + 데이터 안전을 모두 잡음. 노션에서 단방향 컬럼을 잘못 만져도 다음 sync 가 자동 복원해서 운영자가 안전하게 탐색.
- **Consequences:** BIDIRECTIONAL_FIELDS 리스트가 단일 출처. 운영 항목 추가 시 이 배열만 갱신하면 됨.

**Decision:** 양방향 충돌은 시트 우선 (sheet wins)

- **Context:** 같은 4필드를 시트와 노션에서 거의 동시에 수정한 경우.
- **Options considered:**
  - 노션 우선 (notion wins)
  - 시트 우선 (sheet wins) — hash 비교로 시트 변경 감지
  - 타임스탬프 비교
- **Chosen:** 시트 우선 + hash 비교
- **Rationale:** 시트는 raw 저장소(공급사가 직접 입력) 라 신뢰도가 더 높음. hash 비교로 시트 변경 여부를 정확히 감지.
- **Consequences:** 노션에서 변경 후 시트도 변경한 경우 노션 변경은 손실됨. 운영자가 둘 중 하나에만 입력하도록 가이드.

#### Problems & Solutions

**Problem:** 노션 시간이 시트 KST 보다 +9시간 drift

- **Root cause:** _normalizeDate 가 timezone offset 없는 ISO string 생성 → Notion 이 UTC 로 가정하고 사용자 워크스페이스 KST 로 표시 시 +9시간
- **Solution:** time component 있을 때 '+09:00' offset 명시

**Problem:** 옵션 견적요약이 '0원' 으로 표시

- **Root cause:** frontend 옵션 스키마 {name,qty,price,unit} 인데 formatItemsForNotion 이 옛 {name,amount} 가정
- **Solution:** _optAmount(o) 헬퍼로 양 스키마 호환, qty>1 시 (N SET) 부가 표시

**Problem:** Retry-After 헤더 대소문자 다양

- **Root cause:** 정확한 대소문자만 체크
- **Solution:** case-insensitive iteration

**Problem:** Number('abc') || 0 으로 NaN 이 0 으로 저장

- **Root cause:** NaN 을 0 으로 fallback 하는 잘못된 패턴
- **Solution:** isNaN(n) ? null : n 로 변경. multi_select 비-JSON 단일값도 보존

#### Learnings

- 양방향 sync 의 무한루프는 cycle detection 보다 bidirectional hash + last-write-wins 가 훨씬 단순하고 견고.
- 외부 시스템의 시간대는 항상 명시적 offset 으로 보내야 한다. 타임존 없는 ISO 는 받는 쪽이 UTC 로 가정.
- 운영 발견 이슈 8건 중 5건이 데이터 변환/시간대/스키마 불일치 — 단위 테스트로 잡기 어려우니 실제 운영 데이터로 검증 단계 필수.

---

### ♻️ `refactor(ux)`: 신청 폼 사진 업로드를 step 3 으로 이동 + 중앙 차단 모달

**Status:** `completed`  
**Files changed:** `신청기업_장비신청.html`

#### Context

운영 중 silent failure 보고: 사진은 Drive 에 올라갔는데 시트엔 신청 정보가 없음. 옛 흐름은 step 5 진입 시 사진 업로드(5~30초) + saveApp 을 동시 실행 → 사용자가 '신청 완료' 보고 그 사이 창 닫음.

#### Implementation

사진 업로드 시점을 사용자가 능동 인지하는 시점(매칭 시작 = step 3 → step 4) 으로 이동. (1) `_uploadPhotosWithModal(company)` — 화면 중앙 차단 모달(max-width 460px, dim overlay, X 없음, ESC 무시, 외부 클릭 차단, beforeunload confirm) + 진행률 + 실패 시 [다시 시도]/[사진 없이 진행] 자율 복구. 최소 표시 시간 1.5초 + 완료 메시지 0.6초 = 2.1초로 빠른 네트워크에서도 사용자 인지 보장. (2) step 4 매칭 결과는 사진 URL 이 이미 확보된 상태에서 표시. (3) step 5 '신청 확정' 은 saveApp(1~3초) 만 — 사용자 닫기 위험 노출 시간을 5~30초 → 1~3초로 축소.

#### Key Code

**`신청기업_장비신청.html`**

```javascript
async function _uploadPhotosWithModal(company) {
  const start = Date.now();
  _openUploadModal();
  try {
    const urls = await apiUploadPhotos(/* files */);
    // 최소 표시 시간 1.5초 보장 → 사용자가 모달을 인지
    const elapsed = Date.now() - start;
    if (elapsed < 1500) await new Promise(r => setTimeout(r, 1500 - elapsed));
    _setUploadModalDone();
    await new Promise(r => setTimeout(r, 600));  // 완료 메시지 0.6s
    return urls;
  } catch (e) {
    _setUploadModalError(e);  // [다시 시도] / [사진 없이 진행]
    throw e;
  } finally {
    _closeUploadModal();
  }
}
```

_차단 모달 + 최소 표시 시간으로 silent failure 차단_

#### Architecture Decisions (ADR)

**Decision:** 사진 업로드는 사용자가 능동 인지하는 시점(매칭 시작) 으로 이동 + 차단 모달

- **Context:** 사진 업로드 ↔ saveApp 사이의 5~30초 갭에서 사용자가 창을 닫으면 Drive 사진은 있지만 시트엔 신청 없음 → silent failure.
- **Options considered:**
  - step 5 유지 + 진행률 표시만 추가
  - step 5 유지 + beforeunload confirm
  - step 3(매칭 시작) 으로 업로드 이동 + 차단 모달
- **Chosen:** step 3 이동 + 차단 모달
- **Rationale:** 사용자가 '매칭 결과를 받기 위해' 능동적으로 트리거하는 시점이라 닫지 않을 동기가 강함. 차단 모달로 인지 강화. 닫기 위험 노출 시간을 saveApp 1~3초로 축소.
- **Consequences:** step 3 의 매칭 시작이 약간 느려지지만, 사용자 의도(매칭 결과 보기) 에 맞춰 자연스러운 대기로 인지됨.

#### Problems & Solutions

**Problem:** 차단 모달이 1초 미만 표시되고 사라져 사용자가 인지 못함

- **Root cause:** 빠른 네트워크에서 사진 1장 업로드가 1초 미만 끝나거나 이미 URL 이라 shortcircuit
- **Solution:** 최소 표시 시간 1.5초 + 완료 메시지 0.6초 = 총 2.1초 강제

**Problem:** Chrome 광고/프라이버시 확장이 cross-origin POST 차단

- **Root cause:** 사용자 환경의 확장 프로그램. 코드 수준 우회 불가
- **Solution:** 명확한 실패 모달 + [다시 시도]/[사진 없이 진행] 자율 복구 + 운영자에게 시크릿 창 안내

#### Learnings

- Silent failure 는 '시점 이동' 으로만 해결되는 경우가 많다. 사용자에게 보이지 않는 시점의 부수 작업은 보이는 시점으로 옮겨야 한다.
- 차단 모달의 최소 표시 시간은 인지 보장을 위해 1.5초 이상이 필요하다. 빠른 응답에서도 사용자가 '뭔가 진행됐다' 를 인지해야 한다.

---

## Changes Summary

### Added

- 통합정보 시트(44컬럼) + UNIFIED_COLS / UNIFIED_ARR / UNIFIED_NUM 상수
- _sync_queue 시트 + 재시도 큐(3회 한도)
- apps_script/NotionSync.gs 신규(약 1300 lines)
- NOTION_PROP_MAP(39속성), BIDIRECTIONAL_FIELDS 4필드
- upsertUnified / rebuildUnified / _safeSync / _reconcileAfterDelete
- pushToNotion / syncFromNotion / _applyNotionPageToSheet
- archiveNotionPage / notionFetch(retry, case-insensitive Retry-After)
- ensureNotionSchema 자동 보충(옵션 C)
- 사이드바 노션 즉시 동기화 버튼 + syncNotionNow
- 신청 폼 _uploadPhotosWithModal 중앙 차단 모달 + 자율 복구

### Changed

- 사진 업로드 시점: step 5 → step 3(매칭 시작)
- doPost 5개 case 에 _safeSync 후크 + trace 로그
- _enforceTextDate optional colName 지원 — quoteDate 도 텍스트 강제
- serializeRow 빈 배열은 빈 셀로 저장
- _loadUnifiedByBizno number 컬럼 빈 셀은 빈 문자열 유지

### Fixed

- 재신청 시 통합정보 견적 컬럼이 0/[] 로 잘못 표시
- 노션 시간 +9시간 drift
- 옵션 견적요약이 '0원' 으로 표시
- Retry-After 헤더 대소문자 매칭
- Number('abc') || 0 → NaN 0 fallback 패턴
- 차단 모달이 빠른 네트워크에서 1초 미만 표시

---

## Next Steps

- [ ] 신청 단일 삭제 UI (의도적 제한했으나 필요성 발견 시 추가)
- [ ] 사진 업로드 부분 실패 감지 강화(현재는 전체 실패만)
- [ ] 양방향 범위 옵션 1 → 옵션 2 확장 (전화/이메일 등 텍스트성 컬럼)
- [ ] _sync_queue 누적 모니터링 자동 알림(20건 초과)
- [ ] Notion Webhook 정식 지원 시 폴링 → webhook 전환

---

## References & Links

- [Spec(SSOT)](docs/superpowers/specs/2026-05-08-통합정보-노션동기화-design.md)
- [17-task 계획서](docs/superpowers/plans/2026-05-08-통합정보-노션동기화.md)
- [노션 DB 39속성 카탈로그](docs/notion-sync/노션DB속성목록.md)
- [사용자 작업 체크리스트](docs/notion-sync/사용자작업체크리스트.md)
- [원본 dev note](docs/dev-notes/2026-05-08_통합정보_노션_양방향_동기화_개발노트.md)

---

## Claude Code Hints

> **For future Claude Code sessions reading this note:**
> 이 프로젝트의 데이터 모델은 통합정보 시트(44컬럼, bizno 가 unique 매칭 키) 가 중심. 노션 sync 는 NOTION_PROP_MAP 단일 출처 + BIDIRECTIONAL_FIELDS 4개만 양방향, 나머지는 '되돌리기'. 새 컬럼 추가 시 (1) UNIFIED_COLS (2) NOTION_PROP_MAP (3) 필요 시 BIDIRECTIONAL_FIELDS 3곳을 갱신해야 양방향 sync 가 자동 동작. doPost 의 부수 효과(노션 push 등) 는 반드시 _safeSync 로 try-catch 격리 — 시트 저장은 사이드 효과 실패에 영향받지 말아야 함. 사진 업로드 같은 시간 걸리는 부수 작업은 사용자 능동 인지 시점으로 옮기고 차단 모달 + 최소 표시 시간 1.5초.

**Reusable patterns introduced today:**

- `_safeSync(label, fn) 후크 격리` — doPost 등의 본 작업 뒤에 부수 효과(외부 API 호출) 를 try-catch 로 격리. 부수 효과 실패가 본 작업을 막지 않도록. (see `apps_script/NotionSync.gs`)
- `bidirectional hash + last-write-wins` — 양방향 sync 의 무한루프 방지. push 시 hash 저장 → 다음 inbound 에서 시트 현재 hash 와 비교 → 같으면 inbound 적용, 다르면 시트 우선 + 외부 덮어쓰기. (see `apps_script/NotionSync.gs`)
- `ensure*Schema 자동 보충` — 외부 시스템 스키마를 우리가 정의하고, 빈 상태에서 누락 속성을 코드가 자동 추가. 사용자 설치 비용 최소화. (see `apps_script/NotionSync.gs`)
- `_sync_queue 재시도 큐(3회 한도)` — 외부 호출 실패 시 GAS 시트에 적재 → 다음 폴링에서 재처리 → 3회 실패 시 drop + 운영자 로그. 외부 인프라 없이 GAS 내부에서 retry. (see `apps_script/NotionSync.gs`)
- `사용자 능동 인지 시점 + 차단 모달 + 최소 표시 시간` — Silent failure 위험이 있는 부수 작업은 사용자가 '매칭 시작' 등 능동적으로 트리거하는 시점으로 이동, 차단 모달 + 최소 표시 1.5초 + 자율 복구 버튼. (see `신청기업_장비신청.html`)
- `외부 API 시간 항상 명시적 timezone offset` — ISO 문자열을 외부로 보낼 때는 +09:00 같은 명시적 offset 필수. 받는 쪽이 UTC 가정하지 않도록. (see `apps_script/NotionSync.gs`)
