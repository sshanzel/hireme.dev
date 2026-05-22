# Pulumi Infrastructure Plan

## Overview

Infrastructure for **hireme.dev** using serverless architecture with Cloud Run + Supabase.

**Project**: `hiremedev`
**Environments**: Local + Production
**Target Cost**: ~$0/month (free tiers)

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Google Cloud                                   │
│                                                                          │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                     Cloud Run (API)                                │  │
│  │                     api.hireme.dev                                 │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │  • REST endpoints (/auth, /profile, /stories, etc.)         │  │  │
│  │  │  • WebSocket endpoints (/ws/story-event, /ws/coach, /ws/bio)│  │  │
│  │  │  • Scales to 0 when idle                                    │  │  │
│  │  │  • Cold start: ~1-2s                                        │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                    │                                     │
│                                    │ publish                             │
│                                    ▼                                     │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                         Pub/Sub                                    │  │
│  │  • api.v1.cv-uploaded                                              │  │
│  │  • api.v1.story-completed                                          │  │
│  │  • api.v1.experience-updated                                       │  │
│  │  + dead-letter topics                                              │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                    │                                     │
│                                    │ push (HTTP POST)                    │
│                                    ▼                                     │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                   Cloud Run (Worker)                               │  │
│  │  ┌─────────────────────────────────────────────────────────────┐  │  │
│  │  │  • POST /events/cv-uploaded                                  │  │  │
│  │  │  • POST /events/story-completed                              │  │  │
│  │  │  • POST /events/experience-updated                           │  │  │
│  │  │  • Scales to 0 when no events                                │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌─────────────────────────┐                                            │
│  │    Cloud Storage        │  CV uploads, files                         │
│  │    (5GB free)           │                                            │
│  └─────────────────────────┘                                            │
└─────────────────────────────────────────────────────────────────────────┘
                │
                │ connection string
                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                           Supabase                                       │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  PostgreSQL Database                                             │    │
│  │  • 500MB storage (free tier)                                     │    │
│  │  • Direct connection + connection pooling                        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Cost Breakdown

| Resource | Free Tier | Your Usage | Cost |
|----------|-----------|------------|------|
| Cloud Run | 2M requests/mo, 360k GB-sec | Low | $0 |
| Pub/Sub | 10GB/month | Minimal | $0 |
| Cloud Storage | 5GB | CV files | $0 |
| Supabase | 500MB DB, 2 projects | 1 project | $0 |
| **Total** | | | **$0/month** |

You only start paying when you exceed free tiers (i.e., when you have real users).

---

## Directory Structure

```
infra/
├── Pulumi.yaml                 # Project configuration
├── Pulumi.prod.yaml            # Production config (secrets here)
├── index.ts                    # Main entry point
├── package.json
├── tsconfig.json
└── src/
    ├── config.ts               # Configuration loader
    ├── cloudrun/
    │   ├── index.ts            # Cloud Run entry
    │   ├── api.ts              # API service
    │   └── worker.ts           # Worker service
    ├── pubsub/
    │   └── index.ts            # Topics, subscriptions, dead letters
    └── iam/
        └── index.ts            # Service accounts + bindings
```

Simpler than GKE - no K8s manifests, no node pools, no ingress controllers.

---

## Resources Managed by Pulumi

### 1. Cloud Run - API Service

```typescript
const apiService = new gcp.cloudrun.Service("core-api", {
  location: "europe-west1",
  template: {
    spec: {
      containers: [{
        image: "europe-west1-docker.pkg.dev/hiremedev/core-api/api:latest",
        ports: [{ containerPort: 3000 }],
        envs: [
          { name: "NODE_ENV", value: "production" },
          { name: "DATABASE_URL", valueFrom: { secretKeyRef: { name: "database-url", key: "latest" }}},
          { name: "JWT_SECRET", valueFrom: { secretKeyRef: { name: "jwt-secret", key: "latest" }}},
          // ... other env vars
        ],
        resources: {
          limits: { memory: "512Mi", cpu: "1" },
        },
      }],
      containerConcurrency: 80,
      timeoutSeconds: 300, // 5 min for WebSocket
    },
    metadata: {
      annotations: {
        "autoscaling.knative.dev/minScale": "0",  // Scale to zero
        "autoscaling.knative.dev/maxScale": "3",
        "run.googleapis.com/cpu-throttling": "false", // Keep CPU for WebSocket
      },
    },
  },
});

// Allow unauthenticated access (public API)
const apiInvoker = new gcp.cloudrun.IamMember("api-invoker", {
  service: apiService.name,
  location: "europe-west1",
  role: "roles/run.invoker",
  member: "allUsers",
});
```

