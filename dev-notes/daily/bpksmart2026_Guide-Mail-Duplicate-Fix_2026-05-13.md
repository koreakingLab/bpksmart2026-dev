# bpksmart2026 — Dev Note: Guide-Mail-Duplicate-Fix

> **📅 Date:** 2026-05-13 · **🗂️ Project:** bpksmart2026 · **🏷️ Main Task:** Guide-Mail-Duplicate-Fix
> **👤 Author:** Seonje · **🔖 Tags:** apps-script, notion-sync, guide-mail, idempotency, race-condition

---

## TL;DR

가이드 메일이 동일 행에 중복 발송되던 근본 원인을 끊어냄. boolean 컬럼의 시트↔노션 양방향 정규화 4건과, guide_sent_version 기반 버전 멱등성 + 발송 직전 TOCTOU 클리어 + pollAndSend 행단위 재확인을 도입. 진단/정리/회귀테스트 스크립트까지 정비해 1시간 관찰 동안 자동 발송 0건·체크박스 OFF 정상 동작 확인.

---

## Today's Work

### 🐛 `fix(notion-sync)`: Notion ↔ Sheet boolean 컬럼 정규화 (4개 패치)

**Status:** `completed`  
**Files changed:** `apps_script/NotionSync.gs`

#### Context

가이드 발송 후 노션 체크박스가 자동으로 다시 ON 되어 pollAndSend 가 재발송을 트리거하는 사례가 관찰됨. 원인 추적 결과 `_loadUnifiedByBizno`, `_toNotionValue`, `_applyNotionPageToSheet`, `_bidirectionalHash` 4개 함수가 boolean/checkbox 컬럼을 일관 없이 문자열·boolean 으로 섞어 다뤄, 양방향 동기화 비교에서 항상 '변경됨' 으로 판정되며 노션쪽 ON 값으로 덮어쓰던 문제.

#### Implementation

UNIFIED_BOOL[f] === 'boolean' 인 컬럼을 4개 경로 모두에서 strict boolean 으로 다루도록 정렬. (1) `_loadUnifiedByBizno` 가 UNIFIED_BOOL 을 인식해 시트 raw 값을 boolean 으로 정규화. (2) `_toNotionValue` checkbox 케이스를 strict 매칭(`v === true` 또는 `'true'`)으로. (3) `_applyNotionPageToSheet` 가 boolean 컬럼은 String() 으로 감싸지 않고 boolean 그대로 setValue — 시트 체크박스 셀이 "true"/"false" 문자열로 오염되던 경로를 차단. (4) `_bidirectionalHash` 는 boolean 컬럼을 hash 입력 단계에서 동일 정규화해 시트=true vs 노션=TRUE 가 동등 비교되도록.

#### Key Code

**`apps_script/NotionSync.gs`**

```javascript
Object.keys(changes).forEach(function(f) {
  const colIdx = UNIFIED_COLS.indexOf(f);
  if (colIdx >= 0) {
    const val = changes[f];
    let writeVal;
    if (UNIFIED_BOOL[f] === 'boolean') {
      // boolean 컬럼은 항상 boolean 으로 — 시트 체크박스 셀 유지
      writeVal = (val === true || String(val).toLowerCase() === 'true');
    } else if (Array.isArray(val)) {
      writeVal = JSON.stringify(val);
    } else {
      writeVal = (val == null ? '' : String(val));
    }
    unifiedSheet.getRange(targetRow, colIdx + 1).setValue(writeVal);
  }
});
```

__applyNotionPageToSheet — boolean 컬럼은 String() 감싸지 않고 boolean 으로 write_

#### Architecture Decisions (ADR)

**Decision:** boolean 컬럼은 4개 경로에서 strict boolean 으로 통일

