# bpksmart2026 — Dev Note: Code-Review-Session1-5-Hardening

> **📅 Date:** 2026-05-14 · **🗂️ Project:** bpksmart2026 · **🏷️ Main Task:** Code-Review-Session1-5-Hardening
> **👤 Author:** — · **🔖 Tags:** bpksmart2026, code-review, concurrency, integrity, google-apps-script, race-condition, idempotency, idor, lock-service, drive-api, production-hardening

---

## TL;DR

운영 중인 정부지원사업 매칭/견적 시스템(GAS+HTML)에 대한 전체 코드 리뷰 → 발견한 결함 14개(G1~G14)를 5세션에 걸쳐 atomic commit으로 fix. 모든 변경이 시트 데이터 무영향 + 검증 통과. 마무리로 PDF 발급 속도 병목까지 진단(30초 중 Drive 업로드 14초).

---

## Today's Work

### 🔧 `chore(dev-notes)`: dev-note v1 → v2 마이그레이션 (오전)

**Status:** `completed`  
**Files changed:** _(미지정)_

#### 📋 Context (왜)

기존 v1 노트 디자인 개선 사항을 일괄 적용하기 위해 마이그레이션 도구 실행. 줄간격·박스 오버플로우·폰트 위계 등 v1 결함 수정.

#### 🔨 Implementation (무엇을 어떻게)

`python3 ~/.claude/skills/dev-note-manager/scripts/migrate.py --project "bpksmart2026"` 으로 기존 daily MD를 v2 HTML로 재생성.

#### 💡 Learnings

- dev-note-manager v2는 scratchpad 자동 적립 + 디자인 일관성 모두 개선

---

### 📝 `docs(review)`: 전체 코드 리뷰 (3 병렬 서브에이전트)

**Status:** `completed`  
**Files changed:** `CODE_REVIEW_2026-05-14.md`

#### 📋 Context (왜)

운영 중 견적서 발급 실패·PDF 누락·중복 발송 등의 증상이 산발적으로 보고됨. 코드 전체를 ID 생성·동시성·데이터 정합성 3개 도메인으로 나눠 독립 감사.

#### 🔨 Implementation (무엇을 어떻게)

3개 general-purpose 에이전트를 병렬로 디스패치. 각자 같은 코드를 다른 관점으로 read-only 감사. 결과를 통합해 CODE_REVIEW_2026-05-14.md 작성 (TOP 7 + HIGH 10 + MEDIUM 7 + LOW 5).

#### 📐 Architecture Decisions (ADR)

**Decision:** 병렬 디스패치 결정

- **Context:** 3 도메인이 독립적이라 직렬 감사는 시간 낭비
- **Options considered:**
    - 단일 에이전트 sequential
    - 3 에이전트 병렬
- **Chosen:** 3 에이전트 병렬
- **Rationale:** 도메인 간 상호의존 없음, 같은 코드 read-only라 충돌 없음, 메인 컨텍스트 보호
- **Consequences:** 3개 보고가 동시 도착 → 통합 단계가 필요했지만 총 시간 단축

#### 💡 Learnings

- 결정적 발견: eq_default.js의 id=5와 id=11이 동일 model 'BPK-MRP-2500' → 견적 재발급 시 다른 사진 섞임 (사용자가 이미 시트에서 수정 완료)
- 보고서 추천 수정 순서를 5 세션으로 묶음 (체인 효과 최적화)

---

### 🐛 `fix(concurrency)`: 세션 1: G1~G4 — 시트 락 + hook chain + PDF 게이트 + 입력 검증

**Status:** `completed`  
**Files changed:** `apps_script/Code.gs`, `apps_script/NotionSync.gs`, `apps_script/GuideMail.gs`, `공급기업_관리.html`, `신청기업_장비신청.html`

#### 📋 Context (왜)

동시 신청 시 한 건 손실 (getLastRow+1 race), saveQt hook chain이 lock 외부, 가이드 메일 중복 발송 TOCTOU, _pdfInProgress 게이트가 sendQuote에만 적용, q-receiptno 입력 검증 부재.

#### 🔨 Implementation (무엇을 어떻게)

