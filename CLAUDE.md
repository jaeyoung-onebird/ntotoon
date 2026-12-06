# CLAUDE.md — 엔투툰 v1 (ntotoon, 1세대)

텍스트(웹소설·아이디어)를 넣으면 AI가 장면을 분석하고 컷 이미지를 생성해 말풍선을 얹은 웹툰으로 조립하는 Next.js 앱의 **1세대 저장소**다. 현재 ntotoon.com 운영과 신규 개발은 후속 저장소 `ntotoon2` 에서 한다 — 새 기능 요청이면 어느 저장소 작업인지 먼저 확인한다. `README.md` 는 create-next-app 기본 문서라 참고할 내용이 없다. 배포 문서는 `deploy/README.md`.

> 이 저장소는 **공개(public)** 저장소다. 키·서버 비밀번호·`.env` 값을 커밋하지 않는다.

## 명령어

```bash
docker compose up -d     # 로컬 PostgreSQL(5434) + Redis(6380)
cp .env.example .env     # DATABASE_URL, REDIS_URL, NEXTAUTH_*, ANTHROPIC_API_KEY, GOOGLE_API_KEY, AWS_*, S3_BUCKET_NAME, TOSS 키
npm install              # postinstall 이 scripts/download-fonts.ts 로 말풍선 글꼴을 받는다
npx prisma migrate dev
npm run dev              # Next(3002) + 파이프라인 워커를 함께 실행 (concurrently)
npm run dev:next         # Next 만
npm run worker           # BullMQ 워커만
npm run lint             # eslint
npm run build
npx tsx scripts/qa.ts [project-id] [--improve]   # 생성 결과 자동 평가(·개선 루프)
```

자동 테스트는 없다. 변경 후 `npm run lint` 와 `npm run build` 로 확인한다.

## 스택

Next.js 16 App Router + React 19 + TypeScript / Tailwind 4 / Prisma 6 + PostgreSQL / NextAuth v4 / BullMQ + Redis(생성 작업 큐) / Anthropic SDK(장면 분석) + Google GenAI·OpenAI(이미지) / AWS S3 / 토스페이먼츠 / canvas(말풍선·조립)

## 구조 — 생성 파이프라인

```
API /api/projects/[id]/generate → src/lib/queue/pipeline-queue.ts (BullMQ 작업 등록)
  → src/lib/queue/pipeline-worker.ts (별도 프로세스)
  → src/lib/pipeline/orchestrator.ts
      ai/text-analyzer.ts   텍스트 → 장면·컷·대사 분석 (Claude)
      ai/prompt-builder.ts, style-references.ts   이미지 프롬프트·스타일 참조
      ai/image-generator.ts 컷 이미지 생성
      image/speech-bubbles.ts, bubble-placer.ts, crop-face.ts   말풍선 배치
      image/webtoon-assembler.ts   세로 스크롤 웹툰 조립 → S3
  → /api/stream/[jobId] 로 진행 상황 스트리밍
src/lib/qa/         생성 결과 평가·자동 개선 (scripts/qa.ts 에서 사용)
src/lib/credits.ts  크레딧 차감·로그      src/lib/config.ts  모델·설정 값
src/app/            create, projects/[id]/episodes/[num], authors, credits, payments, admin, settings …
prisma/schema.prisma  User, Project, Episode, Panel, Dialogue, Character, Job, CreditLog, Payment, QaResult …
```

- 웹 프로세스와 워커는 분리돼 있다. 생성 로직을 API 라우트 안에서 동기로 돌리지 말고 큐를 거친다.
- 모델 이름 등 설정은 `src/lib/config.ts` 한 곳에서 바꾼다.

## 배포

`.github/workflows/deploy.yml` — **`main` 에 push 하면** Lightsail 서버(Secrets `LIGHTSAIL_HOST`)의 `/home/ubuntu/ntotoon` 에서 git pull → npm install → `prisma migrate deploy` → build → `pm2 reload ntotoon`·`ntotoon-worker` 를 실행한다. 같은 서버에서 ntotoon2·golprivate-manage 등이 돌 수 있으니 main 에 올리기 전에 이 배포가 여전히 필요한지 확인한다. PM2 설정은 `deploy/ecosystem.config.js`, nginx 는 `deploy/nginx.conf`.
