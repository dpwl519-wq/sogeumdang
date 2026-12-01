# 소금당 素金堂

사주·타로 리포트 — 인터랙티브 웹 프로토타입. (만세력 8글자 990원 · 타로 10장 990원 · 전체 2,900원)

단일 HTML 파일(`index.html`) 하나로 동작하고, 빌드가 없습니다. 사주·타로 문장은 Supabase Edge Function(`sogeumdang-reading`)이 Gemini로 써 주지만, **AI가 연결되지 않거나 실패하면 파일 안의 규칙 기반 풀이가 그대로 남아 화면이 비지 않습니다.** 캐릭터 이미지(점프하는 말티즈 WebP 누끼)와 웹폰트가 파일에 내장되어 있어 네트워크 없이도 동일하게 보입니다.

- 기준 화면: iPhone 폭 390px (iOS Safari). 360~430px에서 가로 넘침 없음.
- 타로: 정통 78장(메이저 22 + 마이너 56) 중 열 장을 펼쳐 세 장 선택 · 990 심화는 고른 3장 + 새로 뽑은 7장으로 열 자리 스프레드.
- 폰트: **Gowun Dodum(고운돋움) 한 서체로 제목·본문 통일** — 400 한 벌만 내장하고 제목은 브라우저가 굵게 그립니다. **문서에 등장하는 모든 글자를 빠짐없이 담은 서브셋**을 woff2로 내장하고, 고운돋움에 없는 한자·기호(素金堂·丁丑·辛未 등 34자)는 Noto Sans KR에서 뽑은 `Sogeumdang Hanja`로 함께 내장했습니다. `unicode-range` 밖의 글자(사용자가 입력한 메모 등)는 개인정보 보호를 위해 외부로 보내지 않고 기기 기본 글꼴로 대체됩니다.
- 라이브: https://dpwl519-wq.github.io/sogeumdang/

## 흐름 (2026-11-30 v2)

1. **고민 선택 + 사주 정보** — **2027 신년운세**(맨 앞, NEW) · 연애운 · 직장운 · 재물운 · 부동산 5종, 카테고리마다 고민 4개. 생년월일은 **양력/음력 토글**로 넣을 수 있고(음력은 양력으로 바꿔 계산·표시), 태어난 시간은 **12시진(자·축·인·묘·진·사·오·미·신·유·술·해)**에서 고릅니다(모르면 '시간을 몰라요'). 연도 드롭다운은 **1990년이 기본 선택**이라 아이폰에서 1990년 근처에서 바로 열립니다(월·일이 비어 있으면 다음 버튼은 계속 잠김). 함께 볼 사람 정보(선택), 한 줄 메모(선택), `예시로 채우기`로 빠른 시연.
2. **타로 카드 3장 뽑기** — 카드 10장 중 5장을 펼쳐 두고, 탭하면 카드가 뒤집히며 카드명·키워드 표시. 3장을 고르면 정렬되고, 다시 탭하면 취소·교체.
3. **무료 맛보기 + 3단 가격 (990 · 990 · 2,900)**
   - 무료: **지금의 온도 + 매일 카드 3장 해석** — 리포트 맨 위(제목 아래, 일주 맛보기 박스 바로 위)에 사주 일주와 첫 카드 기운을 합쳐 본 **지금의 온도** 게이지가 한 줄 설명과 함께 놓이고, 뽑은 카드 Ⅰ·Ⅱ·Ⅲ의 해석이 모두 열립니다(Ⅰ 현재 흐름, Ⅱ 그 사람 마음, Ⅲ 조언) + **사주 일주(日柱) 맛보기**(일간 해설·오행·음양).
   - **① 만세력 8글자만 · 990원**: 연주·월주·일주·시주 + 오행 분포 + 세운. 블록 안 `만세력 8글자만 보기 · 990원` → 결제 시트가 **990원(만세력 사주팔자 심층)**으로 열리고, 해금하면 ①만 열립니다.
   - **② 타로 10장 풀이만 · 990원**: 열 자리 스프레드, 카드를 하나씩 눌러 펼침. 블록 안 `타로 10장 풀이만 보기 · 990원` → 결제 시트가 **990원(타로 10장 심층 풀이)**으로 열리고, 해금하면 ②만 열립니다.
   - **③ 전체 · 2,900원**: 하단 고정 바(`#dock3`)의 `전체 리포트 열기 · 2,900원` 버튼 하나로만 열립니다(③ 블록 안 중복 버튼은 없애고 안내 문구만 남김) → 결제 시트가 **2,900원(전체 리포트)**으로 열리고, 해금하면 **① + ② + ③ 속마음·골든타임·조심할 패턴 + 결과 요약 카드**까지 한 번에 열립니다.
   - 결제 시트는 고른 상품명·금액(990원 / 2,900원)이 제목·구성·총 결제 금액·안내 문구·송금 버튼에 모두 함께 바뀌고, **미리보기(데모)도 그 상품 영역만** 엽니다.

