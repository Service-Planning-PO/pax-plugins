---
name: pax-scheduled-jobs
description: "PAX(sp) · 정해진 시간에 자동으로 도는 작업(예약 실행·크론·매일/매주/몇 분마다·정기 정리·자동 발송·동기화)을 Vercel 크론으로 만든다. 주소 코드·CRON_SECRET·중복 실행 표식·일정(UTC)·확인 도구 get_scheduled_jobs. 예약이 안 돌 때 진단에도 사용."
---

<!--
  SYNC: 이 파일은 내장 스킬 사본과 쌍둥이다 → (PAX repo) skills/scheduled-jobs/SKILL.md
  코어 규칙·코드는 두 사본을 동일하게 유지. 다른 것은 도구 이름(웹 manage_env·apply_supabase_schema ↔ 로컬 set_vercel_env·apply_supabase_change)과
  CRON_SECRET 만드는 방법뿐이다. Vercel 규칙(일정 식·주기·상용에서만)은 src/lib/scheduledJobsRules.ts 와 같아야 한다.
-->

# 예약 실행 — Vercel 크론

**Codex:** PAX 연결은 호스트가 자동 전달하는 현재 채팅의 `threadId`로 선택됩니다. 도구 인자에 채팅 ID를 만들거나 다른 채팅의 값을 넣지 마세요. 연결은 `connect`, 해제는 `disconnect`, 스킬 저장은 `sync_skills` 도구를 사용합니다. `session_required`면 Codex 업데이트·재시작을 안내하고 최근 연결이나 폴더 연결로 우회하지 않습니다. 로컬 파일을 바꾸기 전에는 연결한 프로젝트와 작업 폴더가 맞는지 확인하세요. Claude Code의 기존 호출 방식은 유지합니다.

"매일 아침 8시에 메일 보내기", "한 시간마다 외부 데이터 가져오기", "매주 월요일 오래된 기록 정리" 처럼 **정해진 시간에 자동으로 도는 작업**은 이 스킬대로 만든다.
메일을 보내는 예약이면 이 스킬의 틀에 pax-sso 의 "예약 발송"(pax-sso 스킬 폴더의 `references/sso-v2.md`) 보내기 코드를 넣는다.

## 방법은 하나 — Vercel 크론

`vercel.json` 의 `crons` 에 **주소와 일정**을 적으면, Vercel 이 **지금 상용 배포**에서 그 주소를 정해진 시간에 `GET` 으로 부른다.
다른 방법은 쓰지 않는다:

| 쓰지 않는 방법 | 이유 |
|---|---|
| GitHub Actions 예약(`on: schedule`) | 비밀값이 PAX 설정값 밖(GitHub 시크릿)에 생기고, 운영 주소를 파일에 적게 되며, 개발 환경 프로젝트는 `.github/workflows` 를 고칠 수 없다 |
| 데이터베이스 예약(pg_cron) | 확장·일정이 PAX 데이터베이스 도구 밖에서 만들어지고, 개발 환경 프로젝트는 [상용 배포]로 옮겨지지 않는다 |
| 외부 호출 서비스(cron-job.org 등) | 회사 밖 서비스에 비밀값을 맡기게 된다 |
| 앱 안 타이머(`setInterval`)·`node-cron` | Vercel 함수는 요청이 끝나면 멈춰 돌지 않는다 |

이미 위 방법으로 만든 예약이 있으면, 사용자가 원할 때 아래 순서대로 Vercel 크론으로 옮기고 **새 예약이 도는 것을 확인한 뒤** 옛 것을 지운다(함께 두면 같은 일을 두 번 한다 — 표식을 같이 쓰면 막힌다). 옛 주소가 `POST` 만 받으면 `GET` 으로 바꾸고(Vercel 은 `GET` 으로 부른다), 주소를 지키던 비밀값은 아래 1번의 `CRON_SECRET` 으로 바꾼다. GitHub Actions 예약은 바로 반영 프로젝트면 그 워크플로우 파일을 지워 push 하고, 개발 환경 프로젝트는 `.github/workflows` 를 고칠 수 없어 사용자가 GitHub 화면에서 지우거나 관리자에게 부탁한다. 데이터베이스 예약(pg_cron)은 PAX 도구로 멈출 수 없다 — 사용자에게 알리고 관리자가 Supabase 화면에서 멈춘다.