- **Context:** 양방향 동기화에서 boolean/checkbox 타입을 어떤 경계에서 정규화할지 결정 필요. 시트 쪽이 '체크박스 셀' 과 '문자열 셀' 을 섞어쓰면 hash 비교가 항상 불일치로 떨어진다.
- **Options considered:**
  - 비교 직전(hash) 한 곳에서만 정규화
  - 노션 ↔ 시트 4개 경로 전부에서 strict boolean 으로 통일
  - boolean 컬럼은 항상 문자열로 보관
- **Chosen:** 노션 ↔ 시트 4개 경로 전부에서 strict boolean 으로 통일
- **Rationale:** 한 곳에서만 정규화하면 다른 경로가 시트 셀 자체를 문자열로 오염시키는 시점이 다시 발생. 4개 함수가 모두 동일한 규약을 따르도록 만들면 시트 자체가 단일 진실 표현(boolean 셀)을 유지함.
- **Consequences:** UNIFIED_BOOL 매핑이 4개 함수에서 모두 참조됨 — 새 boolean 컬럼 추가 시 UNIFIED_BOOL 만 갱신하면 동작이 일관됨.

#### Problems & Solutions

**Problem:** 발송 직후 노션 체크박스가 다시 ON 으로 돌아옴

- **Root cause:** 시트 boolean false → 노션 checkbox 비교가 문자열/boolean 혼용으로 항상 '변경됨' 으로 판정되어 노션 쪽 ON 값으로 덮어쓰던 문제
- **Solution:** _toNotionValue 의 checkbox 케이스를 strict 매칭으로 바꾸고, _bidirectionalHash 가 boolean 컬럼을 동일 정규화하도록 변경
- **Prevention:** 회귀 테스트 _test_bidirectionalHash_boolEquivalence, _test_toNotionValue_checkbox 추가

#### Learnings

- 양방향 동기화에서 타입 정규화는 비교 직전(hash)뿐 아니라 write 경로 4개 모두에서 일관해야 한다. 한 곳만 고치면 시트 셀 자체가 오염되어 다음 라운드에서 재발한다.
- Apps Script 시트 셀의 체크박스는 setValue('true') 와 setValue(true) 가 시각적으로는 같아도 hash 비교에서는 다르게 동작한다.

---

### ✨ `feat(guide-mail)`: guide_sent_version 기반 버전 멱등성 + TOCTOU 방어

**Status:** `completed`  
**Files changed:** `apps_script/GuideMail.gs`, `apps_script/Code.gs`

#### Context

기존 5분 idempotency 만으로는 (a) 가이드 본문이 갱신된 새 버전 발송 (b) 5분 경계에서 동시 폴링 두 케이스를 동시에 충족하기 어려움. 시간창에 의존하지 않는 단일 진실(single source of truth) 가 필요했다.

#### Implementation

`guide_sent_version` 컬럼 신설. `sendGuideForRow` 진입 시 (1) guide_sent_version >= guide_version && status=발송완료 면 무조건 skip — 시간창에 의존하지 않는 버전 가드. (2) 발송 직전에 guide_send_request=false 를 먼저 클리어해 TOCTOU 윈도 차단. (3) 성공 시 guide_sent_version = 현재 guide_version 기록. 추가로 `pollAndSend` 가 큐에서 꺼낸 직후에도 다시 행 단위로 unified 시트를 재확인해 race condition 을 한 번 더 방어. 기존 5분 idempotency 는 Make 재시도/동시 폴링 안전망으로 보존.

#### Key Code

**`apps_script/GuideMail.gs`**