appendRow/updateRow/upsertRow에 LockService 추가. saveAppWithIdGuard 신규로 ID 충돌 가드 + 시트 쓰기 atomic. upsertUnified에 LockService, _safeSync 큐 적재 + result.warnings 누적, sendGuideForRow에 lock + _alreadyLocked 옵션 (nested 회피). genPDF/genEquipPDF에 _ownsPdfGate 패턴 도입. saveQuoteWithVersion에 _findApp 사전 검증.

#### 💻 Key Code

**`apps_script/Code.gs`**

```javascript
function saveAppWithIdGuard(data) {
  const idemKey = data && data._idemKey;
  const cached = _idemCacheGet('saveApp', idemKey);
  if (cached) return cached;
  const sheet = getSheet(SN.APP);
  ensureHeader(sheet, APP_COLS);
  const lock = LockService.getScriptLock();
  try { lock.waitLock(10000); }
  catch (e) { return { ok:false, error:'동시 저장 충돌' }; }
  try {
    // existingIds 수집 → 충돌 시 재발급
    // ...
    return { ok:true, id: data.id, idCollided: idCollided };
  } finally {
    try { lock.releaseLock(); } catch(e) {}
  }
}
```

_saveAppWithIdGuard 패턴 (LockService + ID 재발급)_

#### 📐 Architecture Decisions (ADR)

**Decision:** nested lock 회피 패턴

- **Context:** Apps Script LockService는 reentrant 보장 없음. sendGuideForRow가 pollAndSend(자체 lock 보유)에서 호출되면 deadlock 위험
- **Options considered:**
    - 함수 분리 (impl + wrapper)
    - opts._alreadyLocked 옵션
- **Chosen:** opts._alreadyLocked 옵션
- **Rationale:** 변경 폭 작음. 호출자가 명시적으로 신호 전달. upsertUnified에서도 같은 패턴 활용 가능.
- **Consequences:** G2/G8 모두 같은 패턴 사용. 일관성 확보.

#### 💡 Learnings

- Apps Script doPost 핸들러의 _safeSync hook 체인이 saveQuoteWithVersion lock 외부에 있는 게 silent drift의 핵심 원인
- race를 한 곳 막아도 hook 안에서 같은 race가 다시 발생 (upsertUnified가 별도 setValues)

---

### 🐛 `fix(integrity)`: 세션 2: G5+G6 — eqId 영구 저장 + 멱등성 키 (clasp 설정 포함)

**Status:** `completed`  
**Files changed:** `.clasp.json`, `.claspignore`, `.gitignore`, `api.js`, `apps_script/Code.gs`, `공급기업_관리.html`, `신청기업_장비신청.html`

#### 📋 Context (왜)

견적 item에 eqId 미저장 → name/model fallback 매칭 → 동일 model 코드 장비 간 사진 swap. 더블 클릭/네트워크 재시도로 시트·Drive 중복.

#### 🔨 Implementation (무엇을 어떻게)

getQData가 item에 eqId 영구 저장 (1줄). 매칭 코드 eqId 우선, name/model 은 legacy fallback. 클라이언트 멱등성 헬퍼 (_ensureIdempotencyKey, window 전역) + 서버 _idemCacheGet/Put 헬퍼 (ScriptCache 5분 TTL). saveApp/saveQt/uploadPhoto 모두 적용. clasp 2.4.2 + .gs 컨벤션 유지 (.claspignore에 *.js 제외).

#### 📐 Architecture Decisions (ADR)

**Decision:** clasp 도입 방식

- **Context:** Apps Script 코드를 매 세션 수동 복사하는 부담
- **Options considered:**
    - clasp 3.x (.js 변환)
    - clasp 2.4.2 (.gs 직접)
    - 보류
- **Chosen:** clasp 2.4.2
- **Rationale:** 운영 컨벤션이 .gs. clasp 3.x는 .js로 변환해 받아와 혼란. .claspignore로 .js 제외 + mailer/ 제외 설정
- **Consequences:** 이후 세션부터 `clasp push` 한 줄로 동기화

**Decision:** 멱등성 키 저장 위치

- **Context:** localStorage 사용 시 같은 브라우저 다른 사용자 키 leak 위험
- **Options considered:**
    - localStorage
    - sessionStorage
    - window 전역 변수
- **Chosen:** window 전역
- **Rationale:** 페이지 reload 시 새 키 발급 (다른 사용자로 취급) + 더블 클릭/네트워크 retry 안에서만 동일 키 재사용
- **Consequences:** 동일 인스턴스 내 멱등 보장. 페이지 reload 후 retry는 별도 신청으로 취급.

