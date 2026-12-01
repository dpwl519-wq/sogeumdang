# 소금당 素金堂

사주·타로 리포트 — 인터랙티브 웹 프로토타입. (만세력 8글자 990원 · 타로 10장 990원 · 전체 2,900원)

단일 HTML 파일(`index.html`) 하나로 동작하고, 빌드가 없습니다. 사주·타로 문장은 Supabase Edge Function(`sogeumdang-reading`)이 Gemini로 써 주지만, **AI가 연결되지 않거나 실패하면 파일 안의 규칙 기반 풀이가 그대로 남아 화면이 비지 않습니다.** 캐릭터 이미지(점프하는 말티즈 WebP 누끼)와 웹폰트가 파일에 내장되어 있어 네트워크 없이도 동일하게 보입니다.

- 기준 화면: iPhone 폭 390px (iOS Safari). 360~430px에서 가로 넘침 없음.
- 타로: 정통 78장(메이저 22 + 마이너 56) 중 열 장을 펼쳐 세 장 선택 · 990 심화는 고른 3장 + 새로 뽑은 7장으로 열 자리 스프레드.
- 폰트: **Gowun Dodum(고운돋움) 한 서체로 제목·본문 통일** — 400 한 벌만 내장하고 제목은 브라우저가 굵게 그립니다. **문서에 등장하는 모든 글자를 빠짐없이 담은 서브셋**을 woff2로 내장하고, 고운돋움에 없는 한자·기호(素金堂·丁丑·辛未 등 34자)는 Noto Sans KR에서 뽑은 `Sogeumdang Hanja`로 함께 내장했습니다. `unicode-range` 밖의 글자(사용자가 입력한 메모 등)는 개인정보 보호를 위해 외부로 보내지 않고 기기 기본 글꼴로 대체됩니다.
- 라이브: https://dpwl519-wq.github.io/sogeumdang/

## 흐름 (2026-11-30 v2)

1. **고민 선택 + 사주 정보** — **2027 신년운세**(맨 앞, NEW) · 연애운 · 직장운 · 재물운 · 부동산 5종, 카테고리마다 고민 4개. 생년월일은 **양력/음력 토글**로 넣을 수 있고(음력은 양력으로 바꿔 계산·표시), 태어난 시간은 **12시진(자·축·인·묘·진·사·오·미·신·유·술·해)**에서 고릅니다(모르면 '시간을 몰라요'). 연도 드롭다운은 **'년'으로 비어 있고 목록이 2026년 → 1955년 역순**이라, 아이폰 기본 피커를 열면 체크 없이 바로 2026년부터 보입니다(월·일이 비어 있으면 다음 버튼은 계속 잠김). 함께 볼 사람 정보(선택), 한 줄 메모(선택), `예시로 채우기`로 빠른 시연.
2. **타로 카드 3장 뽑기** — 카드 10장 중 5장을 펼쳐 두고, 탭하면 카드가 뒤집히며 카드명·키워드 표시. 3장을 고르면 정렬되고, 다시 탭하면 취소·교체.
3. **무료 맛보기 + 3단 가격 (990 · 990 · 2,900)**
   - 무료: **지금의 온도 + 매일 카드 3장 해석** — 리포트 맨 위(제목 아래, 일주 맛보기 박스 바로 위)에 **지금의 온도** 게이지가 한 줄 설명과 함께 놓이고, 뽑은 카드 Ⅰ·Ⅱ·Ⅲ의 해석이 모두 열립니다(Ⅰ 현재 흐름, Ⅱ 그 사람 마음, Ⅲ 조언) + **사주 일주(日柱) 맛보기**(일간 해설·오행·음양). 온도는 사주 일주 기본값(61~70)에 뽑은 세 장을 **Ⅰ 50% · Ⅱ 30% · Ⅲ 20%** 로 더하고 고른 주제(love·work·money·estate·newyear)를 얹어 **38~94** 안에서 매번 달라집니다 — 78장 전부에 고유 기운(`cardHeat`: 메이저 22장은 의미대로 -20~+16, 수트 56장은 수트 기운 + 숫자/계급 기운)이 있어 같은 사주라도 카드가 달라지면 온도가 뚜렷하게 바뀝니다.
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
  - `소금이의 한마디`(`#aiClosing`)는 규칙 기반일 때도 **카테고리별 15문장 풀**(연애·직장·재물·부동산·2027 신년운세 각 15문장)에서 고릅니다. 온도 구간으로 **high(76 이상 · 확신·추진)** / **mid(60~75 · 균형·점검)** / **low(59 이하 · 정리·쉬어가기)** 5문장씩 나뒀고, 그 안에서 뽑힌 세 장·일주(`s.ganzi`)·고민 주제(`theme.k`) 조합으로 한 문장을 골라(`closingFor(..., temp)`) 매번 달라집니다. AI 응답의 `closing` 필드가 오면 `aiApply`가 같은 자리를 그 문장으로 교체합니다.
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

## 검증 기록 (2026-12-01 — 연도 칸 네이티브 select로 되돌리고 2026년부터 역순 배포)

