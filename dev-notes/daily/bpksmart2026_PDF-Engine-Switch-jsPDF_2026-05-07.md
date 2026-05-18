# bpksmart2026 — Dev Note: PDF-Engine-Switch-jsPDF

> **📅 Date:** 2026-05-07 · **🗂️ Project:** bpksmart2026 · **🏷️ Main Task:** PDF-Engine-Switch-jsPDF
> **👤 Author:** Seonje · **🔖 Tags:** pdf, jspdf, fonts, ux, quote

---

## TL;DR

견적서 PDF 엔진을 html2canvas(이미지 캡처) → jsPDF 직접 그리기(좌표 기반)로 전면 교체. 한자/한글-숫자-특수문자 자간 압축, 캡처 시 화면 깜빡임, 1~3MB 사이즈, 검색·복사 불가 문제를 한 번에 해결. 부수로 견적 모달 옵션(수기 입력) + 행 클릭 상세 모달 + sendQuote 자동 PDF 발급 + 사진 onerror fallback + PDF prefetch + OG/SEO 메타까지 정리.

---

## Today's Work

### ♻️ `refactor(pdf)`: PDF 엔진 교체 — html2canvas → jsPDF 직접 그리기 + Source Han Sans 임베딩

**Status:** `completed`  
**Files changed:** `assets/fonts/SourceHanSansKR-Regular-KR.js`, `assets/fonts/SourceHanSansKR-Bold-KR.js`, `assets/pdf-font-loader.js`, `assets/pdf-quote-generator.js`, `공급기업_관리.html`, `pdf_test.html`

#### Context

기존 html2canvas 방식의 한계: (1) 한글-영문-숫자-특수문자 mix 시 자간 압축 (2) PDF 1~3MB(이미지 기반) (3) 캡처 직전 템플릿이 화면에 노출되어 깜빡임 (4) 텍스트 검색·복사 불가. 화면 가림막(z-index:99999 mask), off-screen 캡처(left:-9999) 등 회피책을 시도했지만 자간 문제가 근본 해결 안 됨.

#### Implementation

엔진 자체 교체. (1) Source Han Sans Korean(Adobe·Google, 한자 8,139자) OTF → otf2ttf → pyftsubset(한글+한자+라틴+기호) → base64 → ~6MB JS 모듈로 임베딩. Regular/Bold 합계 ~12MB, 첫 PDF 생성 시 lazy load + 캐시. (2) jsPDF 좌표 기반(mm 단위, A4 = 210×297) 으로 견적서/장비사양서/신청사진 페이지를 직접 그림. (3) `_drawCell(pdf, x, y, w, h, text, opts)` 헬퍼가 표 셀의 border + 텍스트 align + 수직 중앙(`y + h/2 + fontMm × 0.36` baseline 보정) 처리. (4) 제목용 `_drawSpacedText` 로 자간 분산. (5) 기존 `genPDF`/`genEquipPDF` 시그니처는 유지하고 내부만 교체 — `_legacyGenPdfHtml2Canvas` 로 보존(롤백용).

#### Key Code

**`공급기업_관리.html`**

```javascript
async function genPDF(qtId) {
  const q = quotes.find(x => x.id === qtId); if(!q) return;
  const a = applications.find(x => x.id === q.appId) || {};
  const eqInfoList = q.items.map(item => equipment.find(...) || {...item});
  try {
    showApiLoading('PDF 폰트 준비 중...');
    await ensurePdfFonts();   // ← 첫 호출만 4MB lazy load
    const jikin = await loadJikin();
    const [eqPhotos, productPhotos, spacePhotos] = await Promise.all([...]);
    showApiLoading('견적서 PDF 생성 중...');
    const pdf = await buildQuotePdf(q, a, eqInfoList, eqPhotos, jikin,
                                    productPhotos, spacePhotos);
    pdf.save(fileName);       // ← 실제 다운로드
    if (API_ENABLED) { /* hash 비교 후 Drive 백업 */ }
  } finally { hideApiLoading(); }
}
```

_genPDF — 함수 시그니처 유지, 내부만 jsPDF 직접 그리기로 교체_

#### Architecture Decisions (ADR)

**Decision:** 엔진을 jsPDF 직접 그리기로 교체 (회피책 누적 대신)