## 만들기 전에

1. **무엇을 언제** 하는지 정한다. 시간을 말하지 않았으면 사용자에게 묻는다.
2. **주기** — 5분보다 자주 돌게 하지 않는다. 더 자주 필요하면 이유와 함께 사용자에게 먼저 확인한다(부를 때마다 함수 사용량이 든다 — 1분마다면 한 달 43,200번).
   Vercel 무료(Hobby) 요금제는 하루 1번까지이고 정한 시각의 한 시간 안 어느 때에 돈다 — 더 자주 적으면 **배포가 실패한다**. 그러면 하루 1번으로 줄이거나 관리자에게 요금제를 묻는다.
3. **두 번 하면 안 되는 일인가** — 메일·알림·외부 전송·결제처럼 두 번 하면 안 되는 일은 아래 "표식" 을 쓴다. 정리·동기화처럼 다시 해도 결과가 같은 일은 표식 없이 **다시 해도 같게** 만든다.
4. **얼마나 걸리나** — 예약 주소도 보통 함수와 같은 시간 제한을 받는다. 많으면 한 번에 다 하지 말고 묶음으로 나눠 여러 번에 한다(어디까지 했는지 앱 DB 에 남긴다).

## 1. 비밀값 `CRON_SECRET`

Vercel 은 설정값 `CRON_SECRET` 이 있으면 `Authorization: Bearer <값>` 을 붙여 부른다. 예약 주소는 **이 값이 맞을 때만** 일한다 — 없으면 아무나 부를 수 있는 주소가 된다.

- 먼저 `list_vercel_env` 로 이미 있는지 본다. 있으면 새로 만들지 않는다(로컬에서 시험하려면 웹 [코드] 탭 `.env.local` 의 값을 로컬 `.env.development.local` 에 옮긴다).
- 없으면 **터미널에서 `openssl rand -hex 32` 로 무작위 값을 만든다**(값을 직접 지어내지 않는다 — 사용자에게 묻지도 않는다) → `set_vercel_env` `CRON_SECRET` → 로컬 `.env.development.local` 에도 같은 값. 만든 값은 채팅에 다시 출력하지 않는다(pax-secret-safety).
- 값은 **빌드할 때 굳는다** — 넣거나 바꾼 뒤에는 새로 배포해야 쓰인다(그 전엔 401).

## 2. 코드 — `lib/cron-auth.ts` · `lib/cron-runs.ts` · `app/api/cron/<이름>/route.ts`

```ts
// lib/cron-auth.ts — 예약 주소 확인. 서버 전용. 🚫 'use client' 에서 import 하지 마라
import { timingSafeEqual } from 'node:crypto'

/** null = CRON_SECRET 이 없다(열어 두지 않는다) · false = 다르다 · true = 맞다 */
export function cronAuthorized(req: Request): boolean | null {
  const secret = process.env.CRON_SECRET
  if (!secret) return null
  const got = Buffer.from(req.headers.get('authorization') ?? '')
  const want = Buffer.from(`Bearer ${secret}`)
  return got.length === want.length && timingSafeEqual(got, want)
}

/** 예약 주소 맨 앞에서 부른다 — 막을 때 돌려줄 응답, 통과면 null */
export function cronGuard(req: Request): Response | null {
  const ok = cronAuthorized(req)
  if (ok === null) return Response.json({ code: 'not_configured' }, { status: 503 })
  if (!ok) return Response.json({ code: 'unauthorized' }, { status: 401 })
  return null
}
```

### 표식 — 같은 실행을 두 번 하지 않게(두 번 하면 안 되는 일만)