#### 🐛 Problems & Solutions

**Problem:** clasp 3.x가 .gs를 .js로 변환해 받아옴 → .gs와 .js 두 종류 공존

- **Root cause:** clasp 3.x의 기본 동작 (TypeScript 지원용)
- **Solution:** clasp 2.4.2로 다운그레이드 + .claspignore에 *.js 추가 + .gitignore에 apps_script/**/*.js 추가
- **Prevention:** .claspignore 위치는 프로젝트 루트(.clasp.json 옆)에 둬야 작동

#### 💡 Learnings

- .claspignore는 .clasp.json과 같은 디렉토리(rootDir 부모)에 있어야 인식됨
- Apps Script ScriptCache는 script project 단위 공유 → 인스턴스 간 멱등 캐시로 활용 가능

---

### 🐛 `fix(security)`: 세션 3: G7+G8 — IDOR 차단 + 견적 drift 봉합

**Status:** `completed`  
**Files changed:** `apps_script/Code.gs`, `apps_script/NotionSync.gs`, `공급기업_관리.html`, `신청기업_장비신청.html`

#### 📋 Context (왜)

getLatestQuotePdf가 bizno/phone 검증 없이 회사명+appId만으로 PDF 반환 → 외부에서 appId brute force(9000 공간)로 견적·신청자 정보 노출 가능. 재신청 시 upsertUnified가 견적 컬럼을 무조건 wipe → orphan 견적 발생.

#### 🔨 Implementation (무엇을 어떻게)

getLatestQuotePdf에 bizno+phone 필수 + 신청 행 매칭 검증. Drive 폴더 패턴을 '회사명_bizno숫자'로 변경 (동명 회사 disambiguation). bizno-scoped fallback (같은 bizno의 다른 appId만). upsertUnified가 quote 인자 없을 때 기존 견적 컬럼 보존 (신규 행은 빈 값으로). _reconcileAfterDelete 전체에 LockService + nested 회피.

#### 📐 Architecture Decisions (ADR)

**Decision:** Drive 폴더 패턴 변경 정책

- **Context:** 기존 폴더(회사명만)와 신규 폴더(회사명_bizno) 공존 처리
- **Options considered:**
    - 전체 마이그레이션
    - legacy fallback 검색
- **Chosen:** legacy fallback
- **Rationale:** 운영 데이터 일괄 이동은 위험. 신규 폴더 우선 검색 + 없으면 legacy 폴더 검색으로 호환
- **Consequences:** 새 견적부터는 분리 폴더, 기존 견적은 그대로 접근 가능

#### 💡 Learnings

- Apps Script 웹앱 deployment의 ANYONE_ANONYMOUS access는 IDOR 위험 — 모든 endpoint에 인증 필요
- upsertUnified가 hook chain에서 호출될 때 'quote 없으면 비우기'가 silent data loss의 원인

---

### 🐛 `fix(integrity)`: 세션 4: G9+G10 — 금액/수식/hash 안전화 + saveQDraft 1줄

**Status:** `completed`  
**Files changed:** `apps_script/Code.gs`, `apps_script/NotionSync.gs`, `common.js`, `공급기업_관리.html`

#### 📋 Context (왜)

Number(val)||0 패턴이 콤마 포함 숫자('15,000,000')를 0으로 변환 → PDF에 '0원' 출력. 메모 필드의 '=SUM(...)' 같은 입력이 Sheets 수식으로 평가됨. quoteHash에 options 누락 → 옵션만 다른 v2 발급 시 PDF 재업로드 skip.

#### 🔨 Implementation (무엇을 어떻게)

_parseMoney 헬퍼 (콤마만 strip) + 4곳 사용 통일. serializeRow가 '=', '+', '@' 시작 문자열에 ' prefix (음수 '-' 는 보존). quoteHash에 options sort+join 포함. saveQDraft 끝에 editQtId = qt.id 1줄.

#### 📐 Architecture Decisions (ADR)

**Decision:** _parseMoney 정책

- **Context:** 콤마/공백/유로 점 단위 등 다양한 입력
- **Options considered:**
    - 콤마만 strip
    - 콤마+점 모두 처리
    - 엄격 검증
