# LoopLink - Unified Resale Protocol

A unified resale platform that connects physical goods to digital buyers across multiple marketplaces while preventing double-selling through intelligent inventory locking.

## Architecture

- **Mobile App** (`apps/mobile`): React Native + Expo app for warehouse staff and consumers
- **API** (`services/api`): Node.js backend with PostgreSQL and Redis
- **Shared** (`packages/shared`): Shared TypeScript types and validation schemas
- **Infrastructure** (`infra/`): Docker Compose setup for local development

## Quick Start

### Prerequisites

- Node.js 18+ and npm 9+
- Docker and Docker Compose
- Expo Go app installed on your iPhone (for live preview)

### Setup

1. Install dependencies:
```bash
npm install
```

2. Start local infrastructure (PostgreSQL + Redis):
```bash
npm run dev:infra
```

3. Set up environment variables:
```bash
cp infra/.env.example infra/.env
# Edit infra/.env with your configuration
```

4. Start the API:
```bash
npm run dev:api
```

5. Start the mobile app:
```bash
npm run dev:mobile
```

6. Open Expo Go on your iPhone and scan the QR code to see changes in real-time!

## Development Workflow

### Live Preview on iPhone (Windows → iPhone)

1. Ensure your Windows PC and iPhone are on the same Wi-Fi network
2. Run `npm run dev:mobile` in the `apps/mobile` directory
3. Open Expo Go app on your iPhone
4. Scan the QR code displayed in the terminal
5. Edit code → see changes instantly on your iPhone!

**If same network doesn't work**, use tunnel mode:
```bash
cd apps/mobile
npx expo start --tunnel
```

## Project Structure

```
looplink/
├── apps/
│   └── mobile/          # Expo React Native app
├── services/
│   └── api/             # Node.js API server
├── packages/
│   └── shared/          # Shared TypeScript types
└── infra/               # Docker Compose, migrations, scripts
```

## Business Model

- **LoopLink App**: High-margin direct sales (40% margin)
- **External Marketplaces** (eBay, Depop, Vinted): Liquidity engine (25% margin after fees)
- **B2B Compliance Service**: Process returns for Scottish retailers (Circular Economy Act 2024)

## Tech Stack

- **Mobile**: React Native + Expo + TypeScript
- **Backend**: Node.js + Fastify + PostgreSQL + Redis
- **Queue**: BullMQ for background jobs
- **AI**: Google Vision API for item labeling
- **Storage**: S3-compatible object storage
