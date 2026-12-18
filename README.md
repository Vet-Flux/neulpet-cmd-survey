# 늘펫 차트 명령 에이전트 · 명령 규칙 설계 조사 — Vercel 배포

## 1. 메일 수신 키 넣기 (1회)
1. https://web3forms.com 접속 → 이메일 칸에 `sparks_yoon@vetflux.com` 입력 → 메일로 온 **Access Key** 복사
2. `index.html` 에서 `const WEB3FORMS_KEY = '';` 의 따옴표 안에 키를 붙여 넣기

## 2. Vercel에 올리기 (둘 중 하나)
- **CLI**: 이 폴더에서 `npx vercel --prod` (처음이면 로그인 → 질문은 모두 Enter)
- **GitHub**: 이 폴더를 저장소에 올리고 vercel.com → Add New → Project → 저장소 선택 → Deploy

## 3. 확인
배포된 주소를 열어 [제출하기] → "제출 완료"가 뜨고 `sparks_yoon@vetflux.com` 으로 메일이 오면 끝.
메일에는 병원명 · 담당자 · 연락처 · 규칙 수 · 요약 전문 · JSON(처리용)이 들어옵니다.

키를 넣지 않으면 자동 전송 대신 "복사 → 메일" 안내로 동작합니다.
