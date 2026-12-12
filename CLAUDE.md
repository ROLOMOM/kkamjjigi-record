# CLAUDE.md — 갓효율 기록 (CLIP)

이 파일은 Claude가 이 앱 작업을 시작할 때 맨 먼저 읽는 설명서다. 짧게 유지한다(200줄 이내).

## 1. 이 앱은 무엇인가
- 개인 기록앱. 유튜브·쇼츠·인스타 릴스·카드뉴스·캡처를 **Claude가 읽고 요약 카드로 만들어** 주제별 나무 구조로 모은다.
- 설치 이름 "갓효율 기록", 아이콘 글자 "갓효율 / CLIP". 짝 앱은 "갓효율 메모"(`ROLOMOM/kkamjjigi-memo`).
- 주인: 희영(갓효율 희영). 사용자는 비개발자이므로 설명은 한국어로 쉽게 한다.
- 메모 앱과 다른 점: 데이터가 기기가 아니라 **Claude 아티팩트 저장소**에 있고, 카드는 주로 Claude가 채팅에서 써 넣는다.

## 2. 기준 파일 (가장 중요)
- **앱 본체 = Claude 아티팩트** `cb3915ec-5ade-46b6-9af9-7d3bac94e6a4` (claude.ai/artifact/S6W3g3QfEXtudSTb1RpQEX).
  코드는 `index.html` 한 파일(CSS + HTML + JS). 데이터는 아티팩트 DB, 사진은 아티팩트 자산(asset).
- **GitHub `ROLOMOM/kkamjjigi-record`는 폰 설치용 바로가기(런처)뿐이다.** 데이터·앱 코드는 여기 없다.
```
index.html     ← 런처: 설치 버튼 + "기록장 바로 열기". 설치된 앱(standalone)이거나 ?open=1일 때만 아티팩트로 이동
manifest.json  ← 이름 "갓효율 기록", start_url "./?open=1", 아이콘 목록. index.html에서 manifest.json?v=N 으로 부른다
sw.js          ← 최소 서비스워커(캐시 안 함)
clip5-192.png, clip5-512.png, clip5-apple.png(180px), clip6-512-maskable.png
               ← 현재 아이콘. clip-·clip2-·clip3-·clip4-·icon-*.png는 예전 파일(지우지 말 것)
CLAUDE.md      ← 이 파일
```
- 작업 전 반드시 **아티팩트의 현재 버전**을 확인한다(get_artifact / read_artifact). 내 작업 폴더의 예전 사본으로 덮어쓰지 않는다.
  GitHub 런처를 고칠 때도 먼저 최신본과 최근 커밋을 본다.

## 3. 작업 순서 (매번 이 순서)
1. 아티팩트 최신 `index.html`을 받아 백업 → 고친다(큰 변경은 Python으로 "정확히 1곳만" 치환, 못 찾으면 멈춘다).
2. 문법 검사: `<script>` 내용을 뽑아 `node --check`.
3. 새 기능이 새 권한(DB 경로·자산·다운로드 등)을 쓰면 먼저 `declare_capabilities`.
4. `publish_files`(patch)로 배포. base_version = 방금 확인한 현재 버전.
5. GitHub 런처 업로드는 **사용자가 "올려줘/반영해/ㄱㄱ"라고 했을 때만.** Chrome의 Upload files로 올리고
   약 60초 뒤 `rolomom.github.io/kkamjjigi-record/manifest.json`에서 반영을 확인한다.

### 아이콘을 바꿀 때
- 같은 파일 이름이면 폰이 아이콘을 갱신하지 않는다 → **새 파일 이름**(예: `clip7-…png`)으로 올리고
  `manifest.json`, 런처 `index.html`(icon·apple-touch-icon·`manifest.json?v=N`), 아티팩트 `index.html`(icon 링크) 세 곳을 함께 바꾼다.
- 메모 앱 원본 아이콘(1440×1440 계열 512px PNG)을 바탕으로 글자만 CLIP으로 바꿔 만든다. 모눈 배경·민트 원·남색 글자.
- 폰 홈 화면용(maskable)은 원본을 **0.79배**로 줄여 가운데 놓고 바깥을 같은 모눈으로 채운다
  (512 → 648 캔버스에 68px 여백 후 512로 축소). 메모 앱 `memo2-512-maskable.png`도 같은 비율이다.
- 사용자가 폰 캡처를 주면 두 아이콘의 원 지름 ÷ 아이콘 폭을 재서 맞춘다(목표 약 0.90).

