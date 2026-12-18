# 늘펫 차트 명령 에이전트 · 명령 규칙 설계 조사

## 1. 메일 수신 키 넣기 (1회)
1. https://web3forms.com 접속 → 이메일 칸에 `sparks_yoon@vetflux.com` 입력 → 메일로 온 **Access Key** 복사
2. `index.html` 에서 `const WEB3FORMS_KEY = '';` 의 따옴표 안에 키를 붙여 넣기

## 2. GitHub Pages에 올리기
1. 저장소를 **Public**으로 전환 (조직 무료 플랜은 비공개 저장소에 Pages를 쓸 수 없음)
2. Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save
3. 주소: https://vet-flux.github.io/neulpet-cmd-survey/ — 이후 `main`에 푸시하면 자동 반영

Vercel Hobby는 비상업 전용이라 쓰지 않습니다. `vercel.json`은 남겨만 둡니다.

## 3. 확인
배포된 주소를 열어 [제출하기] → "제출 완료"가 뜨고 `sparks_yoon@vetflux.com` 으로 메일이 오면 끝.
메일에는 병원명 · 담당자 · 연락처 · 규칙 수 · 요약 전문 · JSON(처리용)이 들어옵니다.

키를 넣지 않으면 자동 전송 대신 "복사 → 메일" 안내로 동작합니다.