Vercel 크론은 같은 실행을 **두 번 부르거나 건너뛸 수 있고**, 실패해도 다시 부르지 않으며, 앞 실행이 끝나기 전에 다음 실행이 시작될 수도 있다.
그래서 "이번 실행" 마다 **앱 DB 에 표식**을 남긴다(서버 메모리는 인스턴스마다 따로라 막지 못한다). 저장 공간(Supabase)이 연결되지 않은 앱이면 먼저 연결한다(supabase-schema 스킬).
표식 저장 공간은 `apply_supabase_change` 로 만든다(서버 전용 — 앱 키로는 읽고 쓸 수 없다. 이미 있으면 다시 만들지 않는다 — `get_supabase_schema` 로 먼저 확인):

```json
{
  "purpose": "예약 실행이 같은 일을 두 번 하지 않게 하는 표식",
  "tables": [{ "name": "cron_runs", "serverOnly": true, "columns": [
    { "name": "job", "type": "string", "nullable": false },
    { "name": "run_key", "type": "string", "nullable": false }
  ] }],
  "indexes": [{ "table": "cron_runs", "columns": ["job", "run_key"], "unique": true }]
}
```

```ts
// lib/cron-runs.ts — 예약 실행 표식. 서버 전용(service_role). 🚫 'use client'·proxy·middleware 에서 import 하지 마라
import { createClient } from '@supabase/supabase-js'

function admin() {
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL
  const key = process.env.SUPABASE_SERVICE_ROLE_KEY
  if (!url || !key) throw new Error('cron_runs: 저장 공간 설정값 없음')
  return createClient(url, key, { auth: { persistSession: false } })
}

/** 처음이면 true(이번 실행이 한다), 이미 있으면 false. 그 밖의 오류는 던진다 — "이미 함"으로 읽으면 매번 조용히 건너뛴다 */
export async function claimRun(job: string, runKey: string): Promise<boolean> {
  const { error } = await admin().from('cron_runs').insert({ job, run_key: runKey })
  if (!error) return true
  if (error.code === '23505') return false // 중복 = 이미 했다(또는 하는 중)
  throw new Error(`cron_runs 기록 실패(${error.code})`)
}

/** 확실히 하지 못했을 때만 표식을 지운다 — 다음 실행이 다시 하게 */
export async function releaseRun(job: string, runKey: string): Promise<void> {
  const { error } = await admin().from('cron_runs').delete().eq('job', job).eq('run_key', runKey)
  if (error) console.warn(`[cron] 표식 지우기 실패(${error.code}) — ${job} ${runKey} 는 다음 실행이 건너뛴다`)
}
```

`run_key` 는 **한 번의 실행을 가리키는 값**이다 — 하루 1번이면 한국 날짜(`2026-12-16`), 한 시간마다면 날짜+시(`2026-12-16T08`). 마지막으로 돈 시각은 `cron_runs` 의 `created_at`(PAX 가 자동으로 넣는 칸)으로 본다.

```ts
// app/api/cron/daily-cleanup/route.ts (예 — 이름·할 일은 앱에 맞게)
import { cronGuard } from '@/lib/cron-auth'
import { claimRun, releaseRun } from '@/lib/cron-runs'

const JOB = 'daily-cleanup'

export async function GET(req: Request) {
  const denied = cronGuard(req)
  if (denied) return denied
  const runKey = new Date(Date.now() + 9 * 3600_000).toISOString().slice(0, 10) // 한국 날짜
  let claimed: boolean
  try {
    claimed = await claimRun(JOB, runKey)
  } catch (e) {
    console.warn(`[cron] 표식 확인 실패 — 하지 않고 끝낸다: ${(e as Error).message}`)
    return Response.json({ code: 'unavailable' }, { status: 503 })
  }
  if (!claimed) return Response.json({ ok: true, skipped: 'already_ran' })
  try {
    // ← 할 일. 중간에 실패해도 다시 하면 같은 결과가 되게 만든다
    return Response.json({ ok: true })
  } catch (e) {
    // 확실히 아무것도 못 했을 때만 표식을 지워 다음 실행이 다시 하게 한다.
    // 일부라도 했으면(메일 일부 발송 등) 지우지 말고, 일을 묶음으로 나눠 묶음마다 표식을 남긴다(sso-v2.md "예약 발송" 예)
    await releaseRun(JOB, runKey)
    console.warn(`[cron] ${JOB} 실패 — ${(e as Error).message}`)
    return Response.json({ code: 'failed' }, { status: 500 })
  }
}
```