## 4. 데이터 (아티팩트 DB)
- `settings/cats` → `{list:[{k:큰가지, c:색, subs:[세부가지]}]}`
  큰 가지: 육아 · 재테크 · 영어공부 · 업무 · 생활 · AI 활용. 저장 전 먼저 읽고 있는 가지를 쓴다. 쓸 때 ifVersion 필수.
- `settings/reports` → `{list:[{id, title, cat, updated, cardCount, intro, sections:[{h, body, refs:[카드id]}]}]}` (📑 보고서 메뉴)
  body 문법: `- ` 목록 · `### ` 소제목 · `! ` 주의 박스 · `> ` 팁 박스 · `**굵게**`
- `records/<id>` → 카드: `cat, sub, title, summary, actions[], sourceType(youtube|shorts|instagram|cardnews|capture|web|text),
  sourceUrl(https만), sourceTitle, links[{t,u}], images[asset id], tags[], date, createdAt, fav, done, doneAt, needsMore`
- 정리 대기 = `needsMore:true`(앱에서 링크·캡처만 넣고 저장한 것). `db_query where {needsMore:true}`로 찾고,
  다 채운 뒤 **다시 조회해서 0개인지 확인**한다(작업 중에 새 링크가 계속 들어온다).
- 사진: `upload_asset` → 받은 id를 `images`에. /tmp의 캡처는 작업 폴더로 복사한 뒤 올린다.
- 보고서 추가 필드: `pinned`(📌 고정, 사용자가 누름) · `editedAt`(사용자가 앱에서 직접 고친 날).
  **editedAt이 있는 보고서를 업데이트할 때는 사용자가 고친 제목·문장을 살리고 새 카드 내용만 더한다.** pinned는 그대로 둔다.
- 보고서 만들기 대기 = reports 목록 안의 `pending:true` 항목(앱에서 카드를 골라 "보고서 만들기"로 저장한 것).
  필드: `id, title, titleAuto(true면 제목을 Claude가 짓는다), cat, prompt(사용자가 적은 작성 지시), cardIds[], cardCount, requestedAt`.
  "보고서 대기 만들어줘" → `db_get settings/reports` → pending 항목마다 cardIds 카드를 읽고 보고서를 써서
  **같은 id 자리에** 넣는다: pending·titleAuto 지우고 intro·sections(refs=근거 카드id)·cardCount·updated(오늘) 채움. prompt는 남겨 둔다.
  **prompt는 그 보고서의 작성 지시다** — 대상·구성·말투·강조점·마무리 방식을 그대로 따른다. 단 카드에 없는 사실은 지어내지 않고
  §6 규칙(광고 문구 제외·⚠ 메모)은 지킨다. 보고서 문법(`- ` `### ` `! ` `> ` `**`)으로 안 되는 요청(표 등)은 목록으로 대신하고 끝에 짧게 알린다.
  쓸 때 ifVersion 필수, 끝나면 **다시 조회해서 pending 0개인지 확인**한다.

## 5. 주요 기능 (바꿀 때 서로 영향 확인)
- 서랍(분류 나무): 제목 옆 **긴 네이비 바**를 누르면 열린다. 전체 · ⏳ 정리 대기 · 📑 보고서 · 가지들 · 분류 설정(톱니).
  가지를 길게 누르면 이름 바꾸기. 위쪽 탭 줄에도 전체 · ★ 즐겨찾기 · 📑 보고서 · 가지.
- 카드: 오른쪽 위 작은 노란 별(즐겨찾기) + 그 옆 ✓ 확인 버튼. 본문을 누르면 접힌다.
  도구: 복사(서식 포함) · 캡처(html2canvas, 카드만 PNG) · 수정 · 옮기기 · 삭제(두 번 눌러야 삭제).
- 보기: 목록 / 나무 지도(확대·축소·이미지로 저장). 즐겨찾기만 보기(머리말 별).
- 새 메모(+): 링크·캡처 올리기·Typeless 음성 입력 → "AI로 정리" 또는 "정리 대기로 저장".
- 📑 보고서 목록: ⏳ 만들기 대기 → 📌 고정 → 최신순(editedAt·updated). 분류 칩 · 목차(섹션 제목 3개) · 위 검색창으로 본문까지 검색.
- 📑 보고서 본문: 근거 카드 펼치기·접기(그 자리에서 요약, '카드로 가기') · 근거 펼치기/접기 · 수정(제목·소개·섹션) · 복사.
- 보고서 만들기: 목록 위 "보고서 만들기" → 카드 고르기(가지를 옮겨도 유지) → 제목·Claude에게 줄 지시(prompt, 버튼으로 자주 쓰는 지시 추가) → pending 요청 저장. 대기 화면에서 요청 취소 가능.
- 디자인: **항상 흰 배경(다크 모드 없음)**, 다크 네이비 글씨, 청록 포인트, 보고서는 보라 포인트.