## AI 풀이 (Gemini · Supabase Edge Function, 2026-12-01)

- 중간 서버: Supabase 프로젝트 `pyelrhjhsvltayheqgbj`(990 인연과 공용)의 Edge Function **`sogeumdang-reading`** — `https://pyelrhjhsvltayheqgbj.supabase.co/functions/v1/sogeumdang-reading`
- `verify_jwt: false` + CORS(`Access-Control-Allow-Origin: *`, `authorization, x-client-info, apikey, content-type`, `OPTIONS` 200)라서 로그인 없는 GitHub Pages 정적 페이지에서 바로 호출합니다.
- 키는 Supabase Secret **`Gemini_api_key`**(= 대소문자 차이로 `GEMINI_API_KEY`도 함께 읽음)로 저장되어 있고, 코드·저장소에는 키가 없습니다.
- 모델 폴백(2026-12-01 실측): `gemini-3.8-flash`(혼잡 503 잦음) → **`gemini-3.6-flash`(실제 200)** → `gemini-3.5-flash` → `gemini-flash-latest`. 모델당 22초 제한. `gemini-2.5-flash`는 404, `gemini-2.0-flash`는 서비스 종료(404)로 실패.
- 요청에는 **실명·연락처·정확한 생년월일을 넣지 않습니다.** 카테고리·세부 주제·한 줄 메모·사주 여덟 글자·오행 분포·세운·뽑은 카드 이름과 방향·`stage`(free/full)만 보냅니다.
- 화면 연결:
  - STEP 3 진입 시 `free` 요청 → 응답이 오면 일주 해설 아래 문단·카드 Ⅰ·Ⅱ·Ⅲ 본문·소금이의 한마디·요약 카드 문구를 AI 문장으로 교체. 기다리는 동안 리포트 제목 아래에 `소금이가 사주랑 카드를 꼼꼼히 읽고 있어요…` 안내를 띄우고, 끝나면 `풀이를 새로 적었어요`로 바꿔 4초 뒤 사라집니다.
  - 심화 해금(전체 2,900원) 시 `full` 요청 → ③ 속마음·조심할 패턴·미리보기까지 다시 씀. 그동안 ③ 블록 위에 `소금이가 이 부분을 한 번 더 읽고 있어요…` 표시.
  - 실패·타임아웃(90초)·응답 형식 오류면 **아무것도 덮어쓰지 않고** 규칙 기반 문장을 그대로 둡니다(로딩 안내만 사라짐).
- 주소를 바꾸거나 잠시 끄려면 본문 맨 위 `window.SOGEUMDANG_AI`(`endpoint`, `enabled`)만 고치면 됩니다.
- 개인정보 문구도 실제 동작에 맞춰 `이름·연락처 없이 사주와 카드 내용만 풀이에 쓰여요. 입력한 값은 저장하지 않아요.`로 바꿨습니다(서버로 보내지 않는다는 예전 문구는 사실과 달라짐).

## 결제 (계좌번호 미노출)