- **Context:** html2canvas 의 자간 압축은 캡처 width 옵션·flex 컨테이너 등 어떤 조합으로도 일관되게 잡히지 않았다. 회피책을 쌓을수록 모서리 케이스가 늘어남.
- **Options considered:**
  - html2canvas 유지 + 가림막/off-screen 회피책 더 정교화
  - PDF.js / pdfmake 등 다른 라이브러리
  - jsPDF 좌표 기반 직접 그리기 + Source Han Sans 임베딩
- **Chosen:** jsPDF 좌표 기반 직접 그리기
- **Rationale:** 이미지 캡처 의존 자체를 끊으면 자간/화면 노출/사이즈/검색 4문제가 동시에 해결됨. jsPDF 는 글꼴 임베딩만 해결하면 충분히 성숙한 API.
- **Consequences:** 글꼴 라이센스/사이즈 부담(~12MB). subset 으로 4.7MB 까지 줄였고 lazy load 로 첫 사용 시 1회만 발생. 좌표 계산 코드량은 늘었지만 모서리 케이스가 훨씬 줄어듦.

**Decision:** 글꼴은 Source Han Sans Korean(한자 8,139자 포함)

- **Context:** 한자(見積書/合計金額/貴中)·한글-숫자-특수문자 mix 가 자주 등장.
- **Options considered:**
  - Google Fonts NanumGothic/Myeongjo (한자 0개)
  - jsdelivr Pretendard (URL 404 — HTML 페이지 반환됨)
  - GitHub notofonts/korean (모든 URL 막힘)
  - KoPubWorld (모든 URL 막힘)
  - Source Han Sans Korean OTF (사용자가 직접 다운로드)
- **Chosen:** Source Han Sans Korean OTF
- **Rationale:** 필요한 한자/한글/라틴/기호 모두 포함된 유일한 옵션. Adobe·Google 공동 개발로 라이센스도 명확.
- **Consequences:** OTF → otf2ttf → pyftsubset 변환 파이프라인이 빌드에 추가됨. subset 으로 4.7MB. base64 인코딩 후 ~6MB JS 모듈.

#### Problems & Solutions

**Problem:** `Cannot read properties of undefined (reading 'widths')` 에러

- **Root cause:** Pretendard URL 이 jsdelivr 에서 404 HTML 페이지를 반환 → base64 디코딩이 깨짐
- **Solution:** URL 검증 후 Source Han Sans Korean 으로 교체 + 임베딩

**Problem:** 1페이지 글자만 자간 압축

- **Root cause:** inner div 의 flex column 적용 시 html2canvas 부작용
- **Solution:** 엔진 자체 교체

**Problem:** OTF 를 jsPDF 가 직접 못 다룸

- **Root cause:** jsPDF 는 TTF 권장
- **Solution:** otf2ttf 로 변환 후 fontTools pyftsubset 으로 필요한 글리프만 남긴 TTF 를 임베딩

#### Learnings

- 이미지 기반 PDF 의 자간/화면 노출/사이즈 문제는 회피책으로 누적해서 못 잡는다. 엔진을 갈아끼우는 게 결국 빠르다.
- 한자가 필요한 한국어 PDF 는 Source Han Sans Korean 이 사실상 유일한 무료 선택지(한자 8,139자).
- jsPDF 폰트 임베딩은 OTF 가 아니라 TTF + subset 으로 진입. fontTools pyftsubset 이 표준 도구.

---

### ✨ `feat(quote)`: 견적 모달 옵션(수기) + 행 클릭 상세 + sendQuote 자동 PDF

**Status:** `completed`  
**Files changed:** `공급기업_관리.html`, `apps_script/Code.gs`, `신청기업_장비신청.html`

#### Context

(1) 견적 항목 외에 운반·설치비/추가 노즐 같은 수기 옵션 입력이 필요. (2) 행 어디든 클릭해서 상세 모달이 열려야 운영자 동선이 짧음. (3) 견적 발급 후 사용자가 별도 [PDF] 버튼을 또 눌러야 했음.

#### Implementation

(1) `QT_COLS` 에 `options` 컬럼 추가, `QT_ARR = ['items','options']` 로 직렬화. 모달에 옵션 row 를 견적 항목과 정확히 같은 폭으로 배치. (2) 옵션 가격 정책 — `total += op.price` (수량 곱셈 X). 수량은 PDF 의 수량 컬럼 표시용. PDF 에 `[옵션]옵션명` 라벨로 단위 SET 고정. (3) `openQuoteDetail(qtId)` / `openProdDetail(eqId)` 행 클릭 상세 모달 — 액션 버튼 셀에 `event.stopPropagation()` 으로 클릭 충돌 차단. (4) `sendQuote` 끝에서 `await genPDF(qt.id)` 자동 호출 → 발급과 동시에 다운로드+Drive 백업. (5) 행 액션 버튼을 `[수정] [버전(N)]` 두 개로 축소(PDF/확정/장비PDF/Drive열기 제거 — 자동화/모달로 흡수).