- 예지님 판단("아냐 너무 공수들일게아닌데 2026년 기준으로 뜨게해줘 걍")으로 **커스텀 연도 바텀시트 시안은 접고** 원래의 네이티브 `<select>`(`#by`·`#py`)로 돌렸습니다. 시트 관련 CSS(`.ybtn`·`.ysheet`·`.ys-row` 등)·마크업(`#yearSheet`·`#yearVeil`)·자바스크립트(`openYear`·`buildYearList` 등)·`bindSheetDrag` 일반화는 워킹트리에서 모두 되돌렸습니다.
- `fillYearSelect(el, from, to)` 추가: `'년'`(value `""`, `disabled selected`) 바로 다음에 **올해(2026) → 1955년 역순**으로 채웁니다. 아이폰 기본 피커는 지금 고른 값(`'년'`)에서 열리므로 **체크 없이 2026년부터 바로 보입니다**. 기존 `startAt1990`(칸을 누르면 1990년으로 맞추던 핵)은 삭제했습니다.
- 월·일·시진·음력 윤달·`예시로 채우기`(1991.05.19)·다음 버튼 잠금 로직은 그대로입니다(연도 옵션 순서에 의존하는 코드 없음 — `Number(el.value)`로만 읽음).
- 검증 ① **로컬 WebKit(iOS Safari 엔진) 390×844**: `#by`·`#py` 옵션 값이 `['', '2026', '2025', … '1955']`(73개) 일치 · 초기값 `''`(화면은 회색 `년`) · 네이티브 `<select>` 유지 · 월·일 비면 다음 버튼 잠김 · 1991년 선택 시 일수 31일 → 월·일 채우면 다음 버튼 열림 · `예시로 채우기` 1991/5/19 · 상대방 연도 1988 선택 시 일수 갱신 · 새로고침 후에도 초기값 `''` · 가로 스크롤 없음(390px) · **콘솔 에러·경고 0**. (`qa-year-native.py`)
- 검증 ② **라이브(https://dpwl519-wq.github.io/sogeumdang/) WebKit 390×844**: 같은 항목 재확인 — 아래 라이브 검증 줄 참고.
- 동기화: `love-saju-tarot-proto/index.html` 같은 바이트(md5 `4000d70971f794026a90c1800fa8a78e`).
- 스크린샷: `browser/year-native/01-initial.png`, `02-year-field.png`(초기 '년' 칸), `03-picked.png`, `04-reload.png`, `browser/year-native/live-*.png`

## 검증 기록 (2026-12-01 — STEP 0(이름·생년월일) 첫 화면 + 브라우저 뒤로가기 라이브 배포)

- 첫 화면이 **STEP 0(이름 또는 닉네임 · 생년월일 · 태어난 시간)** 으로 바뀌었습니다(이전 STEP 1의 사주 정보 입력을 앞으로 분리). 이름은 선택이며 비우면 `김소금`으로 부릅니다. 이름은 리포트 제목·요약 카드·AI 문장의 `김소금님` 자리에만 끼워 넣고, AI 요청(payload)에는 보내지 않습니다. 생년월일과 시간이 채워져야 `다음 · 고민 고르기`가 열립니다.
- 단계 표시 `#steps`가 3칸 → 4칸(s0~s3)으로 늘고, 화면 안 뒤로가기(`#backTo0` — `이름 · 1991.05.19`처럼 지금 값 표시)와 `#dock0`이 추가되었습니다.
- **브라우저 뒤로가기**: `go(id, fromPop)` — 앞으로 이동할 때만 `history.pushState({step:id},'', '#'+id)`로 한 칸씪고, 초기 로드에서 `history.replaceState({step:'s0'},'', '#s0')`. `popstate`에서 `e.state.step`으로 `go(step, true)`를 불러 **iOS Safari `<`·왼쪽 스와이프·안드로이드 뒤로가기가 s3 → s2 → s1 → s0 순서로** 돌아갑니다.
- 화면 안 버튼도 같은 히스토리를 되감습니다: `#backTo0`은 `history.back()`(현재 상태가 s0가 아니면), 카드 다시 보기의 `go('s2')`는 새로 쌓기.
- **결제 시트**: 열 때 `history.pushState({step:curStep(), sheet:true, sku},'', '#pay')`를 한 칸 쌓아, 시트가 열린 채 뒤로가기를 누르면 **시트만 먼저 닫히고 화면(s3)은 그대로** 있습니다. 화면 버튼·배경 탭·스와이프·`Escape`로 닫을 때는 `closeSheet()`가 그 칸을 `history.back()`으로 되감아 빈 뒤로가기가 남지 않습니다. 앞으로가기로 시트 자리에 돌아오면 시트를 다시 띄웁니다(`openSheet(sku, true)`).
- 검증 ① **로컬 WebKit(iOS Safari 엔진) 390×844 · 실제 히스토리**: 32개 항목 전부 통과 — 초기 `s0`/`#s0` · 이름 입력 반영 · s0→s1→s2→s3 각각 `history.state.step`과 `#hash` 일치(히스토리 5칸) · `go_back()` 3번으로 s3→s2→s1→s0 · 돌아온 s0에 입력값 유지 · 시트 열고 뒤로 → 시트만 닫힘(s3 유지) → 한 번 더 뒤로 → s2 · 버튼으로 시트를 닫은 뒤 뒤로 한 번이면 바로 s2(빈 칸 없음) · `#backTo0` → s0 · `go_forward()` → s1 → s0. 콘솔 에러 0 · 페이지 예외 0.
- 검증 ② **라이브(https://dpwl519-wq.github.io/sogeumdang/) Chromium 390×844**: 같은 34개 항목 전부 통과(STEP 0 → 1 → 2 → 3 → `go_back()` 3번으로 3→2→1→0, 시트 뒤로가기 포함), **콘솔 에러 0 · 페이지 예외 0 · 폰트 폴백 0/312자**.
- 폰트 검사 방식 변경: 기존 `canvas.measureText` 폭 비교는 이 환경에서 한글 전각(24px) 때문에 내장 서체도 대체 서체와 폭이 같아 **거짓 불합격**(기존 라이브에서도 95자)이 납니다. 글자 하나를 내장 서체와 없는 서체(`ZZNoSuchFontZZ`)로 48px 캔버스에 그려 **픽셀 버퍼가 같은지** 비교하는 방식으로 바꿔 새 STEP 0 문구까지 포함해 0자를 확인했습니다(`work/fontpixel.js`).
- 동기화: `love-saju-tarot-proto/index.html` 같은 바이트(md5 `6ce8cb1aabce8f6de2c90c27017bdb02`).
- 스크린샷: `screenshots/sogeumdang-step0/live-step0.png` (라이브 390×844 DPR3, 이름 `예지` 입력 상태), `browser/live-step0-clean-*.png`, `browser/live-step1-back-*.png`
- 라이브 반영: 커밋 `67bbbe5`, Pages build `built`, 내려받은 HTML md5 = 로컬 동일

## 검증 기록 (2026-12-01 — 지금의 온도 78장 반영 · 한마디 문장 풀 · 기본값 61 라이브 배포)

- 문제: `flowTemp = 48 + (ganzi % 9) * 4 + (c1이 sun/star/moon/strength/justice일 때만 가산)` — 78장 중 5장만 가산점이 있고 나머지 73장은 0이라, 같은 생년월일이면 사실상 고정값이었습니다. 라이브(수정 전) 실측: 1991-05-19 기준 카드에 따라 나올 수 있는 값이 **6가지(68·76·80·82·86·90)**뿐이고 **73장은 전부 76**.
- 수정: `flowTemperature(s, c1, c2, c3, cat)` — 일주 기본값 `61 + (ganzi % 12) * 0.9`(61.0~70.9) + 세 장 가중합(`cardHeat(c1)*0.5 + cardHeat(c2)*0.3 + cardHeat(c3)*0.2`) × 1.5 + 주제 보정(`newyear +1 · love +3 · work 0 · money -2 · estate -3`) → `Math.round`, 38~94 클램프.
- `cardHeat`: 메이저 22장은 의미 기반 표(`MAJOR_HEAT`, 태양 +16 · 여왕제 +10 · 세계 +11 · 탑 -20 · 죽음 -14 · 달 -13 · 은둔자 -12 · 정의 0 등, -20~+16), 수트 56장은 수트 기운(`wand +9 · cup +2 · pentacle -1 · sword -7`) + 숫자/계급 기운(`A +6 · 2 -2 · 3 +1 · 4 0 · 5 -6 · 6 +3 · 7 -1 · 8 +2 · 9 -3 · 10 -4 · P +2 · Kn +5 · Q +4 · K +3`). 78장 모두 매핑(미매핑 0), 서로 다른 기운 값 32가지.
- 기본값 이력: 처음엔 `64`로 넣었다가 예지님 지시로 **2026-12-01에 `64 → 61`로 한 줄 내렸습니다**(low 구간이 더 자주 나오도록). 아래 분포·화면 검증은 모두 `61` 기준입니다.
- 분포(무작위 3장 × 일주 0~59 × 5개 주제, 20,000회): **38~94, 평균 67.5, 54가지 값**. 상·하한에 잘리는 비율은 94가 0.002%, 38이 0.006%로 거의 없습니다. 같은 일주(ganzi 32)·같은 주제에서 세 장 조합(78×77×76)이면 **49가지** 온도가 나옵니다(46~94).
- `소금이의 한마디`: `CLOSING`을 카테고리별 **15문장**(연애·직장·재물·부동산·2027 신년운세 × 온도 high/mid/low 각 5문장, 총 75문장)으로 늘렸습니다. 구간은 온도 그대로 — **high 76 이상**(확신·추진·행동) / **mid 60~75**(균형·점검·꾸준함) / **low 59 이하**(쉬어가기·정리·무리하지 않기). `closingFor(cat, c1, c2, c3, s, theme, temp)`가 `tempBand(temp)`로 5문장 묶음을 고르고, 그 안에서 `cat|theme.k|c1.id|c2.id|c3.id`와 `s.ganzi` 해시로 한 문장을 정합니다. 기존 4개 카테고리의 원래 문장은 각 low/mid 풀에 그대로 남겼습니다.
- 구간 분포(무작위 3장 × 일주 0~59 × 5개 주제 20,000회): **low 15.4% · mid 69.1% · high 15.5%**(기본값 64에서는 8.5 / 64.5 / 27.0). 15개(5개 주제 × 3구간) 검사 모두 고른 묶음의 문장이 나왔고(불일치 0), 각 묶음 5문장이 모두 선택됐습니다(한 묶음당 49~850회).
- WebKit 390×844 실제 화면 검증: 5개 주제 × 3구간 = **15건 모두 온도와 한마디 구간이 일치**(온도 56·57·58·58·59·60·62·65·67·68·76·76·76·79 등), 콘솔 에러 0. 스크린샷: `screenshots/sogeumdang-temp-dynamic/{카테고리}-{구간}-temp.png`·`-closing.png`.
- 폰트: 75문장을 더하면서 문서 글자가 859 → **866자**로 늘었습니다. `build_fonts.py`로 서브셋을 재생성했습니다 — 고운돋움 831자 + 한자 보충 35자, 커버리지 866/866, `꼼`을 비롯해 예전에 빠져 있던 글자도 모두 포함. 렌더된 화면(입력·카드·리포트·결제 시트·해금)에서 **폴백 0자**. 파일 크기 458,411 → **470,279바이트**(+11,868).
- WebKit 390×844 로컬 실행(무작위 10장 중 3장 선택 → 해석 보기, AI 호출 끔): 회차마다 리포트 진입·콘솔 에러 0, 카드가 바뀌면 온도도 바뀜(게이지 폭 = 온도%).
- `#aiClosing` AI 교체 경로: 리포트 안에서 `aiApply({closing: ...})` 호출 시 `#aiClosing` 텍스트가 규칙 기반 문장 → AI 문장으로 바뀜(확인함). Edge Function `sogeumdang-reading`은 `free`·`full` 모두 `closing`을 응답에 포함(2026-12-01 저장 응답 `out-free.json`·`out-full.json`에 `closing` 존재)이라 AI 응답 시에도 같은 자리가 갱신됩니다.
- 폰트: 새 문장·새 설명 글자가 모두 내장 서브셋 `unicode-range` 안에 있어 폴백 0자(추가 글자 0).
- `love-saju-tarot-proto/index.html` 도 같은 바이트로 동기화(md5 `42b7613f229571eb78a94a0a2f356792`).
- 라이브 배포: 커밋 `46c92be` → `dpwl519-wq/sogeumdang` `main` 푸시 → GitHub Pages `built`(2026-12-01 03:35:51Z). 라이브 HTML은 로컬과 **바이트 동일**(470,279바이트, md5 `42b7613f…`).
- 라이브 실측(390×844 iPhone UA, 실 Gemini 호출): ① 2027 신년운세 · 컵왕/완드9/완드왕 → **73 mid**, 규칙 문장 `2027년은 아직 백지예요…` → AI 응답 후 `2027년은 단단한 토대 위에 온기가 더해져…`로 `#aiClosing` 교체 확인 ② 연애운 · 매달린사람/소드시종/펜타클9(같은 생년월일) → **55 low**, 규칙 문장 `지금은 밀어붙이지 않는 게 좋아요…` → AI 응답 후 `조급한 마음을 내려놓고…` ③ 재물운 · 여황제/컵5/컵9(AI 끔) → **65 mid**, `버는 힘보다 지키는 습관이 오래 갑니다…`. 세 번 모두 온도와 한마디 구간 일치, 콘솔 에러 0.
- 라이브 폰트: AI를 끈 리포트 화면 486자 전부 내장 서브셋 안(폴백 0자). AI가 새로 쓴 문장에는 서브셋에 없는 글자가 섞일 수 있습니다(이번 1회차 `귀·끄·랫·멋·셔·징·혜` 7자) — 그 글자만 시스템 폰트로 대체됩니다. 간지 한자(丙午·己丑 등)는 한자 보충 35자 안에 모두 있습니다. 필요하면 서브셋을 KS X 1001 2,350자로 넓힐 수 있습니다(고운돋움 69,704 → 140,104바이트, HTML +94KB).
- 스크린샷: `screenshots/sogeumdang-live-temp/live-report-1.png`·`live-report-2.png`(라이브 리포트 상단, 온도 띠), `live-report-1-closing.png`·`live-report-2-closing.png`(AI가 새로 쓴 소금이의 한마디).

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

## 검증 기록 (2026-12-01 — STEP 0 첫 화면 다듬기 · 예지님 요청 4건)

- **제목 한 줄**: `#s0 h1`의 `<br>`을 빼고 `#s0 h1{font-size:clamp(21px,7.2vw,31px);letter-spacing:-.02em}` — WebKit 390×844에서 28.08px·높이 36px, 375에서 27px·35px, 360에서 25.92px·33px로 모두 `getClientRects().length === 1`. 가로 넘침 0(`scrollWidth`=뷰포트). 430px에서는 31px(원래 크기)까지 커집니다.
- **헤더 로고 전신**: `.brand .m`이 쓰던 얼굴 전용 이미지(17KB)를 걷어내고 `.m` 기본 전신 말티즈를 그대로 쓰도록 했습니다. 크기 46→52px, `.top` 여백 14/12→11/9px로 헤더 높이는 77px 그대로. 파일 476,830 → 454,312바이트(-22.5KB).
- **말풍선 옆 동그라미 제거**: `.intro .m`에 `border-radius:0; box-shadow:none; background-color:transparent` — `#s0`·`#s1` 모두 테두리·흰 원 없이 캐릭터만. 다른 곳(요약 카드·마무리·결제 시트)의 동그라미는 그대로입니다.
- **태어난 연도 빈 칸**: `#by`는 처음에 `년`(값 `""`)으로 보이고, `touchstart`/`pointerdown`/`mousedown`/`focus` 때 값이 비어 있으면 `1990`으로 맞춰 iOS 피커가 1990년 근처에서 열립니다. `예시로 채우기`는 그대로 1991년을 채웁니다.
- **상대 정보 기본값**: `#pNoTime` `aria-pressed="false"`·`state.pNoTime=false`로 처음엔 체크 안 됨, `#pthour`의 `disabled` 제거, `#py`도 `년`으로 비워 두고 누르면 1990년부터(=`#by`와 같은 처리). `#partnerSw`가 꺼져 있으면 여전히 선택 사항이라 '카드 뽑으러 가기'는 막지 않습니다.
- 라이브: https://dpwl519-wq.github.io/sogeumdang/ — 커밋 `8dc9ac8`(제목·헤더·동그라미·연도) + `f429b63`(상대 정보 기본값), Pages `built`, 내려받은 HTML md5 `83742594e49ad444f6fd2eb8591fa862` = 로컬 동일. 콘솔 에러 0.
- 스크린샷: `screenshots/sogeumdang-step0/live-step0-oneline.png`(WebKit 390×844), `live-step0-oneline-375x812.png`, `live-step0-oneline-360x780.png`, `live-step1-intro.png`(STEP 1 말풍선 옆), `live-step1-partner.png`(상대 정보 비어 있음), `live-step0-chromium-desktop.png`(Chrome 교차 확인).
- 검증 환경 메모: 이 리눅스 WebKit 빌드는 TLS가 없어(`Page.goto https` → "TLS support is not available") Pages에서 내려받은 바이트를 같은 URL로 라우팅해 390×844로 렌더했고, Chrome(Windows, 라이브 직접 접속)에서도 같은 렌더(430px·31px·한 줄)를 확인했습니다.

## 검증 기록 (2026-12-01 — 헤더 클로즈업 · AI 로딩 화면 · 온도/한마디 통합 박스 · 면책 정리)

- **헤더 로고 상반신 클로즈업**: `.brand .m`을 `background-size:130% auto; background-position:50% 0%`로 바꿔 얼굴~앞발·가슴까지만 크게 보이게 했습니다(다리는 원 밖으로 잘림). 말풍선 옆 `.intro .m`(72px)은 전신 그대로.
- **AI 로딩 화면**: STEP 2 `해석 보기` → `buildReport()`로 뼈대만 먼저 만들고 `#loading` 오버레이를 띄운 뒤 `sogeumdang-reading` 응답을 기다립니다. 응답이 오면 AI 문장을 모두 채운 완성 리포트를 한 번에 열고(기본 문장이 먼저 보였다가 바뀌는 `#aiStrip` 방식 제거), 503·오류·22초 타임아웃이면 조용히 기본 풀이로 엽니다.
- **게이지**: `requestAnimationFrame`으로 0 → 85%까지 11초 ease-out, 응답이 오면 `ldTo(100,420)`으로 마저 채우고 0.32s 페이드아웃. 진행 지점(`left:%`)에 44px 소금이가 `ldBob`(0.92s)으로 살짝 통통 튀며 따라갑니다.
- **심화 해금**: `aiDeepen()`도 같은 로딩(제목 `소금이가 심화 리포트를 마저 쓰고 있어요`)을 짧게 보여 준 뒤 완성본을 적용.
- **읽는 중 뒤로가기**: `popstate`에서 `ldStop()`으로 오버레이만 닫고 늦게 온 응답은 버립니다(스텝이 저절로 넘어가지 않음).
- **온도 + 한마디 통합 박스**: `.temp-strip` 안에 온도 미터와 `.ts-close`(점선 구분선 + 동그라미 없는 소금이 54px + `소금이의 한마디`)를 넣고, 설명 한 줄은 박스 밖 `.meter-note`(9.5px · #A9A49C)로 뺐습니다. 맨 아래 `.closing` 박스는 제거.
- **면책 중복 정리**: `body.on-s3`에서 `footer.disclaimer`를 숨겨 STEP 3에는 리포트 끝 문구 하나만 남깁니다.
- **폰트**: 새 문구 글자 전부 내장 서브셋에 포함(`마지막 문장을 다듬고` → `쓰고`로 바꿔 미포함 글자 `듬` 제거). 내장 글꼴 검사 결과 화면에 그려지는 글자 중 폴백 0자.
- **라이브**: https://dpwl519-wq.github.io/sogeumdang/ — 커밋 `d3b75a8`, Pages `built`, 내려받은 HTML md5 `c8af37f3b8703ca5f7ced25ac67e86a2` = 로컬 동일.
- **스크린샷**: `screenshots/sogeumdang-step0/live-step0-closeup.png`(헤더), `live-loading.png`(66%), `live-report-unified.png`(통합 박스) — 모두 WebKit 390×844.
- **환경 메모**: 이 리눅스 WebKit은 TLS가 없어 라이브 HTML을 내려받아 같은 URL로 라우팅해 촬영했습니다. Chromium은 `libnspr4`가 없어 실행 불가.
- **서버 상태**: `sogeumdang-reading`을 직접 호출하면 지금 `503 gemini_unavailable`(모든 모델 429 · Gemini 할당량 초과). 이 상태에서는 로딩 후 기본 풀이로 열립니다. 모델 순서 변경은 Supabase 토큰이 401(무효)이라 적용하지 못했습니다.

## 공유 카드 — 시안 (2026-12-01, 로컬만 · 배포 안 함)

입소문용 ① 요약 카드 이미지 저장 ② 친구에게 보내기를 STEP 3에 넣었습니다. **아직 push·배포하지 않았고, 예지님께 시안을 보여 드린 뒤 올립니다.**

- **위치**: 무료 `카드 Ⅰ·Ⅱ·Ⅲ` 종이 박스 바로 아래, `심화 리포트`(유료 잠금) 위 — `#report > .share-block` (높이 117px, 390px 폭에서 한 줄 제목 + 버튼 2개).
- **① 카드 저장** (`#cardSaveBtn`): 1080×1350(4:5) 캔버스를 그려 PNG로 저장합니다 — `SOGEUMDANG · 素金堂` 헤더 · 소금이(내장 WebP의 잉크 영역만 잘라 그림) · `{이름}님의 오늘의 흐름 온도 {temp}°` · 온도 막대 · `일주 己丑 · 기름진 밭 같은 사람`(일간별 별명) · `소금이의 한마디`(화면에 보이는 문장 그대로, AI가 다듬었으면 그 문장) · 하단 `sogeumdang.com` + 날짜. **생년월일·시간·메모는 그리지 않습니다.**
  - 문장 길이에 맞춰 38px 3줄 → 33px 4줄로 자동 축소하고 영역 안에서 세로 가운데 정렬합니다.
  - 아이폰(`isIOS()`)에서는 `navigator.share({files:[File]})`로 공유 시트를 띄우고(‘이미지 저장’ 선택), 그 밖에는 `<a download>`로 바로 내려받습니다. 둘 다 안 되면 미리보기 모달(`#cardVeil`)에서 길게 눌러 저장하도록 안내합니다.
- **② 친구에게 보내기** (`#cardShareBtn`): `navigator.share({title, text, url})` — 예: `소금이가 내 2027 신년운세 봐줬어. 너도 무료로 3장 뽑아 봐!` / 미지원이면 클립보드 복사 + 토스트.
- **주소 설정 한 곳**: `SHARE = { site, url }` — `site`는 카드 하단 워터마크(`sogeumdang.com`), `url`은 공유 링크(`https://dpwl519-wq.github.io/sogeumdang/`). **`sogeumdang.com`은 아직 DNS가 없어서** 도메인을 붙이기 전에는 카드에 적힌 주소로는 열리지 않습니다(아래 검증 기록 참고).

## 검증 기록 (2026-12-01 — 공유 카드 저장·친구에게 보내기 시안, 로컬)

- **폰트**: 문서 883자 + KS X 1001 2,350자 전부 내장 서브셋 안 — 새 문구·카드 문구 **폴백 0자**(WebKit 390×844, 화면에 보이는 글자 315자 + `cardData()` 문자열 전수).
- **콘솔 에러**: AI 엔드포인트를 끄고 STEP 0 → 3 → 카드 저장 → 친구에게 보내기까지 돌려 **페이지 예외 0 · 콘솔 에러 0**. 가로 넘침 0(`scrollWidth 390`).
- **카드 PNG**: 실제 캔버스 산출물 `screenshots/sogeumdang-share/summary-card-sample.png` (1080×1350, 131,377바이트). 저장 버튼 다운로드 경로도 확인 — `sogeumdang-newyear-20261201.png` 142,413바이트(`saved-by-button.png`), 토스트 `카드 이미지를 저장했어요`.
- **중복 문장 제거**(예지님이 찾은 ‘마지막 문장 두 번 반복’): 연속으로 **똑같은 문장 59곳** + 어미만 바꿔 되풀이한 문장 **23곳** + 카드 두 장(`cupq`·`pentq`)이 똑같던 `c27` 1곳 = **83문장**을 지웠습니다. 위치는 `CARD_EXTRA`(78장 `c27`) 70곳 · `CARDS`(카드별 무료 해석 `c2`) 12곳 · `cup7.ny` 1곳. 문장을 새로 쓰지 않고 중복만 제거했으며, 다시 훑어 남은 연속 중복은 0입니다. 남는 것은 수트 공통 오프닝(`… 자리예요.`)만이고 뒷문장은 모두 다릅니다.
- **해금 후 화면 확인**: 데모로 전체 해금 → 10장 해석(`#dcards`) 10개 전부 렌더 · 연속 중복 문장 0 · 페이지 예외 0. 카드 뒷면 문구는 `state.cat==='newyear' ? ex.c27 : c.c2[cat]`(L3066)에서 나옵니다.
- **10장 항목 카드 매칭**(추가 요청): `#dcards`의 각 ①~⑩ 항목 헤더에 **미니 카드**(34×52, `.sc`와 같은 먹선·그림자, `glyphSVG` + 모서리 카드 번호)를 넣고 그 옆에 `제목` + `카드명 · 키워드`(`c.kw`)를 두었습니다. 자리 설명(`d.l`) 다음에 `→ {카드명} 카드가 말하는 이 자리의 뜻` 라벨을 넣어 타로를 모르는 사람도 윗문단/아랫문단을 이어 읽게 했습니다. 화살표는 글자 대신 `#arrow` SVG(글꼴 폴백 방지). 스크린샷: `screenshots/sogeumdang-deck/deck-spread-390x844.png` · `deck-items-1~3-390x844.png`(10개 항목 · 미니 카드 10 · 라벨 10, 폰트 폴백 0자, 페이지 예외 0).
- **아이폰 공유 시트 경로**(이 리눅스 WebKit에는 `navigator.share`가 없어 스텁으로 코드 경로 확인): 카드 저장 → `navigator.share({files:[File(image/png, 132KB)]})`로 공유 시트만 띄우고(‘이미지 저장’을 고르면 사진에 저장), 친구에게 보내기 → `navigator.share({title:'소금당 素金堂', text:'소금이가 내 2027 신년운세 봐줬어. 너도 무료로 3장 뽑아 봐!', url:'https://dpwl519-wq.github.io/sogeumdang/'})`.
- **미리보기 모달**: `#cardVeil` 열림(이미지 180KB data URL) → 닫기 정상. **전체 해금(데모) 후에도** 공유 영역 유지 · 요약 카드 표시.
- **스크린샷**(WebKit 390×844): `screenshots/sogeumdang-share/step3-share-buttons.png`(공유 버튼 영역), `step3-share-context.png`(무료 3장 → 공유 → 심화 리포트), `step3-share-top.png`, `card-preview-modal.png`.
- **크기**: `index.html` 575,569 → **588,222바이트**(+12,653 — 공유 카드 +15,238, 중복 문장 제거 -3,829, 10장 미니 카드 +1,244). `love-saju-tarot-proto/index.html` 같은 바이트로 동기화(md5 `07fa2a7575f16ae8de96cb4cf130bae0`). **git push 하지 않았습니다.**
- **환경 메모**: 이 컨테이너의 WebKit이 긴 세션에서 간헐적으로 죽어(메모리) 단계별로 브라우저를 새로 띄워 검사했습니다. dsf=2에서 큰 캔버스 PNG 인코딩이 실패하는 경우가 있어 카드 생성·저장 검사는 dsf=1로 돌렸습니다(캔버스 출력 1080×1350은 동일).
- **남은 결정**: ① 카드 워터마크를 지금 열리는 주소(`dpwl519-wq.github.io/sogeumdang`)로 바꿀지, `sogeumdang.com` 도메인을 먼저 붙일지 ② 스프레드(친구 초대) 같은 다음 바이럴 기능은 이 시안 확인 후.

## 검증 기록 (2026-12-01 — 고운돋움 서브셋 KS X 1001 상용 한글 2,350자 확장)

- **서브셋**: 문서 873자 + KS X 1001 상용 한글 2,350자(EUC-KR 0xB0A1~0xC8FE) = **2,496자** 내장(Gowun Dodum 2,461 · Sogeumdang Hanja 35 그대로). `work/fontfix/build_fonts.py`에 `ks1001_hangul()`을 넣어 재생성했습니다.
- `룻`(U+B8FB) · `혜`(U+D61C) · `귀`(U+ADC0) 모두 KS X 1001 안에 들어 있어 따로 더할 글자는 없었고, 고운돋움 원본도 2,350자를 전부 갖고 있어 한자 보충으로 넘어간 글자는 기존 35자 그대로입니다.
- **크기**: `index.html` 459,228 → 575,569바이트(+116,341바이트, +25.3%). 고운돋움 woff2 69,980 → 150,216바이트, 한자 400 5,844 → 5,824바이트(글자 집합 동일). `love-saju-tarot-proto/index.html`도 같은 바이트로 동기화.
- **라이브**: https://dpwl519-wq.github.io/sogeumdang/ — 커밋 `3207959`, Pages `built`, 내려받은 HTML md5 `ba6e95d5b3260a02d0d54bd6ab1bf8bf` = 로컬 동일(두 파일 md5 동일).
- **이름 글자 렌더(WebKit 390×844, 라이브 바이트)**: 이름 칸에 `룻혜울` 입력 → STEP 0 · STEP 1 · STEP 3 각각에서 `룻`·`혜`·`울`·`귀`를 고운돋움 스택과 없는 서체(`ZZNoSuchFontZZ`)로 그려 픽셀 비교 → 네 글자 모두 다름(내장 글리프로 렌더). 화면 글자 전수 폴백 0자(STEP 0 228자 · STEP 1 238자 · STEP 3 310자), `document.fonts.check('44px "Gowun Dodum"','룻혜울')` true, `scrollWidth 390`. STEP 1 `룻혜울님 · 1991.05.19`, STEP 3 `룻혜울님의 2027 신년운세`까지 확인.
- **KS 2,350자 전수 픽셀 비교**: 폴백 0자 · 빈 글리프 0자.
- **콘솔 에러**: AI 엔드포인트(`sogeumdang-reading`)를 막고 전체 플로우를 돌리면 0건. 라이브 그대로 두면 이 리눅스 WebKit의 TLS 미지원으로 `TLS support is not available`과 supabase fetch 접근 오류 2건이 뜨는데, 환경 문제이며 페이지 JS 오류는 아닙니다(로컬 파일 검사에서도 동일).
- **스크린샷**: `screenshots/sogeumdang-step0/live-font-2350.png`(STEP 0 이름 칸 `룻혜울`), `browser/fontfix/live-font-2350-step1.png`(말풍선·뒤로가기 이름), `browser/fontfix/live-font-2350-step3.png`(리포트 제목).

## 검증 기록 (2026-12-01 — STEP 3 하단 `요약 복사` · `다시 뽑기` 좌우 배치)

- **증상**(예지님 화면 캡처 `IMG_9951`): 요약 카드 아래 `요약 복사` · `다시 뽑기`가 왼쪽에 **위아래로 작게** 쌓여 있었고, 위 `카드 저장` · `친구에게 보내기`와 높이·모서리가 달랐습니다.
- **원인은 CSS가 아니라 마크업 파싱**: 잠금 미리보기 `#aiMindPrev`를 `mindBody.split(' ').slice(0,13)`으로 잘라 넣어 **HTML이 중간에서 끊기며 `<b>`가 닫히지 않았고**(`Ⅱ`와 `황제</b>` 사이), 브라우저가 그 뒤의 모든 블록을 그 `<b>`로 감쌌습니다. 그 결과 `.sum-actions` 안의 두 버튼이 **`<b>` 한 덩어리**가 되어 grid/flex 컬럼이 먹히지 않고 왼쪽에 세로로 붙었습니다(리포트 맨 아래 면책 문구까지 `<b>`에 감싸여 있었음).
- **수정**: ① 잠금 미리보기는 새 `plainCut()`(태그를 걷어낸 뒤 단어 수로 자름)을 쓰도록 `#aiMindPrev` · `#aiPatternPrev` 교체 ② `.sum-actions`를 `display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%`로, 두 버튼은 `height:46px · border-radius:14px · 가운데 정렬 · font-size:12px` ③ `다시 뽑기`는 먹색 채움(`.btn-dark`, 흰 글자·흰 아이콘), `요약 복사`는 화이트 아웃라인(`.btn-ghost`)으로 위 공유 버튼과 같은 결.
- **라이브**: https://dpwl519-wq.github.io/sogeumdang/ — 커밋 `df80034`, Pages `built`, 내려받은 HTML md5 `dc6d421aa94f4822a69ccf4308b4acab` = 로컬 동일. `love-saju-tarot-proto/index.html`도 같은 md5로 동기화.
- **측정**(WebKit 390×844, 라이브 바이트 · 데모 전체 해금 후): `.sum-actions` display `grid`, 컬럼 `170px 170px`, gap `10px`, 폭 `350px`(카드와 같은 폭) / 두 버튼 `x 20 · 200`, `y` 동일(한 줄), 폭 동일 `170px`, 높이 `46px`, radius `14px`, 배경 `rgb(255,255,255)` vs `rgb(28,28,28)`, 글자 `12px`. **stray `<b>` 0개**, `#report` 안 `<b>` 81 = `</b>` 81, `scrollWidth 390`(가로 넘침 없음), **콘솔 에러 0 · 페이지 예외 0**(AI 엔드포인트는 막고 규칙 기반 문장으로 확인).
- **스크린샷**(WebKit 390×844): `screenshots/sogeumdang-share/live-bottom-buttons.png`(하단 버튼 좌우 배치), `live-bottom-buttons-card.png`(요약 카드 + 두 버튼).
- **크기**: `index.html` 588,222 → **589,094바이트**(+872).

## 검증 기록 (2026-12-01 — 만세력 990원 풀이 보강 + 상대방 사주·궁합)

- **요청**(예지님): 990원 만세력이 `8글자 표 + 오행 막대 + 1줄`뿐이라 상품값이 아쉽다 → ① 내 사주 성격·강점 ② 세운에서 얻는 것/조심할 점 ③ 보완 오행 팁을 넣고, ② 상대방 생년월일을 넣었을 때 만세력 안에 **상대 사주(8글자·일주·오행 분포)와 두 사람의 일주·오행 궁합**을 넣어 달라.
- **`manseBody()` 재구성** — `mbasis`(절기 근거) 아래 소제목 4단:
  - `내 사주 핵심 성격과 강점`: 기존 일간 1~2문장 + **일지 12지 문장**(`ZHI_TRAIT`) + **일간×일지 25조합 문장**(`DAY_COMBO`). 조사는 받침으로 골라 붙입니다(`josa`/`wj` 헬퍼 — `일간 기(己)는`, `일지 축(丑)은`).
  - `오행의 무게`: 기존 오행 막대 + 과다/부족 문장 그대로.
  - `2026년(2027) 세운에서 얻는 것 · 조심할 점`: 세운 간지·오행 관계(5종 `REL_WORD`) + `SY_GAIN`·`SY_WATCH` + 고민 주제별 현실 조언(`CAT_SY` 5종).
  - `보완 오행 팁`: 가장 얇은(또는 비어 있는) 오행 + `EL_TIP` 5종. 전통 용신을 단정하지 않고 "보완 오행"으로만 표현.
- **상대방 블록**(`state.partner && state.py/m/d`일 때만): `함께 본 상대방 사주`(연·월·일(+시) 기둥 미니 그리드, 일주 `신유(辛酉)` 형식, 오행 분포·최다/최박) + `나와 상대의 궁합` 3문단 — 일간 상생상극(`elRel` 5종 → `PARTNER_REL`), 일지 **육합·삼합·충·같은 지지·중립**(`zhiRel`) + 속도·소통·주의할 점. 상대 시간을 모르면 6글자로 보고 "시주는 비웠어요" 안내.
- **잠금 경계**: 상대 사주·궁합도 만세력 990원 블록 안(`.lock-only`)에 넣어 해금 전에는 블러 미리보기만 보입니다. 상품 설명(`.ls`)·미리보기 문단·CTA 문구에 "성격과 강점·세운·보완 오행(+상대방 궁합)"을 반영.
- **같이 고친 버그**: 상대 `모름` 체크 직후 `validate1()`이 호출되지 않아 다음 버튼이 잠겨 있던 문제(체크 후 다른 칸을 만져야 풀림) → 핸들러에서 `read1(); validate1();`.
- **폰트**: 문서 908자 + KS X 1001 2,350자 = **2,501자**(Gowun Dodum 2,463 · Sogeumdang Hanja 38 — 새로 들어간 `合`·`沖` 포함). `work/fontfix/build_fonts.py` 재실행, 커버 2,501/2,501.
- **크기**: `index.html` 589,094 → **607,739바이트**(+18,645, +3.2%). `love-saju-tarot-proto/index.html` 같은 바이트로 동기화.
- **라이브**: https://dpwl519-wq.github.io/sogeumdang/ — 커밋 `a042d21`, Pages `built`, 내려받은 HTML md5 `09c5b4a1c387c9b2c0eefc3ca25ed90f` = 로컬 = `love-saju-tarot-proto` 동일.
- **해금 경로 검증**(WebKit 390×844, 라이브 바이트): 실제 사용자 경로 그대로 `만세력 8글자만 보기 · 990원` → 결제 시트(`만세력 사주팔자 심층 · 990원`) → `미리보기(데모)로 먼저 열어보기` → `{"saju":true,"tarot":false,"third":false}`(990만 열림) 확인.
- **렌더·폰트**: 해금 후 `#lockSaju` 소제목 6개(성격·오행·세운·보완 오행·상대방 사주·궁합), 본문 13문단. 화면 글자 전수 **폴백 0자**, `scrollWidth 390`(가로 넘침 없음), `#report` 안 `<b>` 87 = `</b>` 87(stray 태그 없음), **페이지 예외 0 · 콘솔 에러 0**(AI는 `window.SOGEUMDANG_AI={enabled:false}`로 끄고 측정 — 이 샌드박스 WebKit은 TLS 미지원이라 https 직접 접속 대신 md5가 같은 라이브 바이트를 로컬 HTTP로 서빙).
- **상대 정보 없을 때**: 소제목 4개만(내 만세력), `상대방` 문구·궁합 없음 — 2027 신년운세로도 확인.
- **스크린샷**: `screenshots/sogeumdang-share/live-manseryeok-partner.png`(만세력 블록 전체 — 오행·세운·보완 오행·상대방 사주·궁합), `live-manseryeok-partner-cumhang.png`(궁합 부분), `live-manseryeok-pay-sheet.png`(990원 결제 시트).

## 실행

```bash
open index.html          # macOS
# 또는
python3 -m http.server   # http://localhost:8000
```
