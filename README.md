# LAYERED | Fashion Diary

**A personal wardrobe, style journal, and outfit recommendation web app.**

패션에 대한 관심을 실제 소프트웨어로 구현한 프로젝트입니다. 내 옷을 정리하고 착용 기록을 남기며, 보유 아이템을 바탕으로 코디를 추천받을 수 있습니다.

## Project overview

- **Wardrobe:** 의류 등록, 카테고리 관리, 착용 빈도 및 최근 착용 기록
- **Style diary:** OOTD 사진, 코디 기록, 캘린더 기반 아카이브
- **Outfit recommendation:** 날씨·착용 빈도·색상 조화 기반 추천 및 OpenAI API 기반 추천
- **Data & auth:** Supabase 인증, 데이터베이스, 이미지 스토리지 연동
- Next.js 14 · TypeScript · Supabase · OpenAI API · Zod

**Architecture:** Next.js App Router → API routes → Supabase (Auth / Database / Storage)

추천 모듈은 점수 계산, 색상 조화, 후보 선택, AI 응답 검증을 분리합니다. 기존 Flask 런타임에서 Next.js 기반으로 전환한 프로젝트입니다.

---

# LAYERED (Next.js)

This project now runs on Next.js 14 + TypeScript + Supabase.
Flask is no longer used for runtime or deployment.

## Local Development

1. Install dependencies.

```bash
npm install
```

2. Configure `.env` in the project root.

3. Run the app.

```bash
npm run dev
```

4. Open `http://localhost:3000`.

## Required Environment Variables

Public (used by browser + server):

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Server-only:

- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_BUCKET` (default: `uploads`)
- `APP_BASE_URL` (for auth redirect URLs)
- `AUTH_DISABLE_EMAIL_CONFIRM` (optional)
- `WEATHER_API_KEY` or `KMA_API_KEY`

Optional:

- `DATABASE_URL` (only if direct SQL is needed outside Supabase APIs)

## Vercel Deployment

1. Import this repository in Vercel.
2. Set all required environment variables in Project Settings.
3. Deploy. No Python runtime is required.

## Notes

- Legacy Flask source files may still exist in the repository for reference.
- Active runtime code is in `app/`, `components/`, `lib/`, and `actions/`.
