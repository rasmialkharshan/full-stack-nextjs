# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

A full-stack Next.js + TypeScript blogging application demonstrating a GraphQL-first architecture with Nexus schema generation, Prisma ORM, and Apollo Client SSR. Users can create accounts, write drafts, publish posts, and filter the feed.

## Commands

```bash
npm run dev            # Start Next.js dev server
npm run build          # Production build
npm run generate       # Regenerate Prisma client + Nexus schema (run after schema changes)
npm run generate:prisma  # Prisma client only
npm run generate:nexus   # Nexus GraphQL typegen only (uses nexus.tsconfig.json + ts-node)
npm run dev:migrate    # Run Prisma v2 experimental migrations
```

No lint or test scripts are configured.

## Architecture

**Data flow**: Browser → Apollo Client (`apollo/client.js`) → `/api` (Apollo Server Micro) → Nexus resolvers → Prisma → PostgreSQL.

**GraphQL schema** is code-first via `@nexus/schema`. Resolver definitions live in `pages/api/index.ts`, which is also the API route entry point. Running `npm run generate:nexus` executes that file with `ts-node` to emit `pages/api/nexus-typegen.ts` (auto-generated, do not edit manually).

**Two TypeScript configs**:
- `tsconfig.json` — app compilation (non-strict, ES2019 target)
- `nexus.tsconfig.json` — strict mode config used only during Nexus schema generation

**Database schema** (`prisma/schema.prisma`): two models — `User` (id, email unique, password, name, posts) and `Post` (id, title, content, published boolean, authorId → User).

**Apollo Client SSR** (`apollo/client.js`): uses `withApollo()` HOC from `@apollo/react-ssr` with `getDataFromTree` for server-side prefetching. The API URI is hardcoded to `http://localhost:3000/api`.

**Available GraphQL operations**:
- Queries: `post(postId)`, `feed` (published), `drafts` (unpublished), `filterPosts(searchString)`
- Mutations: `signupUser`, `createDraft`, `publish`, `deletePost`

## Key Workflow: Schema Changes

1. Edit `prisma/schema.prisma`
2. Run `npm run dev:migrate` to create and apply migration
3. Run `npm run generate` to regenerate Prisma client and Nexus typegen