**Settings:**
- Min instances: 0 (scale to zero)
- Max instances: 3 (prevent runaway costs)
- Timeout: 300s (for WebSocket connections)
- CPU always-on: Yes (required for WebSocket)

### 2. Cloud Run - Worker Service

```typescript
const workerService = new gcp.cloudrun.Service("core-worker", {
  location: "europe-west1",
  template: {
    spec: {
      containers: [{
        image: "europe-west1-docker.pkg.dev/hiremedev/core-api/worker:latest",
        envs: [
          { name: "NODE_ENV", value: "production" },
          { name: "DATABASE_URL", valueFrom: { secretKeyRef: { ... }}},
          // ... other env vars
        ],
        resources: {
          limits: { memory: "1Gi", cpu: "1" }, // More memory for CV parsing
        },
      }],
      timeoutSeconds: 540, // 9 min for long-running tasks
    },
    metadata: {
      annotations: {
        "autoscaling.knative.dev/minScale": "0",
        "autoscaling.knative.dev/maxScale": "2",
      },
    },
  },
});

// Only Pub/Sub can invoke the worker
const workerInvoker = new gcp.cloudrun.IamMember("worker-invoker", {
  service: workerService.name,
  location: "europe-west1",
  role: "roles/run.invoker",
  member: `serviceAccount:${pubsubServiceAccount.email}`,
});
```

### 3. Pub/Sub Topics & Subscriptions

```typescript
// Topics
const cvUploadedTopic = new gcp.pubsub.Topic("cv-uploaded", {
  name: "api.v1.cv-uploaded",
});

// Dead letter topic
const cvUploadedDlq = new gcp.pubsub.Topic("cv-uploaded-dlq", {
  name: "api.v1.cv-uploaded-dlq",
});

// Push subscription to Cloud Run
const cvUploadedSub = new gcp.pubsub.Subscription("cv-uploaded-parsing", {
  name: "api.v1.cv-uploaded-parsing",
  topic: cvUploadedTopic.name,
  pushConfig: {
    pushEndpoint: pulumi.interpolate`${workerService.statuses[0].url}/events/cv-uploaded`,
    oidcToken: {
      serviceAccountEmail: pubsubServiceAccount.email,
    },
  },
  deadLetterPolicy: {
    deadLetterTopic: cvUploadedDlq.id,
    maxDeliveryAttempts: 3,
  },
  retryPolicy: {
    minimumBackoff: "10s",
    maximumBackoff: "60s",
  },
  ackDeadlineSeconds: 60,
});

// Repeat for other topics...
```

### 4. Service Accounts & IAM

```typescript
// Service account for API
const apiServiceAccount = new gcp.serviceaccount.Account("core-api-sa", {
  accountId: "core-api",
  displayName: "Core API Service Account",
});

// API needs: publish to Pub/Sub, read/write Storage
new gcp.projects.IAMMember("api-pubsub-publisher", {
  project: "hiremedev",
  role: "roles/pubsub.publisher",
  member: pulumi.interpolate`serviceAccount:${apiServiceAccount.email}`,
});

new gcp.projects.IAMMember("api-storage-admin", {
  project: "hiremedev",
  role: "roles/storage.objectAdmin",
  member: pulumi.interpolate`serviceAccount:${apiServiceAccount.email}`,
});

// Service account for Pub/Sub push
const pubsubServiceAccount = new gcp.serviceaccount.Account("pubsub-invoker", {
  accountId: "pubsub-invoker",
  displayName: "Pub/Sub Push Invoker",
});
```

