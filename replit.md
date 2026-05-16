# Frontier-AL

A persistent globe-based strategy game on the Algorand blockchain. Players compete for control of a shared 21,000-plot world map rendered as a 3D rotating planet, mine resources, build defenses, launch attacks, and earn FRONTIER (FRNTR) tokens on Algorand TestNet.

## Run & Operate

- `pnpm --filter @workspace/frontier-al run dev` — run the full app (Express + Vite middleware, port 24161)
- `pnpm --filter @workspace/frontier-al run db:push` — push DB schema changes (dev only)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- Required env: `DATABASE_URL`, `SESSION_SECRET`, `ALGORAND_ADMIN_MNEMONIC`, `ALGORAND_ADMIN_ADDRESS`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.6
- Frontend: React 18, Vite 7, Three.js / @react-three/fiber, Framer Motion, TailwindCSS v3, shadcn/ui
- Backend: Express 5, Drizzle ORM + PostgreSQL, WebSockets (ws), express-session
- Blockchain: Algorand SDK (algosdk v3), Pera + LUTE + Defly wallets, @txnlab/use-wallet
- State: TanStack Query v5, Wouter routing
- Build: tsx (dev), esbuild (prod bundle)

## Where things live

- `artifacts/frontier-al/` — full-stack app (client + server in one package)
- `artifacts/frontier-al/client/src/` — React frontend (pages, components, hooks, contexts)
- `artifacts/frontier-al/server/` — Express API, WebSocket server, Drizzle DB, Algorand chain services
- `artifacts/frontier-al/shared/` — shared types/schemas used by both client and server
- `artifacts/frontier-al/server/db-schema.ts` — Drizzle schema (source of truth for DB)
- `artifacts/frontier-al/vite.config.ts` — Vite config (used by server middleware in dev, standalone in prod build)

## Architecture decisions

- Single Express process serves both the API and Vite-as-middleware in dev (no separate Vite dev server needed)
- WebSocket server binds to the same HTTP server on path `/ws`
- Algorand keys are optional in dev — blockchain features are disabled when `ALGORAND_ADMIN_MNEMONIC` is missing
- `PUBLIC_BASE_URL` is auto-derived from `REPLIT_DOMAINS` in dev via `assertChainConfig()`
- pnpm workspace package name: `@workspace/frontier-al`

## Product

Players log in with an Algorand wallet (Pera/LUTE/Defly), purchase parcels on a 3D globe, mine resources, build defenses, attack other players and AI factions (NEXUS-7, KRONOS, VANGUARD, SPECTRE), and earn on-chain FRONTIER (FRNTR) tokens. Every plot purchase is an Algorand ASA NFT. The current ASA ID is 755818217 on TestNet.

## User preferences

- Imported from GitHub: https://github.com/KudbeeZero/Frontier-Al.git

## Gotchas

- `nanoid`, `@radix-ui/react-visually-hidden`, and `three-stdlib` must be explicitly listed in `dependencies` (pnpm strict isolation — they aren't hoisted from transitive deps)
- DB schema lives in `server/db-schema.ts` (not in `lib/db/`) — run `pnpm --filter @workspace/frontier-al run db:push` to migrate
- The backup dir `artifacts/frontier-al-bak` must not exist — pnpm workspace glob `artifacts/*` would pick it up and break the install

## Pointers

- See `ENV_VARS.md` in the artifact dir for a full list of required/optional secrets
- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