#### Key Code

**`공급기업_관리.html`**

```javascript
// 옵션 가격 정책 — 수량 곱셈 없음
function calcQTotal(items, options) {
  let total = items.reduce((s, it) => s + (Number(it.price)||0) * (Number(it.qty)||1), 0);
  for (const op of (options||[])) total += Number(op.price)||0;  // qty 곱셈 X
  return total;
}
```

_옵션의 price 는 그 옵션의 합계 금액 — 수량은 표시용_

#### Architecture Decisions (ADR)

**Decision:** 옵션 가격은 수량 곱셈 안 함 (사용자 입력 그대로)

- **Context:** 옵션 항목의 의미가 '단가×수량' 이 아니라 '운반·설치 일괄' 같은 lump-sum 인 경우가 대부분.
- **Options considered:**
  - 옵션도 단가×수량 으로 계산 (견적 항목과 동일)
  - 옵션은 입력값 그대로 (수량은 표시용)
- **Chosen:** 옵션은 입력값 그대로
- **Rationale:** 운반/설치비/노즐 세트 같은 옵션은 운영자가 합계를 직접 적는 게 자연스러움. 수량 곱셈 의도가 아닌 입력을 곱셈하면 오류가 큼.
- **Consequences:** PDF/시트/노션 표시까지 같은 규칙으로 통일 필요. _optAmount 헬퍼로 양 스키마(price/amount) 호환.

#### Problems & Solutions

**Problem:** 행 클릭과 액션 버튼 클릭이 충돌

- **Root cause:** 버튼이 행 안에 있고 행에 onclick 이 있어서 둘 다 발동
- **Solution:** 액션 버튼 셀에 event.stopPropagation() 호출

#### Learnings

- 행 클릭 모달은 운영자 동선을 가장 많이 단축시킨다. 단 액션 버튼과의 충돌은 stopPropagation 으로 명확히 분리.
- 옵션 모달은 견적 항목 모달과 정확히 같은 폭/단위 규칙으로 두면 사용자가 차이를 의식하지 않는다.

---

### ✨ `feat(ux)`: 사진 onerror fallback + PDF prefetch 캐시

**Status:** `completed`  
**Files changed:** `공급기업_관리.html`, `신청기업_장비신청.html`

#### Context

(1) 신청 상세 모달의 raw URL 사진이 일부 케이스에서 깨짐. (2) 고객 페이지의 PDF 다운로드 클릭 후 응답 대기 시간이 수 초.

#### Implementation

(1) onerror fallback 패턴 — 99% 는 raw URL 즉시 표시, 실패한 사진만 GAS 경유 base64 복구. 양쪽 다 실패 시 빨강 박스 + 원본 새 탭 클릭. (2) `_lookupPdfCache` + `_lookupPdfInflight` — 신청 현황 조회 결과 표시 후 setTimeout(100) 으로 prefetch 시작. 사용자가 결과 보는 5~10초 동안 prefetch 완료 → [PDF 다운로드] 클릭 시 캐시 hit → 즉시 a.click.

#### Key Code

**`신청기업_장비신청.html`**

```javascript
const _lookupPdfCache = {};
const _lookupPdfInflight = {};
function _prefetchQuotePdf(app) {
  if (_lookupPdfCache[app.id]) return;
  if (_lookupPdfInflight[app.id]) return;
  _lookupPdfInflight[app.id] = true;
  apiCall('getLatestQuotePdf', { appId: app.id, bizno: app.bizno, includeBase64: true })
    .then(res => { if (res?.ok && res.base64) _lookupPdfCache[app.id] = res; })
    .finally(() => { delete _lookupPdfInflight[app.id]; });
}
```

_결과 표시 후 setTimeout(100)으로 prefetch — 클릭 시점엔 캐시 hit_

#### Learnings

- onerror fallback 은 image 로드 실패가 드물어도 운영 중 신뢰도를 크게 높인다. 무한 루프 방지로 fallbackTried 플래그 필수.
- prefetch + inflight gate 는 사용자 인지 시간 안에 응답을 가져오는 가장 단순한 UX 전략.

---

## Changes Summary

### Added