- 다시 해도 결과가 같은 일(정리·동기화)이면 표식 없이 `cronGuard` 만 둔다.
- 자주 도는 일(한 시간 이하)에 표식을 쓰면 줄이 쌓인다 — 같은 작업 끝에서 30일 넘은 그 작업의 표식을 지운다.
- 받는 사람·대상은 **앱이 정한다**(앱 DB 의 목록). 요청 쿼리로 대상을 받지 않는다.

## 3. `vercel.json` 에 일정 적기

```json
{
  "crons": [
    { "path": "/api/cron/daily-cleanup", "schedule": "0 23 * * *" },
    { "path": "/api/cron/daily-cleanup", "schedule": "0 1 * * *" }
  ]
}
```

- 이미 `vercel.json` 이 있으면 **`crons` 만 더한다**(다른 칸은 건드리지 않는다). 없으면 위 내용으로 만든다.
- **일정은 UTC 다 — 한국 시간에서 9시간을 뺀다.** 자정을 넘기면 **요일·날짜도 하루 당겨진다.**

  | 한국 시간 | `schedule` |
  |---|---|
  | 매일 08:00 | `0 23 * * *`(전날 23시 UTC) |
  | 매일 09:00 | `0 0 * * *` |
  | 매일 18:00 | `0 9 * * *` |
  | 평일 09:00 | `0 0 * * 1-5` |
  | 매주 월요일 08:00 | `0 23 * * 0`(UTC 일요일) |
  | 매월 1일 09:00 | `0 0 1 * *` |
  | 한 시간마다 | `0 * * * *` |
  | 10분마다 | `*/10 * * * *` |

- 칸은 5개(분 시 일 월 요일, 요일은 0=일요일 … 6=토요일)다. `MON`·`JAN` 같은 이름은 쓸 수 없고, **일과 요일을 함께 정할 수 없다**(하나는 `*`).
- 두 번째 줄은 **놓친 실행 다시 하기**다(Vercel 은 실행을 건너뛸 수 있다) — 첫 실행이 했으면 표식이 있어 건너뛴다. 표식을 쓰는 하루 1번 일에만 둔다.
- 한 프로젝트에 일정은 100개까지.

## 4. 막히는 곳

- 앱에 로그인 가드(Next 16 의 `proxy.ts`, 이전 `middleware.ts`)가 있으면 **`/api/cron/` 을 가드에서 뺀다** — Vercel 크론은 다른 주소로 넘어가면 따라가지 않아서, 가드가 로그인 화면으로 보내면 실행이 그냥 끝난다(이 주소는 `CRON_SECRET` 이 지킨다).
- `next.config` 의 `trailingSlash: true` 도 같은 이유로 예약 주소를 막는다(308).
- `vercel.ts` 같은 코드 설정 파일이 있으면 `vercel.json` 의 `crons` 가 쓰이지 않을 수 있다 — 사용자에게 알린다.

## 5. 배포하고 확인하기

