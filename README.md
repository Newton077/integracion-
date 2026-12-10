# WavyNode Integration Template

A reference integration for [WavyNode](https://wavynode.com): register customer wallets,
serve user data to WavyNode, and receive HMAC-signed compliance webhooks.

Use it as a starting point to connect your platform to WavyNode's blockchain compliance
monitoring — transaction screening, regulatory alerts, and violation notifications.

## What it includes

- `GET /users/{userId}` — user profile endpoint consumed by WavyNode.
- `POST /webhook` — receives transaction and regulatory-violation notifications.
- `GET /health` and `GET /` — health check and service index.
- HMAC-SHA256 request verification with timestamp and 5-minute replay protection.
- Wallet registration scripts and integration tests.
- Dockerfile and Nitro/Bun setup.

## Stack

- TypeScript + [Nitro](https://nitro.build)
- [Bun](https://bun.sh)
- `@wavynode/utils`
- Docker

## Quick start

### 1. Configure environment

```bash
cp .env.template .env
```

```env
SECRET="your-wavynode-secret"
WAVYNODE_API_KEY="your-api-key"
WAVYNODE_PROJECT_ID="your-project-id"
```

### 2. Install and run

```bash
bun install
bun run dev
```

The server runs at [http://localhost:3000](http://localhost:3000).

### 3. Register a wallet

```bash
bun run scripts/register-user-address.ts
```

### 4. Test the integration

```bash
bun run examples/test-integration.ts
```

## Project structure

```
.
├── server/
│   ├── middleware/auth.ts              # HMAC authentication
│   ├── routes/users/[userId]/index.get.ts
│   ├── routes/webhook/index.post.ts
│   └── utils/database.ts               # Mock data layer — replace with your DB
├── scripts/register-user-address.ts
├── examples/
├── .env.template
└── nitro.config.ts
```

## Security

Every WavyNode request is signed with HMAC-SHA256. The middleware validates:

- `x-wavynode-hmac`
- `x-wavynode-timestamp`
- A 5-minute tolerance window to prevent replay attacks

Keep `SECRET` on the server and never commit `.env`.

## Customize

- Replace the mock functions in `server/utils/database.ts` with your real data layer
  (Prisma, Drizzle, raw SQL, etc.).
- Handle incoming events in `server/routes/webhook/index.post.ts` — for example, save the
  notification and alert the affected user when `inflictedLaws` is not empty.

## Documentation

- [Integration guide (Spanish)](./INTEGRACION_WAVYNODE.md)
- [Wallet registration (Spanish)](./COMO_REGISTRAR_WALLET.md)
- [Full flow (Spanish)](./FLUJO_COMPLETO.md)
- [Official docs](https://docs.wavynode.com)

## Deploy

```bash
bun run build
docker build -t wavynode-integration .
docker run -p 3000:3000 --env-file .env wavynode-integration
```