### 5. Artifact Registry

```typescript
const repository = new gcp.artifactregistry.Repository("core-api", {
  location: "europe-west1",
  repositoryId: "core-api",
  format: "DOCKER",
});
```

### 6. Secrets (stored in GCP Secret Manager)

```typescript
const databaseUrl = new gcp.secretmanager.Secret("database-url", {
  secretId: "database-url",
  replication: { auto: {} },
});

// Secret value set via Pulumi config (encrypted)
new gcp.secretmanager.SecretVersion("database-url-version", {
  secret: databaseUrl.id,
  secretData: config.requireSecret("databaseUrl"),
});
```

---

## Code Changes Required

### Worker: Pull → Push

Current worker uses pull-based subscription:
```typescript
// src/worker.ts (current)
subscription.on('message', handler);
```

Need to change to HTTP endpoint for push:

```typescript
// src/worker.ts (new - Fastify server)
import Fastify from 'fastify';

const app = Fastify({ logger: true });

interface PubSubMessage {
  message: {
    data: string;        // base64 encoded
    messageId: string;
    publishTime: string;
  };
  subscription: string;
}

// Endpoint for cv-uploaded events
app.post('/events/cv-uploaded', async (request, reply) => {
  const body = request.body as PubSubMessage;
  const data = JSON.parse(Buffer.from(body.message.data, 'base64').toString());

  try {
    await cvUploadParsingHandler(data);
    return reply.status(200).send('OK');
  } catch (error) {
    console.error('Failed to process cv-uploaded:', error);
    // Return 500 to trigger retry
    return reply.status(500).send('Failed');
  }
});

// Endpoint for story-completed events
app.post('/events/story-completed', async (request, reply) => {
  const body = request.body as PubSubMessage;
  const data = JSON.parse(Buffer.from(body.message.data, 'base64').toString());

  try {
    await storyCanonicalizationHandler(data);
    return reply.status(200).send('OK');
  } catch (error) {
    console.error('Failed to process story-completed:', error);
    return reply.status(500).send('Failed');
  }
});

// Endpoint for experience-updated events
app.post('/events/experience-updated', async (request, reply) => {
  const body = request.body as PubSubMessage;
  const data = JSON.parse(Buffer.from(body.message.data, 'base64').toString());

  try {
    await experienceIndexingHandler(data);
    return reply.status(200).send('OK');
  } catch (error) {
    console.error('Failed to process experience-updated:', error);
    return reply.status(500).send('Failed');
  }
});

// Health check
app.get('/', async () => ({ status: 'ok' }));

const start = async () => {
  const port = parseInt(process.env.PORT || '8080');
  await app.listen({ port, host: '0.0.0.0' });
  console.log(`Worker listening on port ${port}`);
};

start();
```

### Dockerfile

```dockerfile
FROM node:20-slim AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM node:20-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./

EXPOSE 3000 8080

# Default: API (override for worker)
CMD ["node", "dist/server.js"]
```

For worker, override in Cloud Run:
```
command: ["node", "dist/worker.js"]
```

---

## Resources NOT Managed by Pulumi

| Resource | Where to Create | Notes |
|----------|-----------------|-------|
| Supabase project | supabase.com | Get connection string |
| Domain | Google Domains | Point to Cloud Run |
| GitHub repo secrets | GitHub Settings | For CI/CD |

---

## Prerequisites (Manual Steps)

### 1. Create Supabase Project