- 예약 실행은 **상용 배포에서만** 돈다 — 미리보기·로컬·개발 주소에서는 돌지 않는다.
  - 바로 반영 프로젝트(`get_project_manifest` 의 `workingBranch: develop`): develop 에 push 하고 검사를 통과해 상용에 나가면 돌기 시작한다.
  - **승인형 배포판 프로젝트**(`workingBranch: work` 인데 매니페스트에 `releaseFlow` 가 없음 · `get_scheduled_jobs` 의 `releaseFlow: approval_before_release`): work 에 push 하면 검사를 거치고, **관리자가 승인하면** 상용에 나가 그때부터 돌기 시작한다. `vercel.json` 은 `crons` 만 고친다(나머지는 PAX 가 관리).
  - **개발 환경 프로젝트**(`releaseFlow: review_before_release`): `vercel.json` 은 **`crons` 만** 고칠 수 있다(저장소의 AGENTS.md 가 예전 문장이라 "vercel.json 을 고치지 마세요" 라고 해도 `crons` 는 된다 — 2026-12 바뀜 · 나머지·`vercel.ts`·`.github/workflows` 는 PAX 가 관리 — 바꾸면 검사가 막는다). work 에 push 하면 개발 주소에는 올라가지만 거기서는 돌지 않고, 사용자가 PAX 작업 화면의 **[상용 배포]** 를 눌러야 돌기 시작한다. 상용 설정값(`CRON_SECRET` 등)을 바꾸면 PAX 가 상용에 올릴 버전을 1~2분 안에 다시 만든다 — 그 뒤 [상용 배포].
- push 하기 전에는 사용자에게 지금 배포할지 묻는다(pax-local-setup 배포 규칙). 코드를 push 하면 `CRON_SECRET` 도 그 배포에 함께 적용된다. `CRON_SECRET` 만 넣고 코드를 바꾸지 않았을 때만 `request_vercel_deploy` 로 다시 배포한다.
- 상용에 나간 뒤 **`get_scheduled_jobs`** 로 확인한다 — Vercel 에 실제로 등록된 일정·한국 시간·다음 실행·코드 파일·`CRON_SECRET`·가드를 본다. `problems` 가 있으면 쉬운 말로 사용자에게 전하고 고친다.
- 로컬 시험: 개발 서버를 띄우고 `curl -H "Authorization: Bearer $(grep '^CRON_SECRET=' .env.development.local | cut -d= -f2-)" http://localhost:3000/api/cron/<이름>` 처럼 값이 화면에 찍히지 않게 부른다. 로컬도 같은 데이터베이스를 쓰면 실제 일(메일 등)이 일어나니 대상을 사용자 본인으로 둔다. 같은 날 다시 시험하려면 `cron_runs` 의 그 줄을 지운다.

## 예약이 안 돌아요

먼저 `get_scheduled_jobs` 를 부른다. 흔한 원인:

| 증상·도구 결과 | 원인 | 할 일 |
|---|---|---|
| `production: 'none'` · `notYetLive` | 아직 상용에 나가지 않았다 | push 뒤 검사 통과(개발 환경은 [상용 배포]) |
| `disabled: true` | Vercel 프로젝트 설정에서 예약 실행이 꺼져 있다 | 관리자가 Vercel 화면에서 켠다(PAX 로는 못 켠다) |
| `cronSecret: 'missing'` | `CRON_SECRET` 이 없어 주소가 503 | 1번대로 만들고 다시 배포 |
| `cronSecret: 'changed_after_build'` | 지금 상용 버전을 만든 뒤에 값을 바꿨다(그 전 값으로 굳어 401) | 다시 배포(개발 환경은 [상용 배포]) |
| `routeFile: null` | 일정 주소와 코드 파일 경로가 다르다(404) | 주소나 파일 위치를 맞춘다 |
| `trailingSlash: true` · `loginGuard` | 주소가 다른 곳으로 넘어간다 | 4번대로 |
| 한국 시간이 9시간 어긋남 | 일정을 한국 시간 그대로 적었다 | 3번 표대로 UTC 로 |
| 실행은 되는데 일을 안 함 | 표식이 남아 건너뜀(로그 `[cron] 표식 지우기 실패`) | `cron_runs` 의 그 줄을 지운다 |

실행 기록(언제 돌았고 무슨 응답이었는지)은 PAX 에서 볼 수 없다 — `cron_runs.created_at` 으로 마지막 실행을 보거나, 관리자가 Vercel 화면의 로그를 본다.