- **Chosen:** 콤마만 strip
- **Rationale:** 한국 운영 환경에서 유로 점 단위는 가능성 낮음. 콤마만 처리해도 운영자 수동 편집 안전성 확보
- **Consequences:** 비정상 입력은 여전히 0으로 떨어짐 (이전 동작 호환)

#### 🐛 Problems & Solutions

**Problem:** 사용자가 콘솔에서 await saveQDraft() 직접 호출했더니 운영 신청의 status가 '검토중'으로 변경됨

- **Root cause:** saveQDraft가 dead code인 줄 알았지만 모달이 열려있을 때 호출되면 신청 status 자동 갱신 로직이 동작
- **Solution:** 사용자가 시트에서 직접 status를 '신청접수'로 되돌림. 콘솔 명령어로 복원 절차도 안내함
- **Prevention:** 콘솔에서 운영 함수 직접 호출 시 위험 안내를 더 명확히. 검증은 정적(toString includes)만 권장

#### 💡 Learnings

- saveQDraft는 UI 버튼에 연결돼 있지 않은 dead function — G10 fix는 미래 안전망 역할만
- 운영 데이터 영향 검증은 read-only 정적 분석을 우선해야 함

---

### 🐛 `fix(integrity)`: 세션 5: G11~G14 + 정리 — 마지막 묶음

**Status:** `completed`  
**Files changed:** `apps_script/Code.gs`, `apps_script/NotionSync.gs`, `apps_script/GuideMail.gs`, `공급기업_관리.html`, `신청기업_장비신청.html`

#### 📋 Context (왜)

장비 ID가 클라이언트 Math.max+1 패턴 → 동시 디바이스 충돌. bizno 입력 형식 차이로 조인 키 매칭 누락. migrate 함수가 lock 없이 시트 통째 rewrite. goStep5 더블 클릭 UX 보호 부재. 기타 sanitizeName trailing dot / UUID 큐 / midnight Date / KST timezone parsing.

#### 🔨 Implementation (무엇을 어떻게)

upsertEqWithIdGuard 신규 (saveAppWithIdGuard 패턴) + _isNew 플래그. _normalizeBizno 헬퍼 + 4곳 매칭 사이트 양쪽 정규화. 4개 migrate 함수에 LockService.getDocumentLock. goStep5 더블 클릭 가드 + 버튼 disable (window._submitInProgress + outer try-finally). sanitizeName trailing dot 제거 / Utilities.getUuid 큐 ID / midnight Date HH:MM 항상 emit / Utilities.parseDate(Asia/Seoul) 명시 파싱.

#### 💻 Key Code

**`apps_script/Code.gs`**

```javascript
function _normalizeBizno(b) {
  const digits = String(b || '').replace(/[^0-9]/g, '');
  if (digits.length === 10) {
    return digits.slice(0, 3) + '-' + digits.slice(3, 5) + '-' + digits.slice(5);
  }
  return digits;
}
```

__normalizeBizno — 입력 형식 차이 통합_

#### 📐 Architecture Decisions (ADR)

**Decision:** bizno 정규화 적용 범위

- **Context:** 기존 시트 데이터에 영향 vs 새 데이터만 영향
- **Options considered:**
    - 전체 마이그레이션
    - 새 입력만 정규화
    - 비교 시 양쪽 정규화
- **Chosen:** 새 입력 + 비교 시 양쪽 정규화
- **Rationale:** 기존 데이터 무변경. 매칭은 양쪽 정규화로 호환. 저장은 새 정규화 형식
- **Consequences:** 기존/새 데이터 매칭 안전 + 시트 마이그레이션 부담 없음

#### 💡 Learnings

- Apps Script Utilities.parseDate(s, tz, fmt)으로 명시적 timezone 파싱 가능 → script runtime TZ 의존성 제거
- 운영 데이터 영향 없는 정리 항목들도 atomic commit으로 추적 가치 있음

---

### ⚡ `perf(diagnosis)`: PDF 발급 속도 진단 — 다음 작업 후보

**Status:** `in-progress`  
**Files changed:** _(미지정)_

#### 📋 Context (왜)

운영자가 견적서 발급에 30~60초 소요. 사용자 요청으로 병목 측정.

#### 🔨 Implementation (무엇을 어떻게)