- 본문 맨 위 `window.SOGEUMDANG_PAY` 한 곳만 채우면 됩니다: `toss`(토스 송금링크), `kakao`(카카오페이 송금링크), `openchat`(확인 지연 안내, 선택).
- 링크가 비어 있으면 버튼이 `연결 예정`으로 표시되고, 미리보기(데모)로 전체 리포트를 열 수 있습니다.
- 송금 뒤에는 **입금자명**만 받아 로컬에 남기고(localStorage `sogeumdang_pending` — `price`·`product`·`sku` 포함) 확인 대기 문구를 보여 줍니다. 계좌번호·카드번호는 화면 어디에도 표시하지 않습니다.
- 상품 정의는 `PRODUCTS`(saju 990 · tarot 990 · all 2,900), 해금 상태는 `state.unlocked.{saju,tarot,third}` 로 관리합니다.

## 콘텐츠 로직

- **만세력**: 태양 황경(Meeus 근사)으로 24절기 12절의 절입 시각을 구해
  - 연주 = 입춘 절입 시각 기준(그 전 출생은 전년),
  - 월주 = 직전 절(節)의 지지 + 오호둔(년간으로 월간 결정),
  - 일주 = JDN 60갑자(23시 이후는 다음 날 — 다만 화면에서는 12시진으로만 받고 자시는 00시 기준으로 계산),
  - 시주 = 일간과 시지로 산출. 시간을 모르면 세 기둥(6글자). 시주 근거는 `미시(13:00~14:59) 기준`처럼 12시진 이름으로 표시.
  - 절입 시각은 한국천문연구원 고시값과 1~5분 차이.
- **음력→양력**: 한국천문연구원 음력 데이터(1950~2030)를 파일에 내장, 윤달 포함 변환.
- **카드 10장**(연인·별·달·태양·은둔자·수레바퀴·컵 둘·검 셋·힘·정의), 위치별 해석은 카테고리별 분기. 990 심화는 10장을 열 자리에 모두 배치.
- 날짜: 골든타임은 오늘 기준 +3·+7·+11일(2027 신년운세는 그 해 1~12월 지도에서 세 구간).
- 상대 생년월일을 넣으면 상대 오행과 견주는 문장이 붙음.

## 디자인

퓨어 화이트 바탕(`#FFFFFF`), 먹색 선(`#1C1C1C`), 웜 토프 보조선, 소프트 피치 포인트(`#F2B5AE`)만 쓰는 "소금이가 운영하는 하얀 점집" 무드.

캐릭터는 예지님이 보내 주신 점프하는 말티즈 그림(`attachments/2026-11-30/C6F3328C-…jpg`)에서 종이 배경·갈색 광선·"정면" 글자를 모두 걷어낸 누끼(320px WebP, 23KB)를 원형 배지에 `background-size:contain`으로 넣었습니다. 배지 테두리는 먹색 대신 `rgba(28,28,28,.15)`의 옅은 선이고, 크기는 헤더 46 · 인사 72 · 팁 54 · 심화 배너 50 · 결과 요약 70 · 맺음말 58 · 결제 시트 48px입니다. 1.5~2px 손그림 보더와 살짝 어긋난 라운드·스티커 그림자로 종이 위에 그린 느낌을 냅니다.

## 검증 기록 (2026-12-01 — Gemini AI 풀이 실제 연결)

- Edge Function 배포: Supabase Management API로 `sogeumdang-reading` 생성·배포(`verify_jwt: false`, version 1). `OPTIONS` preflight **200**, 응답 헤더에 `Access-Control-Allow-Origin: *`.
- 모델 실측(배포된 함수에 `curl` 직접 호출):
  - `gemini-3.8-flash` → **503** UNAVAILABLE("high demand") — 매번 같은 결과라 폴백 1순위에만 두었습니다.
  - `gemini-3.7-flash` → 20초 넘게 응답 없음(중단) — 체인에서 제외.
  - **`gemini-3.6-flash` → 200 OK**, 정상 JSON 반환. 실제 사용자 풀이는 여기서 나옵니다.
  - `gemini-2.5-flash` 404, `gemini-2.0-flash` 404(서비스 종료 안내: `use models/gemini-3.8-flash`) — 둘 다 실패.