- Source Han Sans Korean(한자 8,139자) base64 lazy load 폰트 시스템
- buildQuotePdf / buildEquipPdf / drawQuotePage / drawEquipPage / drawSubmissionPhotoPages
- _drawCell, _drawSpacedText jsPDF 유틸
- 견적 모달 options(수기) + 신청 현황 조회 옵션 섹션
- openQuoteDetail / openProdDetail 행 클릭 상세 모달
- _appPhotoErr onerror fallback + _appPhotoOpen
- _lookupPdfCache + _prefetchQuotePdf
- OG/Twitter Card 메타 태그 11종 (assets/og-image.png 1200×630)
- pdf_test.html (PDF 검증 페이지)

### Changed

- genPDF/genEquipPDF 내부 구현을 jsPDF 직접 그리기로 교체 (시그니처 유지)
- sendQuote 끝에서 genPDF 자동 호출
- 견적 행 액션 버튼을 [수정] [버전(N)] 두 개로 정리
- 버전 모달 PDF 컬럼을 [견적] [장비] 다운로드 버튼으로
- 알림 카드 칩 디자인 — dot+ring + vertical divider + 카운트 강조

### Fixed

- 한자/한글-숫자-특수문자 mix 시 자간 압축
- PDF 캡처 직전 화면 노출 깜빡임
- PDF 사이즈 1~3MB → ~500KB
- 신청 폼 테스트 샘플 자동입력 운영 노출
- 행 클릭과 액션 버튼 클릭 충돌

### Removed

- SAMPLE_COMPANIES 5개 + fillSample() (운영 페이지)
- [PDF] [확정] [장비PDF] [☁ Drive열기] 액션 버튼들 (자동화/모달로 흡수)
- 사이드바 견적서 관리 배지 DOM

---

## Next Steps

- [ ] _legacyGenPdfHtml2Canvas/_legacyGenEquipPdfHtml2Canvas 정리 (1~2주 안정 운영 후)
- [ ] html2canvas 라이브러리 import 자체 제거
- [ ] pdf_test.html 운영에서 제거 또는 .gitignore
- [ ] 폰트 1,800자 subset 으로 1MB 이하 시도 검토
- [ ] GAS 재배포 (QT_COLS 의 options 컬럼 적용)

---

## References & Links

- [원본 dev note](docs/dev-notes/2026-05-07_PDF_엔진_전환_및_기능_정리_개발노트.md)

---

## Claude Code Hints

> **For future Claude Code sessions reading this note:**
> 이 프로젝트의 PDF 생성은 jsPDF 좌표 기반 직접 그리기. ensurePdfFonts() 가 Source Han Sans Korean(Regular/Bold ~12MB) 을 첫 호출에 lazy load 하므로 첫 견적 발급은 폰트 다운로드 포함 5~10초가 정상. 표 셀은 항상 _drawCell 헬퍼로 — border + align + 수직 중앙 baseline 보정이 들어가 있다. 옵션 가격은 수량 곱셈을 절대 하지 않는다 — 입력값이 그 옵션의 합계 금액이다. 새로운 PDF 영역을 만들 땐 _legacyGenPdfHtml2Canvas 가 아니라 buildQuotePdf 쪽을 본떠야 한다.

**Reusable patterns introduced today:**

- `jsPDF 좌표 기반 표 셀 _drawCell 헬퍼` — border + 텍스트 align + 수직 중앙 baseline 보정(y + h/2 + fontMm*0.36)을 캡슐화. 새 표를 만들 때 항상 이 헬퍼 사용. (see `assets/pdf-quote-generator.js`)
- `폰트 lazy load + jsPDF 등록` — ensurePdfFonts() 가 base64 JS 모듈을 첫 사용 시 1회만 import. registerPdfFonts(pdf) 가 jsPDF 인스턴스에 등록. (see `assets/pdf-font-loader.js`)
- `이미지 onerror 자동 fallback` — raw URL 실패 시 GAS 경유 base64 로 복구. data-fallback-tried 로 무한 루프 차단. (see `공급기업_관리.html`)
- `prefetch + inflight gate 캐시` — 결과 표시 직후 setTimeout 으로 prefetch 시작, 인플라이트 중복 호출 차단, 클릭 시점 캐시 hit. (see `신청기업_장비신청.html`)
- `사용자 액션 버튼은 event.stopPropagation()` — 행 클릭 모달과 행 안 액션 버튼이 공존할 때, 버튼 셀에서 propagation 차단. (see `공급기업_관리.html`)
