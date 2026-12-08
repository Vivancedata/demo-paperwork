---
name: verify
description: Boots the Vivancedata demos Next.js app and checks the index and the three demo pages (/paperwork, /missed-call, /field-photos) render.
---

## Install

```sh
npm ci
```

## Boot

```sh
npx next dev -p 3000
```

No `ANTHROPIC_API_KEY` is needed for the pages: only the paid
`POST /api/<demo>/extract` routes use it (`cp .env.example .env.local` and add
a key to exercise those).

## Check

```sh
for p in / /paperwork /missed-call /field-photos; do
  curl -s -o /dev/null -w "%{http_code} $p\n" localhost:3000$p
done                                                        # 200 for all four
curl -s localhost:3000/ | grep -o '<title>[^<]*</title>'    # <title>Demos — Vivancedata</title>
```

With `DEMO=paperwork` set, `/` shows that demo instead of the index
(`src/proxy.ts`).

For the production build, `npm run build && npm run test:e2e` starts
`next start` on 4317 itself and runs the Playwright smoke tests in `tests/e2e`.

## Stop

Ctrl-C the dev server.