- 함수 호출 실측: free 요청 **200 · 16.8초**(3.8 503 → 3.6 성공), full 요청 **200**. 응답 키 `sajuLine / cards{one,two,three} / mind / pattern / closing / headline / keywords` 모두 3~4문장 분량으로 들어옴.
- 아이폰 폭 390 × 844(WebKit) 실제 흐름 테스트(예시로 채우기 → 카드 3장 → 해석 보기):
  - STEP 3 진입 시 `소금이가 사주랑 카드를 꼼꼼히 읽고 있어요…` 노출 → **약 10~20초 뒤** 사주 문단·카드 Ⅰ·Ⅱ·Ⅲ 본문·소금이의 한마디가 AI 문장으로 교체되고 `풀이를 새로 적었어요`로 바뀐 뒤 4초 후 사라짐.
  - 심화 해금(미리보기 데모) 시 ③ 가·다 문단이 AI 문장으로 교체. 그동안 `소금이가 이 부분을 한 번 더 읽고 있어요…` 표시.
  - 콘솔 에러 0(폰트 preconnect 경고 1건은 WebKit 테스트 환경의 TLS 제한 때문이며 실제 브라우저와 무관).
- 라이브(`https://dpwl519-wq.github.io/sogeumdang/`) 실측: 커밋 `7a1d45b`, Pages **built**(2026-12-01T01:34:45Z). 실제 사이트에서 카드 3장 → 해석 보기 → AI 문장 수신까지 확인(사주·카드 3장·한마디 전부 교체). 개인정보 문구도 `이름·연락처 없이 사주와 카드 내용만 풀이에 쓰여요. 입력한 값은 저장하지 않아요.`로 반영됨.
- 스크린샷: `screenshots/sogeumdang-api/live-ai-loading.png`(읽는 중 안내), `live-ai-reading.png`(AI 문장으로 교체된 리포트), `live-ai-deep.png`(심화 ③ AI 문장).
- `love-saju-tarot-proto/index.html` 도 같은 바이트로 동기화(md5 `57bc41bfa56e0f0aafdf5f4a58c888d8`).
- 참고: Supabase 액세스 토큰은 배포에만 쓰고 저장소·커밋·코드 어디에도 넣지 않았습니다(`git log --all | grep sbp_` 결과 0). 배포가 끝났으니 폐기해도 사이트 동작에 영향이 없습니다.

## 검증 기록 (2026-12-01 — 하단 빈 공간(이중 여백) 수정)

- 원인: `.screen` 의 하단 padding `calc(126px + env(safe-area-inset-bottom))` 과 `footer.disclaimer` 의 인라인 `padding-bottom:104px` 가 겹쳐, STEP 1 본문 마지막 줄("입력한 정보는 이 브라우저 안에서만 쓰여요…")과 면책 문구(사주와 타로는 오락 및…) 사이에 **142px = 126 + footer padding-top 16** 의 흰 여백이 생겼습니다.
- 수정 ①: `.screen` 하단 padding `calc(126px + env(safe-area-inset-bottom))` → `calc(14px + env(safe-area-inset-bottom))`. 본문과 면책 문구가 30px 간격으로 자연스럽게 붙습니다.
- 수정 ②: 면책 문구 여백은 고정값 대신 지금 떠 있는 하단 독 높이에 맞춰 계산하는 `syncDisclaimerPad()` 로 처리 — `.dock.is-on` 의 `offsetHeight` + 8px를 `footer.disclaimer` 의 padding-bottom 으로 넣고, 독이 없으면 기본값(16px + safe-area)으로 돌아갑니다. `go()`·`applyUnlock()`·`resize`·`orientationchange`·`document.fonts.ready` 에서 재계산하므로 독 높이(글꼴·safe-area·가격표 유무)가 달라져도 가려지지 않습니다.
  - 실측 독 높이: `#dock1` 100px · `#dock2` 100px · `#dock3` 136px. 브리프의 고정 104~116px로는 **dock3에서 면책 문구가 32px 가려졌으므로**(수정 전 실측), 고정값 대신 측정값을 쓰는 쪽으로 했습니다. 전체 리포트 해금 시 `#dock3` 이 사라지면 여백도 16px로 줄어 아래에 빈 공간이 남지 않습니다.