## 6. 카드 쓰는 법 (Claude가 채울 때)
- summary: 첫 줄 1~2문장 개요 → `- ` 핵심 목록. 3줄로 자르지 말고 충분히. 필요할 때만 끝에 `✔/⚠ Claude 메모`.
- actions: 실천 포인트 2~4개. 사용자 상황에 맞을 때만 맞춘다.
- **광고 문구는 모두 뺀다**("댓글 남기면 DM", 프로필 링크·팔로우 유도, 홍보용 마지막 장).
- 협찬·광고(#광고, #○○partner)는 ⚠ 메모로 표시하고, 수익 주장은 "확인되지 않은 주장"이라고 적는다. 수치는 "게시글 기준".
- 저작권·플랫폼 정책·회사 보안 위험은 ⚠ 메모로 짧게 짚는다. 같은 내용 카드가 있으면 그 카드를 가리킨다.
- 캡처 한 장에 게시물이 둘이면 카드를 둘로 나눈다.

## 7. 출처 읽는 법
- 브라우저: Claude 앱 내장 브라우저(tabId `seed`)가 기본, 안 되면 Claude in Chrome.
  PC가 꺼져 있으면 읽을 수 없다 → 솔직히 알리고 캡처를 부탁한다.
- 인스타 본문: `meta[property="og:description"]`. 로그인 팝업: `svg[aria-label="닫기"]` 클릭.
- 영상(릴스·쇼츠): 말소리는 못 읽는다 → 장면을 직접 뜬다.
  `video.muted=true; pause(); style.objectFit='contain'`(안 하면 양옆 잘림) → 길이의 5·20·35·50·65·80·95% 지점
  `currentTime` + `seeked` 대기 → `zoom` 캡처(내장 브라우저 영상 영역 [131,71,395,540]). 핵심 장면 2~5장을 넣고 "말소리 미반영".
- 여러 장 게시물: **모든 장을 한 장씩** 캡처(`button[aria-label="다음"]` 반복). 홍보용 장만 뺀다.
- 유튜브 쇼츠 설명란: 페이지 HTML의 `"shortDescription"`. 영상 영역은 `#shorts-player` 기준.

## 8. 절대 지킬 것
- 아이(미성년자) 얼굴이 알아볼 수 있게 나오면 **흐리게 처리한 뒤** 넣는다.
- 실존 유명인 사진 장면, 다른 책 표지·작품 그 자체는 넣지 않는다.
- 비밀번호·인증 코드는 Claude가 입력하지 않는다. GitHub 로그인도 사용자가 직접.
- **이 저장소는 공개다.** 코드·문서·커밋 메시지에 사용자 개인정보(가족·직장·계좌 등)를 넣지 않는다.

## 9. 사용자 소통 규칙
- 항상 한국어로, 쉽고 짧게. 바꾼 점은 "무엇이 어떻게 달라졌는지" 위주로.
- 답변 끝에 "💡 더 적합한 질문 제안"을 하나 붙인다.
- 큰 화면 변경은 먼저 미리보기를 보여 주고 "이대로 할까요?"라고 묻는다. "ㄱㄱ"는 진행해도 된다는 뜻이다.

## 10. 자주 하는 실수
- 아이콘 크기를 짐작으로 맞춤 → 폰은 maskable 아이콘을 확대해 가장자리를 자른다. 캡처를 재서 맞춘다.
- 아이콘을 같은 파일 이름으로만 바꿈 → 폰 아이콘이 안 바뀐다.
- 런처가 바로 아티팩트로 넘어가게 함 → 설치할 때 claude.ai가 설치돼 버린다(설치 모드일 때만 이동).
- 영상 objectFit을 안 바꾸고 캡처 → 자막 양옆이 잘린다.
- 정리 대기를 한 번만 조회 → 작업 중 새로 들어온 카드를 놓친다.
- 캐러셀에서 첫 장만 캡처 → 사용자는 낱장 전부를 원한다.