```javascript
// 버전 기반 멱등성 — 이 가이드 버전이 이미 발송 완료된 경우 skip
const curVer  = Number(unifiedRow.guide_version)      || 0;
const sentVer = Number(unifiedRow.guide_sent_version) || 0;
if (curVer > 0 && sentVer >= curVer && unifiedRow.guide_sent_status === GUIDE_STATUS.SENT) {
  Logger.log('[sendGuideForRow] 버전 멱등성 skip — guide_version=' + curVer
    + ' guide_sent_version=' + sentVer + ' id=' + id);
  return { ok:true, skipped:'already sent for guide_version=' + curVer };
}

// TOCTOU 방어 — 발송 시도 전 guide_send_request 먼저 클리어
try {
  updateUnifiedRowFields(id, { guide_send_request: false });
} catch (e) {
  Logger.log('[sendGuideForRow] pre-clear 실패 (무시하고 계속): ' + e);
}
```

_sendGuideForRow — 버전 가드(시간 무관) + 발송 직전 send_request 사전 클리어_

#### Architecture Decisions (ADR)

**Decision:** 시간창(5분) idempotency 대신 버전 기반 멱등성을 1차 가드로

- **Context:** 5분 윈도는 (a) 가이드 본문 재발송 시점에 의도된 발송과 (b) 동시 폴링으로 인한 중복 발송을 같은 신호로 다루는 한계.
- **Options considered:**
  - 5분 idempotency 만 유지하되 시간을 늘림
  - 발송 행에 lock 컬럼을 두고 ProperyService 로 잠금
  - guide_sent_version 컬럼 신설하고 버전 동등이면 skip
- **Chosen:** guide_sent_version 컬럼 신설하고 버전 동등이면 skip
- **Rationale:** 시간창은 운영 의도와 멱등 의도를 구분하지 못함. 버전 키는 가이드 본문 변경 시 자연스럽게 다음 발송을 허용하고, 동일 버전 재진입은 무조건 차단함. 5분 윈도는 Make 재시도 안전망으로 잔존시킴 — 2단 방어.
- **Consequences:** 기존 행은 guide_sent_version 이 비어있어 backfill 필요. _repair_guideSendState 가 발송완료 행에 대해 현재 guide_version 으로 백필.

#### Problems & Solutions

**Problem:** 발송 직전 다른 트리거가 같은 행을 폴링해 두 번 발송

- **Root cause:** sendGuideForRow 가 멱등 체크를 통과한 직후 ~ 메일 전송 완료 직전 사이의 TOCTOU 윈도
- **Solution:** 발송 시도 전에 guide_send_request=false 를 선제 클리어 — 이후 어떤 트리거가 같은 행을 봐도 isRequested=false 로 skip
- **Prevention:** pollAndSend 도 큐에서 꺼낸 직후 행 단위로 다시 _loadUnifiedByBizno 재호출해 최신 상태 재확인

#### Learnings

- 멱등성은 시간창보다 도메인 키(version) 가 항상 안전하다. 시간창은 보조 안전망으로만 쓰자.
- TOCTOU 방어는 '체크 후 행동' 사이의 윈도를 좁히는 게 아니라, '행동 전에 다른 관찰자에게 보이는 신호부터 끄는' 패턴이 단순하고 견고하다.

---

### ✨ `feat(guide-mail)`: 진단(_audit_*) · 정리(_repair_guideSendState) · 회귀 테스트 러너

**Status:** `completed`  
**Files changed:** `apps_script/GuideMail.gs`

#### Context

운영 데이터에 이미 누적된 4가지 불일치(문자열 boolean, 발송완료+request truthy, guide_sent_version 미백필, 노션 체크박스 mismatch)를 안전하게 정상화하고, 동일 회귀를 막을 테스트 자산이 필요했다.

#### Implementation

(1) `_audit_guideSendState` / `_audit_notionGuideCheckbox` — READ-ONLY 진단. (2) `_repair_guideSendState` — dry-run 기본, 변경 대상 행만 노션 push, guide_sent_status/guide_sent_at/guide_version 등 민감 필드는 절대 손대지 않음. 편의 래퍼 `_repair_guideSendState_dryRun()` / `_repair_guideSendState_apply()` 제공. (3) `_test_all_guideDuplicateFix` — Task 1~7 의 단위 테스트 4종(loadUnifiedByBizno_boolean, toNotionValue_checkbox, bidirectionalHash_boolEquivalence, sendGuideForRow_versionIdempotency)을 한 번에 실행하는 회귀 러너. (4) `_test_notionSchemaSync` — 노션 DB 에 `가이드발송버전` 속성을 자동 추가하는 배포 보조.