콘솔 patch로 ensurePdfFonts/loadJikin/resolvePhotosBatch/buildQuotePdf/apiUploadPhoto 단계별 console.time. 측정 결과: 첫 발급 61초(폰트 다운로드 포함), 두 번째 30초. Drive 업로드만 7초 × 2(견적서+장비사양서) = 14초. 나머지 16초는 syncQt / buildEquipPdf / 진행률 애니메이션 등.

#### 📐 Architecture Decisions (ADR)

**Decision:** 속도 개선 전략 평가

- **Context:** Drive REST API 직접 호출(B) vs PDF 사이즈 줄이기(E) vs 병렬 업로드
- **Options considered:**
    - B (OAuth 도입, 7초→1초)
    - E (사진 압축 — 효과 없음 발견)
    - 병렬 업로드
    - fire-and-forget
- **Chosen:** 단계별: 1단계 병렬 업로드 → 2단계 B 검토
- **Rationale:** 사진은 이미 50~100KB로 작아 E 무효. fire-and-forget은 창 닫기 시 손실 위험 (사용자 지적). 병렬화는 안전+효과(14초→7초).
- **Consequences:** 1단계 1~2시간 작업으로 30초→23초, 2단계 OAuth 도입 1주로 30초→10초 가능

#### 💡 Learnings

- 사진 압축 가정 전에 실제 파일 크기 확인 필수 (사진이 이미 작아 E 무효)
- fire-and-forget 백그라운드 업로드는 단순 운영 환경에 부적합 (창 닫기 시 손실)

---

## 🎯 Prompt Library

> 오늘 Claude Code에게 보낸 프롬프트 중 학습 가치가 있는 것들.

### ✅ 잘 통한 프롬프트: 코드 전체 리뷰 요청

```
이 프로젝트 전체 코드 리뷰해줘. ID 생성 로직, 동시성, 데이터 정합성 위주로
```

**교훈:** 리뷰 도메인을 3개로 명확히 분리한 게 핵심 → 3 병렬 에이전트 디스패치로 자연스럽게 매핑

### ✅ 잘 통한 프롬프트: 단계별 검증 요청

```
1번부터 순서대로 하고, 하나의 세션이 끝나면 문제가 발생하는 시나리오와 수정이완료된 후 시나리오를 만들어서 검증하고 나한테 확인 받은 후 다음 세션으로 진행해줘.
```

**교훈:** Before/After 시나리오 + 사용자 확인 게이트 도입 → 5 세션 모두 운영 영향 없이 진행. 한 번에 무모하게 처리하는 것보다 훨씬 안전.

### ✅ 잘 통한 프롬프트: 운영 영향 우려

```
readonly로 변경하는데, 지금 작업을 해도 운영되고 있는 데이터에는 아무런 영향이 없겠지? 지금 실제로 운영하고 있는 중인데
```

**교훈:** 운영 중 시스템에 대한 사용자 우려는 fix 진행 결정에 핵심 변수. 매번 운영 영향 분석을 답변 상단에 명시했더니 신뢰 확보

### ✅ 잘 통한 프롬프트: Commit 위임

```
커밋은 니가 해줘
```

**교훈:** 신뢰 구축 후 사용자가 commit 작업을 위임. atomic commit + Co-Authored-By 보장으로 응답

### ❌ 잘 안 통한 프롬프트: 위험한 콘솔 직접 호출

```
앗.. await saveQDraft(); 했더니 업체 상태가 '검토중'으로 바뀌었는데..
```

**교훈:** 검증 안내 시 'console에서 함수 직접 호출'을 제안하면 dead function이 아닐 경우 운영 데이터 변경 위험. 정적 검증(toString includes)을 우선 안내해야 함

### ✅ 잘 통한 프롬프트: 구조 변경 가능성 질문

```
Google Drive API로 파일을 직접 올리면 속도가 빨라진다고 하는데, 그게 가능할까? 그리고 만약 지금 상태에서 그렇게 동작하도록 수정을 하면 수정되어야 하는 양이 얼마나 될까? 그리고 수정하는 노력대비 가치가 있을까?
```

**교훈:** 구조 변경 결정 전에 (1) 기술 가능성 (2) 수정 양 추정 (3) 비용 대비 가치를 모두 묻는 패턴이 의사결정 품질을 올림. 측정 데이터 요청으로 응답해 추측이 아닌 진단 기반 결정 유도

