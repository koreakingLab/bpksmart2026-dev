# bpksmart2026 — Dev Note: Video-Guide-Mail-Automation

> **📅 Date:** 2026-05-09 · **🗂️ Project:** bpksmart2026 · **🏷️ Main Task:** Video-Guide-Mail-Automation
> **👤 Author:** Seonje · **🔖 Tags:** openai, gmail, automation, notion-trigger, idempotency, subagent-driven

---

## TL;DR

견적서 발급 시 GPT-4o-mini 로 회사별 동영상 촬영 스크립트를 자동 작성하고, HTML 템플릿에 머지해 Drive 에 보관, 노션 체크박스 + 5분 폴링으로 메일을 발송하는 자동화 파이프라인 구축. Sheets/Drive 소유 계정(smart@paxc) 과 발송 계정(bpksmart26) 분리를 위해 Apps Script 를 두 개로 분리. 운영 검증 단계에서 saveQt 후크 race, PART 마커 정규식, sendQuote 의 genEquipPDF 누락, 가이드 v 중복 생성 등 5건의 이슈를 잡아 멱등성/PDF 진행모달까지 정비.

---

## Today's Work

### ✨ `feat(guide-mail)`: 가이드 메일 자동 생성 파이프라인 (GPT-4o-mini + 템플릿 머지 + Drive 보관)

**Status:** `completed`  
**Files changed:** `apps_script/GuideMail.gs`, `apps_script/Code.gs`, `apps_script/NotionSync.gs`

#### Context

2026 소공인 스마트제조지원사업 신청기업이 제출해야 하는 동영상 촬영 대본을 회사별로 자동 작성해 메일로 보내야 함. 1,900개사 규모에서 사람이 일일이 작성·발송은 불가.

#### Implementation

(1) `apps_script/GuideMail.gs` 660 라인 신규. (2) UNIFIED_COLS 에 가이드 8컬럼 추가 — guide_script/generated_at/html_url/version/send_request/sent_at/sent_status/error. guide_sent_status 는 한글 Select (`대기중`/`발송완료`/`발송실패`). (3) `getDriveTemplate()` — Drive `_template.html` 로드 + 5분 캐시 + PART 마커 정규식 검증(`<!--\s*PART\s*N[^>]*?-->`). (4) `callOpenAI(input)` gpt-4o-mini 호출, 한국어 5 PART 마크다운 응답. (5) `parseScript(md)` 가 `## PART N` 정규식 split → {part1..part5} 객체. GPT 가 ```markdown ... ``` 코드펜스로 응답해도 strip. (6) `mergeTemplate(html, parts)` 가 5개 마커 본문 td 치환 — `String.replace(string,string)` 의 `$&`/`$$` 토큰 해석 버그 회피를 위해 split/join 사용. (7) `saveGuideToDrive(html, company, version)` — `{회사명}_가이드메일_{YYYYMMDD-HHmm}_v{N}.html` 명명 + Drive 공유 링크. (8) `updateUnifiedRowFields(id, fields)` 부분 업데이트. (9) `generateGuide(unifiedRow)` 가 메인 진입점으로 위를 조합. 후크는 saveQt 가 아닌 **updateQt(pdfUrl)** 에 부착 — '견적 PDF 가 Drive 에 저장된 시점' 이 의미적으로 정확.

#### Key Code

**`apps_script/GuideMail.gs`**

```javascript
// PART 마커는 정규식으로 — 템플릿이 '<!-- PART 3 (핵심) -->' 등 부가 텍스트를 가져도 매칭
for (let i = 1; i <= 5; i++) {
  const markerRe = new RegExp('<!--\\s*PART\\s*' + i + '[^>]*?-->', 'i');
  const m = markerRe.exec(html);
  const idx = m ? m.index : -1;
  if (idx < 0) throw new Error('템플릿에 PART ' + i + ' 마커 없음');
  // ... split/join 으로 치환 (String.replace 의 $-토큰 회피)
  const before = html.slice(0, idx);
  const after  = html.slice(idx + m[0].length);
  html = before + _formatPartHtml(parts['part'+i]) + after;
}
```

_PART 마커 매칭은 정규식 + split/join — $-토큰 해석 버그 회피_