- 검증(WebKit 390×844): STEP 1·2·3 모두 본문→면책 문구 간격 **142px → 30px**, 면책 문구 하단과 독 상단 사이 **+8px**(가려짐 0). 리포트 전체 해금(독 없음) 상태도 여백 16px로 정상. 콘솔 에러 0.
- 라이브: 커밋 `d15b959`, Pages `built`, 내려받은 HTML md5 `212992946d123f1a72aa9a0a1357ccd2` = 로컬 동일. 라이브 페이지 `getComputedStyle` 확인 — `.screen` padding-bottom `14px`, `footer.disclaimer` `108px`(dock1 기준), `syncDisclaimerPad` 존재.
- 스크린샷: `screenshots/sogeumdang-gap/before-step1-bottom.png`(수정 전), `live-step1-bottom.png`(수정 후·라이브 동일 바이트), `live-step2-bottom.png`, `live-step3-bottom.png`(dock3), `live-step3open-bottom.png`(독 없음)
- `love-saju-tarot-proto/index.html` 도 같은 바이트로 동기화(md5 동일).

## 검증 기록 (2026-11-30 v5 — 지금의 온도 상단 이동)

- `지금의 온도` 게이지를 카드 Ⅰ·Ⅱ 사이에서 **리포트 맨 위**(`r-head` 아래, 일주 맛보기 박스 바로 위)로 올리고, 점선 테두리 요약 띠(`.temp-strip`) 안에 `지금의 온도` 라벨·게이지·값과 한 줄 설명(`사주 일주와 오늘 첫 카드 기운을 합쳐 본 오늘의 흐름 온도예요.`)을 함께 배치.
- 메모 줄(`.memo-line`)이 카드 Ⅱ와 붙어 보이지 않도록 `.fcard + .memo-line + .fcard` 에도 카드 사이 구분선(점선 + 15px) 적용.
- ③ 심화 블록(`#lockThird`) 안의 `전체 리포트 열기 · 2,900원` `.lock-cta` 제거(하단 고정 바 버튼과 중복) — 자리에 안내 문구 `아래 ‘전체 리포트 열기 · 2,900원’ / 버튼으로 ①·②까지 함께 열려요.`만 남기고, 2,900원 결제 시트는 `#dock3` 의 `#openPaywall` 한 곳에서만 열림. 해금하면 안내 문구와 `#dock3` 이 함께 사라짐.
- 폰트: 새 문장 글자 모두 기존 Gowun Dodum 서브셋 안에 있어 재빌드 없음. 로컬·라이브 390×844 폴백 **0자**(Chromium·WebKit, 입력/카드/무료/유료 단계), `scrollWidth 390`, 콘솔 에러 0.
- 스크린샷: `screenshots/sogeumdang-temp/live-top-390x844.png`(리포트 상단·지금의 온도), `live-cards-390x844.png`(3장 카드), `live-third-block-390.png`·`live-bottom-390x844.png`(③ 블록 하단·단일 CTA), `browser/tempstrip/*.png`

## 검증 기록 (2026-11-30 v5 — 결제 시트 닫기: 스와이프 다운)

