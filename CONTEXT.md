# Context

- Next.js App Router site with an admin CMS under `/admin`. Prisma with PostgreSQL, and Supabase for media.
- Package manager: Yarn 1 (`yarn.lock`).
- Next.js is pinned to `15.5.31`. Vercel rejects deployments that use a vulnerable Next.js version, which blocked `15.3.0`.
- Vercel production builds from the fork `pvineet44/jain-aagam`, not directly from `purebilliontech/jain-aagam`. Changes here must be synced to the fork before they deploy.
- Building needs `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`. The app also uses `DATABASE_URL`, `DIRECT_URL`, `JWT_SEC` and `PASS_SEC`.
- `next.config.ts` ignores type and lint errors during builds.

## Before moving to Next.js 16

- `next lint` and the `eslint` key in `next.config.ts` are removed.
- `src/middleware.ts` should be renamed to `proxy.ts`.
- `src/app/(public)/(home)/(sections)/Agams.tsx` hardcodes an image URL with `q=100`. Next.js 16 allows only `q=75` unless `images.qualities` is set.
