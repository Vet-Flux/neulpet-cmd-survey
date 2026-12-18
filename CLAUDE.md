# neulpet-cmd-survey — 작업 안내 (Claude Code용)

늘펫 **차트 명령 에이전트**의 "명령 규칙 설계 조사" 페이지. 외부 동물병원이 명령 규칙(키워드 → 결과)을 직접 설계해 제출하면,
그 데이터로 우리가 에이전트를 개발한다. 정적 HTML 1장짜리 사이트이며 GitHub Pages로 배포한다.

## 현재 상태 (2026-12-18)
- `index.html` v2.2 완성. 로컬/헤드리스 렌더 검증 완료(JS 오류 0).
- GitHub `Vet-Flux/neulpet-cmd-survey` `main`에 푸시됨.
- 호스팅 결정: **GitHub Pages**(무료·상업 용도 허용). Vercel은 Hobby가 비상업 전용이라 보류 — `vercel.json`은 남겨두되 쓰지 않음.
  Vercel 팀 `survey_web`에 Import 시도 흔적이 있을 수 있음(미완료). 발급한 Vercel 토큰은 삭제 대상.
- `WEB3FORMS_KEY` 설정됨 → 제출 시 Web3Forms로 자동 메일 전송(실패하면 "복사 → 메일" 안내). 저장소 Public, GitHub Pages 배포 중.

## 남은 할 일
1. 저장소 **Public** 전환(조직 무료 플랜은 비공개 저장소에 Pages 불가; 비밀 없음) → Settings → Pages → Deploy from a branch → `main` / `/ (root)`.
   주소: `https://vet-flux.github.io/neulpet-cmd-survey/` — 열어서 3화면(목록·편집·제출) 확인.
2. web3forms.com에서 `sparks_yoon@vetflux.com`으로 폼 생성 → Access Key를 `index.html`의 `const WEB3FORMS_KEY = ''`에 넣고 커밋·푸시 (Pages 자동 반영).
3. 배포 주소에서 규칙 1~2개 입력 → [제출] → [보내기] → `sparks_yoon@vetflux.com`에 메일 도착 확인.
4. 병원에 보낼 안내 문구(주소 + "규칙 3개 이상 적어주세요" 정도) 작성.

## 파일
- `index.html` — 페이지 전체(마크업·CSS·JS 단일 파일). 외부 의존성 없음.
- `vercel.json` — `{ "cleanUrls": true }`
- `README.md` — 배포 절차(사람용)

## 페이지 구조 (바꾸지 말아야 할 결정)
- 늘펫N 콘솔 UI 그대로: 상단바 56px(브랜드 + [제출하기]) · LNB 216px(명령 규칙 · 제출) · 본문.
  브랜드 색 `--brand-800 #5b4dd8` `--brand-500 #7c6cf5` `--brand-100 #ede8ff`, Pretendard.
- **클릭해도 동작이 없는 UI는 두지 않는다** (안내만 나오는 버튼·탭 금지). 조사 페이지이므로 단순하게.
- 규칙 = ① 키워드(=규칙 이름, 병원 내 유일, 중복 검사) ② 결과(세그먼트 **행동 | 서식 작성** 순서, 새 규칙 기본값은 행동 — "정보 조회"는 삭제됨, 조회성 요청도 행동으로 적음)
  ③ 차트에 기록이 없을 때(`mark` "빈칸은 [없음]으로 채우고, 알려주기" = 기본값 / `ask` "빈칸이 있으면, 중단하고, 다시 묻기") ④ 메모.
- 서식 12종은 `TEMPLATES` 데이터로만 두고 규칙 편집의 서식 선택에서만 쓴다(별도 "서식 목록" 화면·메뉴는 삭제됨).
- 서식 작성은 12종 고정 목록(인덱스 0~11): 수술의뢰서 · 마취기록지 · 수술동의서 · 보호자 안내문 · 차트 SOAP 작성 · 조직검사의뢰서 ·
  내시경검사 의뢰서 · 장조직 검사 의뢰서 · 혈액투석모니터링 차트 · 수혈 모니터링 차트 · 줄기세포 치료 환자 모니터링 · 중환자 응급처치표.
- 행동은 자유 텍스트. 예시 콜아웃: "SOAP 차트 작성", "최근 3번 마취 기록 보여주기".
- 유사어·동의어·명령 변수·확인·전달·권한 설정은 **입력받지 않는다** (에이전트가 내부 판단, 분류·전달은 다른 에이전트 담당).
- 병원 정보(병원명 · 담당자 · 연락처 · 사용 차트 · 추가로 전할 말)는 **제출 화면에서만** 입력.
- 작성 중 내용은 `localStorage` 키 `neulpet_cmd_survey_v3`에 임시 저장.
- 편집 화면을 떠날 때 아무것도 적지 않은 규칙은 자동으로 버린다(`isBlank`). 내용이 있는 규칙 삭제는 확인을 거친다.
- 760px 이하에서는 LNB가 상단 가로 탭으로 바뀐다(숨기지 않음 — 숨기면 제출 화면에서 돌아올 길이 없다).

## 제출 데이터
`buildText()`가 만든 본문 = 사람이 읽는 요약 + `--- 데이터 (늘펫 처리용) ---` 아래 JSON(v3):
```json
{"v":3,"hospital":{"hName":"","hPerson":"","hContact":"","hChart":"","hNote":""},
 "rules":[{"keyword":"수술의뢰","type":"write","template":1,"text":null,"empty":"ask","memo":""},
          {"keyword":"SOAP 정리","type":"act","template":null,"text":"오늘 진료 내용을 SOAP 형식으로 차트에 작성","empty":"mark","memo":""}],
 "note":"","at":"ISO 시각"}
```
- `type`: `write` | `act`. `template`은 12종 목록의 **1-based 번호**(내부 상태는 0-based 인덱스, 출력 시 +1).
- 전송: `sendForm()` → Web3Forms(`WEB3FORMS_KEY`) → 없으면 `FORM_ENDPOINT`(Formspree) → 둘 다 없으면 복사→메일 안내.
  메일 제목 `[늘펫 명령 규칙] {병원명}`, 필드 hospital · person · contact · chart · rule_count · summary · data.

## 관련 기획 문서 (claude.ai 프로젝트 "늘펫N 기획자")
- `doc_chart_cmd_agent_plan_v1.5.md` 기획서 · `pro_chart_cmd_agent_v1.5.html` 설정 화면 디자인 · `doc_chart_cmd_agent_policy_v1.5.html` 정책서
- `survey_chart_cmd_rules_v2.2.html` = 이 저장소의 `index.html`과 동일본

## 검증 방법
`python3 -m http.server`로 띄우거나 `file://…/index.html`을 열어 콘솔 오류 0 확인, 편집/목록/행동/제출 4화면 스크린샷.
`state.rules`에 샘플을 넣고 `buildText()`를 호출하면 제출 본문을 바로 볼 수 있다.