- iOS Safari에서 결제 시트가 닫히지 않던 문제 수정. `.sheet`에 `max-height:86dvh`(미지원 브라우저용 `86vh` 폴백) · `overflow-y:auto` · `-webkit-overflow-scrolling:touch` · `overscroll-behavior:contain` — 390×844 라이브에서 시트 높이 **726px(86dvh)**, 내용 높이 805px로 스크롤되며 하단 `다음에 볼게요`가 스크롤 후 y=801px(화면 안)로 들어옵니다(열린 직후에는 y=880px로 화면 밖 → 스크롤 필요).
- 상단 핸들(`.handle`)·머리(`.sh-top`)에서 손가락으로 아래로 쓸어 내리면 시트가 손가락을 따라 내려가고(`transform:translateY`), **84px 이상** 내리거나 **36px 이상 + 0.5px/ms 이상**으로 튕기면 `closeSheet()`로 부드럽게 닫힙니다. 그보다 적으면 제자리로 돌아옵니다. (`bindSheetDrag` — `touchstart`/`touchmove`/`touchend`/`touchcancel`, `touch-action:none`은 핸들에만)
- 스크롤 충돌 방지: 시트가 스크롤된 상태(`scrollTop > 0`)에서는 핸들·머리에서 시작한 드래그만 닫기로 이어지고, 본문을 당기면 닫지 않고 스크롤에 맡깁니다. 맨 위(`scrollTop = 0`)에서는 본문에서 당겨도 닫힙니다. 위로 미는 제스처는 항상 스크롤.
- 바깥 `#veil` 탭(`click` + `touchend`)과 `Escape` 키로도 닫힘. `#veil`에 `cursor:pointer`·`-webkit-tap-highlight-color:transparent` 추가.
- 상단 `×` 닫기 버튼은 넣지 않았습니다(예지님 요청: "X말고 창을 내리면 내려가게 안돼?"). 마크업 텍스트 변경이 없어 Gowun Dodum 서브셋은 그대로입니다.
- 검증 ① **WebKit(iOS Safari 엔진)** 로컬 동일 바이트 390×844(DPR1, 합성 터치): 열기 → 하단 버튼 탭 닫힘 / 배경 탭 닫힘 / `Escape` 닫힘 / 핸들 140px 스와이프 닫힘 / 36px·700ms 천천히 → 제자리(열린 채) / 50px·41ms 플릭 → 닫힘 / 45px·402ms → 제자리 / `scrollTop 60`에서 본문 드래그 → 열린 채 / 같은 상태에서 핸들 드래그 → 닫힘 / `scrollTop 0`에서 본문 드래그 → 닫힘 / 위로 스와이프 → 열린 채.
- 검증 ② **Chromium 실제 터치 제스처(Input.dispatchTouchEvent), 라이브 390×844**: 핸들 150px 스와이프 → 닫힘(중간 프레임에서 시트가 손가락을 따라 내려감) / 40px 천천히 → 제자리 / 본문 위로 스와이프 → 네이티브 스크롤(`scrollTop 79`)되며 열린 채 / 스크롤된 상태에서 본문 아래로 드래그 → `scrollTop 0`으로 스크롤, 닫히지 않음 / 배경 탭·하단 버튼 탭 닫힘. 콘솔 에러 0, `scrollWidth 390`.
- 남은 확인: 실제 아이폰 사파리 기기에서의 손맛(관성 스크롤과의 경합)은 아직 실기기로 보지 못했습니다.
- 스크린샷: `screenshots/sogeumdang-sheet/live-sheet-open-390x844.png`(시트 열림), `live-sheet-scrolled-390x844.png`(하단 버튼 노출), `live-sheet-dragging-390x844.png`(손가락 따라 내려간 상태), `webkit-live-sheet-open-390x844.png` (원본: `browser/sheet-close/`)
- 라이브 반영: https://dpwl519-wq.github.io/sogeumdang/ (커밋 `b104351`, Pages `built`, 내려받은 HTML md5 = 로컬 동일)

## 검증 기록 (2026-11-30 v4 — 고운돋움(Gowun Dodum) 통일)