1. Go to [supabase.com](https://supabase.com)
2. Create new project in EU region (to match Cloud Run)
3. Get connection strings:
   - `DATABASE_URL` (direct connection)
   - `DATABASE_URL_POOLER` (connection pooling - recommended for serverless)

### 2. Enable GCP APIs

```bash
gcloud services enable \
  run.googleapis.com \
  pubsub.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com \
  --project=hiremedev
```

### 3. Authenticate Pulumi

```bash
# Login to Pulumi (free tier)
pulumi login

# Login to GCP
gcloud auth application-default login
```

---

## Implementation Phases

### Phase 1: Foundation
- [ ] Create Supabase project, get connection string
- [ ] Enable GCP APIs
- [ ] Initialize Pulumi project
- [ ] Create Artifact Registry
- [ ] Create Service Accounts + IAM bindings
- [ ] Set up secrets in Secret Manager

### Phase 2: Pub/Sub
- [ ] Create topics
- [ ] Create dead-letter topics
- [ ] (Subscriptions created in Phase 4 after worker URL is known)

### Phase 3: Code Changes
- [ ] Refactor worker to HTTP push model
- [ ] Add health check endpoint to API
- [ ] Create Dockerfile
- [ ] Test locally with Docker

### Phase 4: Deploy
- [ ] Build and push Docker images
- [ ] Deploy Cloud Run API
- [ ] Deploy Cloud Run Worker
- [ ] Create Pub/Sub push subscriptions (pointing to worker URL)

### Phase 5: Domain & DNS
- [ ] Buy domain (if not already owned)
- [ ] Map custom domain to Cloud Run API
- [ ] SSL auto-provisioned by Cloud Run

### Phase 6: CI/CD
- [ ] GitHub Actions: build + push images on merge
- [ ] GitHub Actions: deploy to Cloud Run

---

## CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

env:
  PROJECT_ID: hiremedev
  REGION: europe-west1
  API_IMAGE: europe-west1-docker.pkg.dev/hiremedev/core-api/api
  WORKER_IMAGE: europe-west1-docker.pkg.dev/hiremedev/core-api/worker

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Auth to GCP
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}

      - name: Set up Cloud SDK
        uses: google-github-actions/setup-gcloud@v2

      - name: Configure Docker
        run: gcloud auth configure-docker europe-west1-docker.pkg.dev

      - name: Build and push API
        run: |
          docker build -t $API_IMAGE:${{ github.sha }} -t $API_IMAGE:latest .
          docker push $API_IMAGE:${{ github.sha }}
          docker push $API_IMAGE:latest

      - name: Build and push Worker
        run: |
          docker build -t $WORKER_IMAGE:${{ github.sha }} -t $WORKER_IMAGE:latest .
          docker push $WORKER_IMAGE:${{ github.sha }}
          docker push $WORKER_IMAGE:latest

      - name: Deploy API to Cloud Run
        run: |
          gcloud run deploy core-api \
            --image $API_IMAGE:${{ github.sha }} \
            --region $REGION \
            --platform managed

      - name: Deploy Worker to Cloud Run
        run: |
          gcloud run deploy core-worker \
            --image $WORKER_IMAGE:${{ github.sha }} \
            --region $REGION \
            --platform managed \
            --command "node,dist/worker.js"
```

---

## Local Development

No changes needed! Your current setup works:

```bash
# Terminal 1: API
pnpm dev

# Terminal 2: Worker (still uses pull-based locally)
pnpm dev:worker

# Terminal 3: Pub/Sub emulator
gcloud beta emulators pubsub start --project=local-project
```

The worker code can support both modes:

```typescript
// Detect if running in Cloud Run or locally
const isCloudRun = process.env.K_SERVICE !== undefined;

if (isCloudRun) {
  // HTTP server for push subscriptions
  startHttpServer();
} else {
  // Pull-based for local development
  registerSubscriptions();
}
```

---

## Summary

| Before (GKE) | After (Cloud Run) |
|--------------|-------------------|
| ~$70/month | ~$0/month |
| Always running | Scales to zero |
| Complex (K8s, nginx, etc.) | Simple |
| Pull-based Pub/Sub | Push-based Pub/Sub |
| Self-managed DB or Cloud SQL | Supabase (free tier) |

**Trade-offs accepted:**
- Cold starts (~1-2s) when scaling from zero
- WebSocket limited to 60min (fine for chat sessions)
- Worker needs code refactor (pull → push)

---

## Next Steps

1. Confirm this plan looks good
2. Create Supabase project
3. I'll scaffold the Pulumi project
4. Refactor worker code for push model

Let me know when ready!