#### Key Code

**`apps_script/GuideMail.gs`**

```javascript
// _repair_guideSendState — 4가지 불일치를 안전 정상화 (dry-run 기본)
//   (1) guide_send_request "true"/"false" 문자열 → boolean
//   (2) status=발송완료 인데 guide_send_request truthy → false
//   (3) 발송완료 + guide_sent_version 미백필 → 현재 guide_version 으로 백필
//   (4) 변경된 행만 노션 push
// 절대 변경 금지: guide_sent_status, guide_sent_at, guide_version, 신청·견적 필드
function _repair_guideSendState_dryRun() { return _repair_guideSendState({ dryRun:true }); }
function _repair_guideSendState_apply()  { return _repair_guideSendState({ dryRun:false }); }
```

__repair_guideSendState — dry-run 기본, 민감 필드 화이트리스트 외 변경 금지_

#### Architecture Decisions (ADR)

**Decision:** 정리 스크립트는 항상 dry-run 기본, apply 는 별도 래퍼

- **Context:** 운영 시트와 노션 페이지를 동시에 건드리는 일괄 작업은 되돌리기 어렵다.
- **Options considered:**
  - _repair_guideSendState(true|false) 인자 하나로 처리
  - dryRun=true 기본 + 별도 래퍼 _apply() 제공
  - 확인 다이얼로그 추가
- **Chosen:** dryRun=true 기본 + 별도 래퍼 _apply() 제공
- **Rationale:** Apps Script Editor 에서 함수 선택만으로 실행되는 환경에서, 인자 누락 시 가장 안전한 쪽으로 떨어지도록 함. apply 는 별도 함수명을 명시해야만 실행됨.
- **Consequences:** Apps Script Editor 함수 드롭다운에서 _repair_guideSendState_apply 가 보여 실수 가능성은 남지만, 함수명이 명시적이라 의도하지 않은 호출 위험은 낮다.

#### Problems & Solutions

**Problem:** 기존 운영 행 2건이 status=발송완료 인데 guide_send_request=true 인 상태

- **Root cause:** 오늘 이전 발송 경로에서 send_request 클리어 누락 + boolean 문자열 오염이 겹친 결과
- **Solution:** _repair_guideSendState_apply 1회 실행으로 2건 모두 send_request=false 로 정정 + guide_sent_version=1 백필 + 노션 페이지 update push
- **Prevention:** 오늘 추가된 sendGuideForRow 의 pre-clear 가 향후 발생을 차단

#### Learnings

- 운영 데이터 정리 스크립트는 (1) READ-ONLY 진단 (2) dry-run (3) apply 3단을 분리해두면 검토와 롤백 모두 쉬워진다.
- 민감 필드 화이트리스트(절대 변경 금지 컬럼) 명시는 코드보다 commit 메시지/주석에 같이 남겨야 미래의 자신이 안 망가뜨린다.

---

## Changes Summary

### Added

- guide_sent_version 시트 컬럼 + 노션 '가이드발송버전' 속성
- _audit_guideSendState / _audit_notionGuideCheckbox (READ-ONLY 진단)
- _repair_guideSendState + _dryRun/_apply 래퍼
- _test_all_guideDuplicateFix 회귀 테스트 러너
- sendGuideNow / sendGuideForRow 진입·결과 로그
- _test_notionSchemaSync 배포용 노션 속성 동기화

### Changed