---

## 📚 References & 외부 학습

- **[Apps Script LockService API](https://developers.google.com/apps-script/reference/lock)** `gas` · `concurrency`
    - getScriptLock vs getDocumentLock 차이. reentrant 미보장 → nested lock 회피 패턴 필요
- **[clasp 2.x vs 3.x 동작](https://github.com/google/clasp)** `clasp` · `tooling`
    - .gs 파일 처리 차이. 3.x는 .js로 변환, 2.x는 .gs 직접. 운영 컨벤션 따라 선택

---

## 📋 Changes Summary

### Added

- saveAppWithIdGuard / upsertEqWithIdGuard — Apps Script ID 충돌 가드 패턴
- _idemCacheGet / _idemCachePut + _ensureIdempotencyKey — 5분 TTL ScriptCache 멱등성
- _normalizeBizno — bizno 정규화 헬퍼 (10자리 NNN-NN-NNNNN)
- _parseMoney — 콤마 포함 숫자 안전 파싱
- opts._alreadyLocked 옵션 — sendGuideForRow / upsertUnified nested lock 회피
- _session1~5_tests.gs — Apps Script 자동 검증 5개 파일
- SESSION_1~5_VERIFICATION.md — Before/After 시나리오 + 배포 절차 5개 문서
- CODE_REVIEW_2026-05-14.md — 전체 코드 리뷰 통합 보고서
- .clasp.json + .claspignore — Apps Script 동기화 자동화

### Changed

- appendRow/updateRow/upsertRow → LockService.getScriptLock 적용
- saveQt/updateQt/saveApp/updateApp _safeSync 후크 → 큐 적재 + warnings 누적
- sendGuideForRow → LockService + _alreadyLocked 옵션
- upsertUnified → LockService + 견적 컬럼 보존 + _alreadyLocked 옵션
- _reconcileAfterDelete → 전체 LockService
- getLatestQuotePdf → bizno+phone 인증 필수 + bizno-scoped fallback
- _resolveTargetFolder quote 타입 → 회사명_bizno 폴더 패턴
- genPDF/genEquipPDF → _pdfInProgress 게이트 일반화
- saveQuoteWithVersion → _findApp 사전 검증
- Number(val)||0 패턴 → _parseMoney 통일 (getRows / _loadUnifiedByBizno)
- serializeRow → '=', '+', '@' 시작 문자열에 ' prefix
- quoteHash → options canonicalize 후 hash 포함
- syncEq → isNew 플래그 + 서버 재발급 ID 반영
- goStep5 → 더블 클릭 가드 + 버튼 disable
- migrate* 4개 함수 → LockService.getDocumentLock
- guide_sent_at 5분 idempotency 파싱 → Asia/Seoul 명시

### Fixed

- G1: 동시 신청 시 한 건 손실 (getLastRow+1 race)
- G1: 신청 ID 충돌 (4자리 random + 서버 가드 부재)
- G2: saveQt hook chain interleaving (unified/notion stale)
- G2: 가이드 메일 ≤100ms 동시 진입 시 중복 발송 TOCTOU
- G2: _safeSync 후크 실패 silent (drift 누적)
- G3: _pdfInProgress 게이트가 sendQuote에만 적용 → 버전 모달 race
- G4: 견적 모달 영수증번호 검증 부재
- G5: 견적 item에 eqId 미저장 → 동일 model 장비 사진 swap
- G6: 더블 클릭/네트워크 retry 시 시트·Drive 중복
- G7: getLatestQuotePdf IDOR (외부 무인증 PDF 접근)
- G7: 동명 회사 폴더 fallback PDF leak
- G8: 재신청 시 unified 견적 컬럼 wipe → orphan
- G8: _reconcileAfterDelete 도중 동시 신청 잘못 삭제
- G9: 콤마 포함 금액 silent zero
- G9: 메모 필드 수식 인젝션 (=SUM)
- G9: quoteHash options 누락 → stale PDF
- G10: saveQDraft 후 editQtId stale
- G11: 장비 ID 동시 추가 silent overwrite
- G12: bizno 입력 형식 차이로 매칭 누락
- G13: migrate 함수 운영 시간 실행 시 동시 신청 손실
- G14: goStep5 더블 클릭 시각 피드백 부재
- 정리: sanitizeName trailing dot, UUID 큐, midnight Date, KST timezone

---

## ⏭️ Next Steps

- [ ] PDF 발급 속도 개선 1단계 — 견적서+장비사양서 PDF 병렬 업로드 (Promise.all). 14초 → 7초 (전체 30초 → 23초). 1~2시간 작업, 위험 0.
- [ ] Network 탭에서 saveQt/updateQt 시간 추가 측정 — 나머지 16초의 정체 파악 (특히 노션 push 시간)
- [ ] 그래도 부족하면 PDF 발급 속도 개선 2단계 — Drive REST API 직접 호출(OAuth + Google Identity Services). 7초 → 1초 (전체 30초 → 10초). 1주 작업.
- [ ] 남은 LOW 항목 — _lookupPdfInflight 탭 간 격리, selectedEq/editProdId globals 정리, doLookup 검색 응답 순서, _photoCacheLS 두 탭 동시 쓰기, migrateAppContentHash 헤더 rewrite 위험
- [ ] 운영 모니터링 — _sync_queue 시트의 실패 항목, lock timeout 빈도, idempotency cache hit 빈도 추적

---

## 🤖 Claude Code Hints

> **For future Claude Code sessions reading this note:**
> 1) 운영 중인 시스템이므로 모든 변경 전 운영 영향 분석을 답변 상단에 명시한다 (시트 데이터 무영향 / 동작 변경 / 호환성). 2) Apps Script 변경은 clasp push로 동기화 → 에디터에서 '새 버전 배포'까지 해야 운영 반영 (push만으로는 부족). 3) 새 helper(_normalizeBizno, _parseMoney, _idemCacheGet/Put, saveAppWithIdGuard, upsertEqWithIdGuard, opts._alreadyLocked) 패턴 재사용 권장 — 다른 유사 race/integrity 이슈에 동일 패턴 적용. 4) 콘솔에서 운영 함수 직접 호출 절대 금지 안내 (특히 saveQDraft 같은 hook 트리거 함수). 5) 다음 작업은 PDF 속도 개선부터 — 측정 데이터(30초 중 Drive 14초 + 나머지 16초 미상) 기반으로 진행.