#### Architecture Decisions (ADR)

**Decision:** 스크립트 저장 형식: 마크다운 한 셀

- **Context:** GPT 응답을 어떻게 시트/노션에 저장할지.
- **Options considered:**
  - JSON 한 셀 (코드 처리 친화, 사람 읽기 어려움)
  - 5셀 분리 (사람 읽기 좋음, 컬럼 폭발)
  - 마크다운 한 셀 (사람 읽기 + 코드 처리 균형)
- **Chosen:** 마크다운 한 셀
- **Rationale:** 운영자가 시트/노션에서 그대로 검수 가능. parseScript 가 `## PART N` 정규식으로 split 하면 코드 처리도 단순.
- **Consequences:** GPT 가 코드펜스(```markdown) 로 응답하는 경우가 있어 strip 가드 필요.

**Decision:** HTML 저장 위치: Drive 파일

- **Context:** 메일 본문 HTML 을 어디 저장.
- **Options considered:**
  - 시트 셀 (작은 데이터에 적합, 100KB 한계)
  - Drive 파일 (편집/미리보기/버전 모두 우월)
- **Chosen:** Drive 파일
- **Rationale:** 버전마다 별도 파일 보존, 운영자가 Drive 에서 직접 미리보기·편집 가능. 시트 셀 사이즈 한계도 회피.

**Decision:** 모델: gpt-4o-mini

- **Context:** 비용·품질 트레이드오프.
- **Options considered:**
  - gpt-4o (~$10 for 1,900 회사)
  - gpt-4o-mini (~$1)
- **Chosen:** gpt-4o-mini
- **Rationale:** 스크립트 작성은 mini 로 충분한 품질. 1,900회사 전체 생성도 ~$1 로 운영 비용 부담 없음.

#### Problems & Solutions

**Problem:** GPT 가 ```markdown ... ``` 코드펜스로 응답 → 트레일링 펜스가 PART 5 에 누수

- **Root cause:** parseScript 가 펜스를 stripping 안 함
- **Solution:** 응답 시작/끝의 코드펜스 strip 가드 추가

**Problem:** 사용자 입력에 $ 가 있으면 mergeTemplate 출력이 깨짐

- **Root cause:** String.replace(string, string) 이 $& / $$ 를 특수 토큰으로 해석
- **Solution:** split/join 기반 치환으로 변경

**Problem:** PART 3 매칭 실패

- **Root cause:** 템플릿이 '<!-- PART 3 (핵심) -->' 처럼 부가 텍스트를 가져 indexOf 정확 매칭 실패
- **Solution:** 정규식 매칭(`<!--\s*PART\s*N[^>]*?-->`) + getDriveTemplate 검증 단계도 동일 정규식으로 강화

#### Learnings

- LLM 응답은 항상 코드펜스/주변 텍스트 누수 가능성을 가정하고 strip 가드를 둬야 한다.
- 사용자 입력을 끼워넣는 치환은 String.replace 보다 split/join 이 안전 — $-토큰 해석 버그가 없음.
- 외부 템플릿의 마커 매칭은 항상 정규식 + 검증 단계 분리. 작성자가 마커에 부가 텍스트를 넣을 자유를 보장.

---

### ✨ `feat(mail)`: 이중 Apps Script 메일 발송 — smart@paxc(메인) + bpksmart26(발송 전용)

**Status:** `completed`  
**Files changed:** `apps_script/mailer/Code.gs`, `apps_script/GuideMail.gs`, `공급기업_관리.html`

#### Context

Sheets/Drive 소유 계정(smart@paxc.co.kr) 과 메일 발송 계정(bpksmart26@gmail.com) 이 분리. GmailApp.sendEmail() 은 스크립트 실행 계정의 Gmail 로만 발송되며 보낸함도 그 계정에 저장됨. alias / Workspace impersonation 은 본함 격리 요구사항 위배.

#### Implementation

(1) `apps_script/mailer/Code.gs` 50 라인 신규 — bpksmart26 계정에 별도 프로젝트로 배포. `doPost` 가 MAILER_TOKEN 검증 → to/subject/html 필수 체크 → attachments base64→Blob 디코드 → `GmailApp.sendEmail(to, subject, '', { htmlBody, name, replyTo, attachments })`. (2) `callMailer(payload)` 가 smart@paxc 쪽에서 UrlFetchApp 으로 bpksmart26 Web App 호출. (3) **이중 트랙 발송 경로** — 기본: 노션 [가이드발송요청] 체크 → 양방향 sync 로 시트의 guide_send_request=TRUE → `pollAndSend()` 5분 시간 트리거 → callMailer. 백업: Make.com 슬림 시나리오(2 ops) → smart@paxc 의 `sendGuideNow` 액션. (4) `sendGuideForRow(unifiedRow)` 가 단일 행 발송 + 시트 상태 업데이트 — 멱등성/PDF 가드 포함. (5) `pollAndSend()` 안전망: `LockService.tryLock(0)` 으로 동시 5분 트리거 실행 중복 발송 방지 + `MAX_PER_TICK=30` 으로 6분 timeout 안전망(초과는 다음 틱).

#### Key Code

**`apps_script/mailer/Code.gs`**

```javascript
function doPost(e) {
  const body = JSON.parse(e.postData.contents);
  if (body.token !== PropertiesService.getScriptProperties().getProperty('MAILER_TOKEN')) {
    return _json({ ok:false, error:'unauthorized' });
  }
  if (!body.to || !body.subject || !body.html) {
    return _json({ ok:false, error:'missing fields' });
  }
  const attachments = (body.attachments||[]).map(a => Utilities.newBlob(
    Utilities.base64Decode(a.base64),
    a.mimeType || 'application/pdf',
    a.filename
  ));
  GmailApp.sendEmail(body.to, body.subject, '', {
    htmlBody: body.html,
    name: body.name || 'BPK Smart 2026',
    replyTo: body.replyTo,
    attachments: attachments
  });
  return _json({ ok:true });
}
```

_bpksmart26 메일 전용 Apps Script — 50 라인, GmailApp 만 수행_

#### Architecture Decisions (ADR)

**Decision:** 발송 계정 분리는 이중 Apps Script 로 (alias 아님)

- **Context:** GmailApp 은 스크립트 실행 계정의 Gmail 로만 보냄. 발송 본함이 bpksmart26 에 들어가야 한다는 요구.
- **Options considered:**
  - alias 로 보내기 (보낸함 보존 안 됨)
  - Workspace impersonation (요금제·정책 부담)
  - 이중 Apps Script (smart@paxc 메인 + bpksmart26 발송 전용)
- **Chosen:** 이중 Apps Script
- **Rationale:** 기존 시스템 무손상 + 본함 격리 요구 충족. 50 라인의 작은 Web App 만 추가하면 됨.

**Decision:** 발송 트리거: 노션 체크박스 + 5분 폴링

- **Context:** 자동 발송 vs 미리보기 후 발송 vs 노션 트리거.
- **Options considered:**
  - 견적 발급 즉시 자동 발송
  - 미리보기 모달 후 발송
  - 노션 체크박스 + 폴링 (검수 + 즉시성 절충)
  - Notion Webhook (베타, 비용)
- **Chosen:** 노션 체크박스 + 5분 폴링
- **Rationale:** 담당자 검수 단계 보장 + 노션 운영 흐름과 자연스럽게 통합. 무료 플랜 + 비용 0.

**Decision:** Make.com 은 백업 트랙으로만

- **Context:** 노션 자동화의 의존도.
- **Options considered:**
  - 메인 발송 (1회당 ops 소비)
  - 백업 / 수동 재발송 전용
- **Chosen:** 백업 전용
- **Rationale:** Free 1,000 ops 한도 안에서 ~500회 수동 재발송 가능. 메인은 Apps Script 폴링이라 비용 0.

#### Learnings

- Gmail 발송 본함을 별 계정에 격리해야 하는 요구는 이중 Apps Script 가 가장 단순.
- 이중 트랙(폴링 메인 + Make 백업) 구성은 발송 실패 복구 비용을 크게 낮춤.

---

### 🐛 `fix(production-safety)`: 운영 검증 5건 픽스 — saveQt race / PDF 진행모달 / PART 정규식 / genEquipPDF / 가이드 v 중복

**Status:** `completed`  
**Files changed:** `apps_script/Code.gs`, `apps_script/GuideMail.gs`, `공급기업_관리.html`, `common.js`

#### Context

D1~D8 본 구현 완료 후 실제 사용자가 견적 발급을 실행하면서 발견한 운영 이슈 5건. 각각 spec 단계에선 안 보였던 종류.

#### Implementation

(1) **saveQt 후크 race(23fcb7d)** — saveQt 응답이 generateGuide 동기 호출로 5→25초 지연되는 사이 60초 자동 폴링(_backgroundRefresh) 이 `quotes` 배열을 통째 교체 → genPDF 의 quotes.find 가 undefined. 후크를 saveQt 에서 **updateQt(pdfUrl)** 로 이동 — '견적 PDF 가 Drive 에 저장된 시점' 이 의미적으로도 정확. (2) **PDF 5단계 진행 모달(aef476b)** — 기존 Drive 업로드 fire-and-forget IIFE → 사용자 모름. 차단형(z-index 99999, blur backdrop) 5단계 progress(폰트/사진/PDF/다운로드/Drive) + Drive 업로드를 await 로 변경 → 모달이 완료까지 유지. `showPdfProgress(stage, total, label)` / `hidePdfProgress(success, message)` 를 common.js 에 추가. (3) **PART 3 정규식(0933904)** — 템플릿 '<!-- PART 3 (핵심) -->' 부가 텍스트로 indexOf 정확 매칭 실패. 정규식 매칭으로 변경. (4) **sendQuote 에 genEquipPDF 자동 호출(bf7bfb6)** — UI 「장비」 버튼 삭제 후 장비사양서 PDF 가 안 만들어짐. sendQuote 에서 genPDF 다음에 genEquipPDF 자동 호출(견적서 실패면 장비사양서 시도 안 함, 장비사양서 실패는 토스트만). (5) **가이드 v 중복 생성(155ff4e)** — sendQuote 가 genPDF + genEquipPDF 차례로 호출 → 둘 다 syncQt(false) 가 data.pdfUrl 채워져 후크 두 번 발동 → generateGuide 두 번 실행. **견적 버전과 가이드 버전 비교로 멱등성** — `quoteVersion <= guideVersion` 이면 skip.

#### Key Code

**`apps_script/GuideMail.gs`**

```javascript
// generateGuide 멱등성 — 같은 견적 버전 재진입 차단
var quoteVersion = parseInt(data.version, 10) || 0;
var guideVersion = parseInt(row.guide_version, 10) || 0;
if (quoteVersion > 0 && quoteVersion <= guideVersion) {
  Logger.log('skip — quote v' + quoteVersion + ' 이미 가이드 v' + guideVersion + ' 생성됨');
  return { ok:true, skipped:true };
}
// 발급 흐름:
//   첫 발급 → genPDF 후: quote=1, guide=0 → 실행 (1>0)
//   첫 발급 → genEquipPDF 후: quote=1, guide=1 → skip (1≤1)
//   재발급 v2 → genPDF 후: quote=2, guide=1 → 실행 (2>1)
```

_도메인 버전 키로 멱등성 — 시간창 없이 단일 진실_

#### Architecture Decisions (ADR)

**Decision:** 후크 위치: saveQt → updateQt(pdfUrl)

- **Context:** saveQt 동기 후크가 5→25초 지연되며 클라이언트 자동 폴링과 race condition.
- **Options considered:**
  - saveQt 후크 + 비동기화로 응답 빨리 반환
  - updateQt(pdfUrl) 후크 — 의미적으로도 'PDF가 Drive에 저장된 시점'
  - 별도 큐로 분리
- **Chosen:** updateQt(pdfUrl) 후크
- **Rationale:** race condition 해소 + spec 의 원래 의도 '견적 PDF 저장 후 가이드 작성' 과 일치. updateQt 는 genPDF Drive 업로드 직후 fire-and-forget IIFE 에서 호출되므로 동기 후크여도 사용자 체감 없음.
- **Consequences:** PDF 가 Drive 에 저장되기 전(예: 업로드 실패) 에는 가이드 생성이 트리거되지 않음. 의도된 동작.

**Decision:** 가이드 멱등성: 견적 버전 ≤ 가이드 버전 이면 skip

- **Context:** sendQuote → genPDF → updateQt 후크 → generateGuide. sendQuote 가 genEquipPDF 도 호출하면서 후크가 두 번 발동.
- **Options considered:**
  - 5분 idempotency 시간창
  - 후크 호출 자체를 1회로 제한 (관계 추적 복잡)
  - 도메인 버전 키(quoteVersion vs guideVersion) 비교
- **Chosen:** 도메인 버전 키 비교
- **Rationale:** 시간창보다 안전 — 5분 후 같은 견적 버전 재진입에도 차단. 새 견적 버전(재발급) 은 자연스럽게 통과.
- **Consequences:** row.guide_version 을 항상 유지해야 함(generateGuide 성공 시 guide_version = quoteVersion 기록).

#### Problems & Solutions

**Problem:** saveQt 첫 클릭 시 PDF 안 만들어짐(두 번째 클릭은 됨)

- **Root cause:** saveQt 동기 후크 지연 사이에 60초 자동 폴링이 quotes 배열을 통째 교체 → quotes.find(qtId) undefined
- **Solution:** 후크를 updateQt(pdfUrl) 로 이동

**Problem:** Drive 업로드 진행 상황을 사용자가 모름

- **Root cause:** fire-and-forget IIFE
- **Solution:** 5단계 진행 모달 + await 로 변경

**Problem:** 장비사양서 PDF 자동 안 만들어짐

- **Root cause:** 「장비」 버튼 삭제 후 sendQuote 에서 호출 누락
- **Solution:** sendQuote 에 genEquipPDF 자동 호출 추가(견적서 실패면 시도 안 함)

**Problem:** 가이드 HTML 파일이 같은 회사에 2개씩 생성

- **Root cause:** sendQuote 가 genPDF + genEquipPDF 차례로 호출 → 둘 다 updateQt 트리거 → generateGuide 두 번 실행
- **Solution:** quoteVersion ≤ guideVersion 이면 skip (도메인 버전 키)

#### Learnings

- 동기 후크의 응답 지연은 클라이언트의 다른 동시 동작(자동 폴링 등)과 race 한다. spec 단계에서 코드 흐름까지 추적해야 한다.
- 후크 위치는 '의미적으로 가장 정확한 사건' 에 두는 게 결과적으로도 가장 안전하다 — saveQt vs updateQt(pdfUrl).
- 멱등성은 시간창이 아니라 도메인 버전 키가 단일 진실. 5분 윈도는 보조 안전망으로만.
- 사용자가 보는 부수 작업(Drive 업로드 등) 의 진행 상황은 await 로 흡수해 모달에 노출하는 게 silent failure 보다 항상 낫다.

---

## Changes Summary

### Added

- apps_script/GuideMail.gs(660 라인) — getDriveTemplate / callOpenAI / parseScript / mergeTemplate / saveGuideToDrive / generateGuide / callMailer / sendGuideForRow / pollAndSend / sendGuideNow
- apps_script/mailer/Code.gs(50 라인) — bpksmart26 메일 전용 Apps Script
- UNIFIED_COLS 8 컬럼 — guide_script/generated_at/html_url/version/send_request/sent_at/sent_status/error
- GUIDE_STATUS 상수(대기중/발송완료/발송실패) + select 옵션
- NOTION_PROP_MAP 7 필드 + BIDIRECTIONAL_FIELDS 에 guide_send_request 추가
- PDF 5단계 진행 모달 — showPdfProgress / hidePdfProgress (common.js)
- pollAndSend LockService.tryLock(0) + MAX_PER_TICK=30 안전망

### Changed

- 후크 위치: saveQt → updateQt(pdfUrl) (race condition 해소)
- sendQuote 에서 genPDF 후 genEquipPDF 자동 호출
- Drive 업로드를 fire-and-forget IIFE → await
- PART 마커 매칭을 indexOf → 정규식
- mergeTemplate 치환을 String.replace → split/join ($-토큰 회피)
- generateGuide 가 견적 버전 ≤ 가이드 버전 이면 skip

### Fixed

- saveQt 첫 클릭 시 PDF 안 만들어지는 race condition
- PART 3 마커가 부가 텍스트로 매칭 실패
- 사용자 입력의 $ 가 mergeTemplate 출력을 깨는 버그
- GPT 코드펜스가 PART 5 에 누수
- 장비사양서 PDF 자동 생성 누락
- 가이드 HTML 파일이 같은 회사에 2개씩 생성

---

## Next Steps

- [ ] 발송 결과 대시보드(성공률/실패 회사 목록) 카드 추가
- [ ] 가이드 메일 본문 미리보기 모달(발송 전 검수)
- [ ] 스크립트 톤·길이 A/B 테스트
- [ ] 장비사양서 PDF 진행 모달도 5단계로 통합
- [ ] 재발급 시 가이드 자동 발송 옵션(현재는 항상 대기중 reset)

---

## References & Links

- [Spec(SSOT)](docs/superpowers/specs/2026-05-09-video-script-email-guide-design.md)
- [8 phase 17 task 계획서](docs/superpowers/plans/2026-05-09-video-script-email-guide.md)
- [원본 dev note](docs/dev-notes/2026-05-09_동영상_가이드_메일_자동화_개발노트.md)

---

## Claude Code Hints

> **For future Claude Code sessions reading this note:**
> 이 프로젝트의 가이드 메일 파이프라인은 smart@paxc(메인) + bpksmart26(메일 전용) 이중 Apps Script. 새 기능은 메인에 작성하고, 발송 자체만 callMailer 로 위임. 발송 멱등성은 항상 도메인 버전 키(guide_sent_version vs guide_version) 우선, 시간창은 보조 안전망. LLM 응답 파싱은 코드펜스 strip + 정규식 매칭(부가 텍스트 허용) 가 디폴트. 사용자 입력을 끼워넣는 치환은 String.replace 가 아니라 split/join. 후크 위치는 saveQt 가 아니라 updateQt(pdfUrl) — 'PDF가 Drive에 저장된 시점' 이 의미적·기술적으로 정확.

**Reusable patterns introduced today:**

- `이중 Apps Script (소유 계정 + 발송/실행 전용 계정)` — GmailApp 같은 계정-바인딩 API 가 본함 격리를 요구할 때, 작은 Web App 을 별 계정에 두고 메인은 callMailer 로 위임. (see `apps_script/mailer/Code.gs`)
- `후크 위치는 '의미적으로 가장 정확한 사건'` — saveQt(시트 저장 시점) 가 아니라 updateQt(pdfUrl)(PDF 저장 시점) 처럼 의미 정확한 사건에 후크를 두면 race condition 도 자연스럽게 해소. (see `apps_script/Code.gs`)
- `도메인 버전 키 멱등성` — 시간창이 아니라 quoteVersion vs guideVersion 같은 도메인 버전 비교로 재진입 차단. 시간창은 보조 안전망. (see `apps_script/GuideMail.gs`)
- `LockService.tryLock(0) + MAX_PER_TICK` — 5분 시간 트리거의 동시 실행 + 6분 timeout 안전망. 초과는 다음 틱이 처리. (see `apps_script/GuideMail.gs`)
- `외부 템플릿 마커는 정규식 + 검증 단계 분리` — indexOf 정확 매칭은 작성자가 마커에 부가 텍스트를 넣으면 깨짐. 정규식(`<!--\s*PART\s*N[^>]*?-->`) + 로드 시 5개 마커 모두 검증. (see `apps_script/GuideMail.gs`)
- `치환은 split/join — String.replace 의 $-토큰 회피` — 사용자 입력에 $ 가 있으면 String.replace(string, string) 이 $& / $$ 를 특수 토큰으로 해석. split/join 은 항상 안전. (see `apps_script/GuideMail.gs`)
- `LLM 응답은 코드펜스 strip 가드 + 정규식 split` — GPT 가 ```markdown ``` 으로 응답하는 케이스를 항상 가정. 시작/끝 펜스 strip 후 `## PART N` 같은 정규식 split. (see `apps_script/GuideMail.gs`)
- `5단계 진행 모달 + await Drive 업로드` — fire-and-forget IIFE 대신 await 로 진행 상황을 모달에 노출. 차단형(z-index 99999, blur backdrop) + 1.5초 후 자동 닫기. (see `common.js`)