- 예지님이 세 가지 시안(① 고운돋움 통일 ② Pretendard ③ NanumSquareRound) 중 1번을 선택 → `Gaegu` 를 완전히 걷어내고 제목·본문 전체를 **Gowun Dodum + Sogeumdang Hanja** 로 통일.
- `@font-face` 5개 → 3개(Gowun Dodum 400 · Sogeumdang Hanja 400/700). 제목 굵기(700)는 브라우저 합성 굵기로 처리. 파일 634,636 → **446,757바이트(-188KB, -30%)**, 내장 폰트 CSS 113KB.
- 커버리지: 문서 글자 **859자 전부**(Gowun Dodum 825 · 한자 보충 34 — 素金堂·丁丑·辛未·節·陰陽 등). `document` 순회 검사 + CDN 차단 상태에서 **폴백 글자 0** (Chromium 라이브·WebKit 로컬, 입력/카드/무료/유료 전 단계).
- 픽셀 해시로 요·금·素·堂 이 내장 글리프로 그려지는지 확인(기본 글꼴과 불일치). 콘솔 에러 0, `scrollWidth 390`.
- 스크린샷: `screenshots/font-samples/live-gowun.png` (라이브 390×844), `browser/fontfix/live-chromium-*.png`, `browser/fontfix/gowun-webkit-*.png`
- 라이브 반영: https://dpwl519-wq.github.io/sogeumdang/ (커밋 `4e66289`, Pages build `built`, 내려받은 HTML md5 = 로컬 동일)

## 검증 기록 (2026-11-30 v3 — 가격 3단 분리 · 1990년 기본 · 12시진)

- Chromium 390×844 로컬·라이브: ① 990원 사주 단독 해금 → ①만 열림(②③ 잠김 유지, 요약 카드 숨김) ② 990원 타로 10장 단독 해금 → ②만 열림(열 장 스프레드·첫 장 자동 펼침) ③ 2,900원 전체 해금 → ①②③ + 요약 카드, 하단 CTA 숨김. 결제 시트 금액·상품명·버튼 문구 모두 상품별로 바뀜. 콘솔 에러 0, `scrollWidth 390`.
- 연도 기본값: `#by`·`#py` 모두 `1990년`. 월/일 비어 있으면 `카드 뽑으러 가기`는 잠김 유지.
- 12시진: `#thour`·`#pthour` 옵션 12개(자시 23:00~00:59 … 해시 21:00~22:59), 리포트 기준 문구 `시주 — 辛未시 · 미시(13:00~14:59) 기준`, 메타 `1991.05.19 · 미시`.
- 폰트: 문서 글자 859자 전부 내장(Gowun Dodum 825 · 한자 보충 34), 화면별 폴백 0자.
- 스크린샷: `browser/sogeumdang-price/*.png`

## 검증 기록 (2026-11-30 v2)

- 사주 엔진: 공개 만세력·절기 자료로 확인한 8건(1996-03-13 丙子·辛卯·己酉, 2018-02-06 戊戌·甲寅·己巳, 2018-02-04 06/07시 입춘 경계, 2005-01-08 甲申·丁丑·壬辰, 2026-11-30 丙午·己亥·戊申, 2027-01-01 丙午·庚子·庚辰, 1991-05-19 辛未·癸巳·己丑) 일치, 일주 512건 전수 일치, 시주 4건(자·축·오·조자시) 일치, 음력 변환 800건 일치.
- Chromium 390×844: 신년운세 → 무료 3장 → 990 심화(8글자·10장) 전체 플로우 콘솔 에러 0, `scrollWidth 390`. 5개 카테고리 모두 통과.
- WebKit 390×844: 전체 플로우 통과(에러 0). 이 리눅스 WebKit 빌드는 DPR2·backdrop-filter에서 크래시가 있어(엔진 빌드 문제) 캡처는 DPR1·전환 끔 상태로 촬영.
- 360/375/430px: 가로 넘침 0.
- 폰트 커버리지: 문서 전체 글자 709자 중 Gaegu 662·Gowun Dodum 675·한자 보충 34자를 내장, `document` 순회 검사로 **폴백 글자 0** (Chromium·WebKit, CDN 차단 상태에서도 동일).
- 스크린샷: `browser/love-saju/v2-*.png`, `browser/fontfix/*.png`

## 실행

```bash
open index.html          # macOS
# 또는
python3 -m http.server   # http://localhost:8000
```