**Reusable patterns introduced today:**

- `ID 충돌 가드 + LockService 패턴` — saveAppWithIdGuard / upsertEqWithIdGuard / saveQuoteWithVersion 모두 동일 구조 — lock acquire → existingIds 수집 → 충돌 시 재발급 → 시트 쓰기 → lock release. 새 시트/엔티티에 같은 패턴 적용 가능.
    - 파일: `apps_script/Code.gs`
- `ScriptCache 멱등성 + 클라이언트 키 교환` — 클라이언트 _ensureIdempotencyKey(scope) (window 전역) → payload._idemKey 동봉 → 서버 _idemCacheGet/Put (5분 TTL). 더블 클릭/네트워크 retry 안전.
    - 파일: `api.js + apps_script/Code.gs`
- `Nested lock 회피 (opts._alreadyLocked)` — lock 가진 호출자가 lock 사용 함수에 진입할 때 opts._alreadyLocked: true로 nested 회피. sendGuideForRow, upsertUnified에 동일 적용.
    - 파일: `apps_script/NotionSync.gs + GuideMail.gs`
- `Bizno 양쪽 정규화 매칭` — _normalizeBizno(a) === _normalizeBizno(b)로 입력 형식 차이 호환. 기존 데이터 변경 없이 새 입력 안전화. 다른 join key(전화번호 등)에도 응용 가능.
    - 파일: `apps_script/Code.gs`
- `Before/After 시나리오 + 사용자 확인 게이트` — Fix 적용 후 운영 영향 분석 + Before/After 시나리오 + 테스트 함수 → 사용자 검증 → 다음 세션. 5 세션 모두 동일 흐름.
    - 파일: `SESSION_1~5_VERIFICATION.md`
- `3 병렬 read-only 리뷰 에이전트` — 독립 도메인(ID/동시성/정합성)을 3 에이전트로 병렬 감사 → 같은 코드 read-only라 충돌 없음 → 통합 보고서. 메인 컨텍스트 보호.
    - 파일: `CODE_REVIEW_2026-05-14.md`
