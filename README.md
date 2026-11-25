<div align="center">

# 📝 티링크 현장 홍보글 메이커

**사진과 메모만 올리면, 모든 문장에 근거 쪽수가 붙은 블로그 후기형 홍보글을 써 주는 AI**

스마트워크톤 출품작

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-pgvector-3FCF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)

</div>

---

## 💡 어떤 문제를 푸나요

현장 홍보 담당자가 네이버 블로그 후기형 글을 쓸 때 시간이 오래 걸립니다. 그리고 회사 자료에 없는 기능이나 수치가 글에 섞이기 쉽습니다.
이 서비스는 **회사 자료(PDF)에서 뽑은 "차별점 카드"**와 **현장 사진·메모**만 재료로 글을 씁니다.
그리고 **모든 문장에 출처 꼬리표(자료 몇 쪽인지)**를 붙입니다.

## ✨ 주요 기능

| 기능 | 설명 |
|---|---|
| 📄 **자료 등록·차별점 카드** | 회사소개서 PDF를 쪽 단위로 쪼개 색인하고, AI가 기능·수치를 근거 쪽수와 함께 카드로 정리 |
| 🖼️ **사진 분류 + 민감정보 가리기** | 브라우저에서 OCR(tesseract.js)로 전화번호 등을 가린 뒤에만 업로드. 원본 사진은 서버로 보내지 않음 |
| ✍️ **근거 기반 글 작성** | 기능·수치는 카드에서만, 사용 장면은 사진·메모에서만 가져와 블로그 후기형 글을 생성 |
| 🔍 **별도 AI 검증** | 글을 쓴 AI와 다른 호출이 문장별로 원문을 대조. "확인 필요"가 하나라도 남으면 승인·복사 불가 (서버에서도 차단) |
| 🛡️ **프롬프트 인젝션 방어** | 자료·메모·사진 속 글자는 데이터로만 취급하고, 숨은 지시문을 탐지해 격리 |
| 💸 **비용 상한** | 글 1건당 AI 비용 상한(기본 $1)을 두고 초과 시 호출을 막음 |

## 🧱 기술 스택

- **Web**: Next.js (App Router), React 19, TypeScript, Astryx Design System
- **DB·저장소**: Supabase (Postgres + `pgvector` + `pg_trgm` + 비공개 Storage)
- **AI**: Google Gemini (`@google/genai`), Gemini 임베딩
- **문서 처리**: `pdfjs-dist`, `pdf-lib`, `tesseract.js`
- **검증·테스트**: Zod, Vitest

## 🗂️ 폴더 구조

```
app/
├─ materials/      # 01 자료·카드 화면
├─ posts/          # 새 글 → 카드 선택 → 검토 → 완료
├─ learning/       # 학습(피드백) 화면
├─ trust/          # 신뢰도·검증 현황
└─ api/            # materials, cards, posts, sentences, eval ...
lib/
├─ ai/             # 카드 생성·분류·작성·검증·지시문 탐지 프롬프트
├─ ingest/         # PDF 쪽 분할·텍스트 추출
└─ services/       # 도메인 로직
tests/             # Vitest
0X_*.md            # 과제 정리, 기획서, 개발명세서, API 가이드
```

## 🚀 실행 방법

```bash
npm install
cp .env.example .env.local   # GEMINI_API_KEY, Supabase 키 입력
npm run dev
```

- API 없이 화면만 보려면 `.env.local`에서 `NEXT_PUBLIC_DATA_SOURCE=mock`으로 두면 됩니다.
- 실제 API를 쓰려면 `supabase/migrations`의 SQL을 Supabase에 먼저 적용합니다.
- 테스트: `npm test` / 타입 검사: `npm run typecheck`

## 📚 문서

| 문서 | 내용 |
|---|---|
| [`03_스마트워크톤_1단계_기획서.md`](./03_스마트워크톤_1단계_기획서.md) | 문제 정의, 원칙, 목표 지표 |
| [`05_개발명세서.md`](./05_개발명세서.md) | 구현 명세 (화면·DB·AI 파이프라인) |
| [`06_API_가이드_프론트용.md`](./06_API_가이드_프론트용.md) | 화면별 API, 오류 코드 |