- _loadUnifiedByBizno: UNIFIED_BOOL 컬럼 인식 후 boolean 정규화
- _toNotionValue: checkbox 케이스 strict 매칭
- _applyNotionPageToSheet: boolean 컬럼은 boolean 으로 보존
- _bidirectionalHash: boolean 컬럼 정규화 후 비교
- sendGuideForRow: 버전 멱등성 + 발송 직전 send_request 사전 클리어
- pollAndSend: 발송 직전 행 단위 unified 재확인

### Fixed

- 가이드 메일 동일 행 중복 발송 (시간창 + boolean 오염 + TOCTOU 결합 원인)
- 발송 직후 노션 체크박스가 자동 ON 으로 되돌아가던 회귀 경로
- 운영 시트 2개 행의 send_request truthy 잔존 상태

---

## Next Steps

- [ ] 1시간 관찰을 24~72시간 관찰로 확장하고 sent 폴더 / Failed 실행 로그 모니터링
- [ ] guide_sent_version 백필 누락 신규 행이 생기지 않는지 _audit_guideSendState 를 주간 cron 으로 돌리기 검토
- [ ] Notion ↔ Sheet 의 다른 boolean 컬럼(예: 향후 추가될 컬럼)도 UNIFIED_BOOL 기준으로 자동 회귀 테스트에 편입

---

## References & Links

- [오늘 작업 계획서](docs/superpowers/plans/2026-05-13-guide-mail-duplicate-fix.md)
- [수작업 작업 노트(시작·종료 시각, 진단 로그 원본)](docs/dev-notes/2026-05-13_가이드중복발송_수정노트.md)

---

## Claude Code Hints

> **For future Claude Code sessions reading this note:**
> 이 프로젝트(bpksmart2026)는 Google Apps Script + Google Sheets + Notion DB + Make 를 조합한 가이드 메일 자동화 파이프라인이다. 시트 ↔ 노션 양방향 동기화에서 boolean/checkbox 컬럼은 반드시 UNIFIED_BOOL 매핑을 통해 strict boolean 으로 다루고, 4개 경로(_loadUnifiedByBizno, _toNotionValue, _applyNotionPageToSheet, _bidirectionalHash) 모두에서 일관 유지해야 한다. 가이드 발송 멱등성은 시간창이 아니라 guide_sent_version(도메인 키) 가 1차 가드 — 새 발송 로직을 만질 때 시간창에 다시 의존하면 안 된다. 운영 데이터 정리가 필요할 땐 _audit_* (READ-ONLY) → _repair_*_dryRun → _repair_*_apply 3단 패턴을 따른다.

**Reusable patterns introduced today:**

- `UNIFIED_BOOL 기반 boolean 정규화` — 양방향 동기화 4개 경로에서 boolean 컬럼을 strict boolean 으로 통일하는 패턴. 새 boolean 컬럼 추가 시 UNIFIED_BOOL 매핑만 갱신하면 4개 함수가 자동으로 일관 동작. (see `apps_script/NotionSync.gs`)
- `버전 키 기반 멱등성(guide_sent_version)` — 시간창 대신 도메인 버전 키로 멱등성을 보장하는 패턴. sent_version >= current_version && status=완료 면 skip. 시간창은 보조 안전망으로 보존. (see `apps_script/GuideMail.gs`)
- `TOCTOU 사전 신호 클리어` — 행동 전에 다른 관찰자가 보는 트리거 플래그를 먼저 끄는 패턴. send_request=false 를 메일 발송 시도 직전에 선제 클리어해 동시 폴링 경로를 차단. (see `apps_script/GuideMail.gs`)
- `_audit / _repair_dryRun / _repair_apply 3단 운영 스크립트` — 운영 데이터 정정 시 항상 READ-ONLY 진단 → dry-run → apply 3단으로 분리. apply 는 별도 함수명으로 노출해 실수 호출 방지. 민감 필드(상태/타임스탬프/도메인 키) 는 화이트리스트 외 절대 변경 금지. (see `apps_script/GuideMail.gs`)
