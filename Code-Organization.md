# Lark‑clone — Sơ đồ tổ chức code tổng quan (Monorepo)

Mục tiêu: chuẩn hoá cấu trúc mã nguồn đa ngôn ngữ (TypeScript/Go/Java) cho toàn bộ hệ thống Lark‑clone, thuận tiện scale team, CI/CD, và tái sử dụng.

> Monorepo dùng **pnpm + TurboRepo** cho workspace JS/TS, kèm **Go modules** và **Maven/Gradle** cho Java. Tất cả đóng gói Docker, triển khai K8s.

---

## 1) Cấu trúc thư mục cấp cao

```text
lark-clone/
├─ apps/                          # Ứng dụng/dịch vụ triển khai
│  ├─ bff-gateway/                # NestJS GraphQL/REST Gateway
│  ├─ identity/                   # NestJS Identity/Policy
│  ├─ task/                       # NestJS Task service
│  ├─ notification/               # NestJS Notification
│  ├─ search-indexer/             # NestJS/Go worker index ES
│  ├─ realtime-gateway/           # Go WS/SSE
│  ├─ chat/                       # Go Chat (HTTP/gRPC + Mongo)
│  ├─ doc/                        # Spring (Docs, CRDT/OT stub)
│  ├─ calendar/                   # Spring (Calendar)
│  ├─ drive/                      # Go hoặc Nest (Upload/MinIO)
│  └─ web/                        # Next.js (App Router)
│
├─ packages/                      # Thư viện chia sẻ (JS/TS)
│  ├─ tsconfig/                   # cấu hình TS dùng chung
│  ├─ eslint-config/              # eslint + prettier shared
│  ├─ ui/                         # React UI lib (shadcn/tailwind)
│  ├─ gql-schema/                 # GraphQL SDL (federation ready)
│  ├─ sdk-js/                     # Client SDK (GraphQL, REST, WS)
│  ├─ common-ts/                  # Utils, types, auth, tracing
│  └─ config/                     # loader & schema env (zod)
│
├─ platform/                      # Hạ tầng & triển khai
│  ├─ docker/                     # Dockerfiles multi-stage
│  ├─ k8s/                        # manifests base (kustomize/helm)
│  ├─ helm/                       # chart per service
│  ├─ otel/                       # otel-collector configs
│  └─ grafana/                    # dashboards json
│
├─ proto/                         # Protobuf contracts (gRPC + events)
│  ├─ identity/identity.proto
│  ├─ task/task.proto
│  ├─ chat/chat.proto
│  ├─ notification/notification.proto
│  └─ common/types.proto
│
├─ contracts/                     # OpenAPI/AsyncAPI, JSONSchemas
│  ├─ rest.yaml
│  └─ events.yaml
│
├─ scripts/                       # Tooling (codegen, lint, db)
│  ├─ codegen.sh                  # buf, prisma, graphql-codegen
│  ├─ dev.sh                      # spin-up local stack
│  ├─ migrate.sh                  # apply migrations all services
│  └─ check.sh                    # lint+test tổng
│
├─ tests/                         # Kiểm thử tích hợp/end-to-end
│  ├─ e2e/                        # Playwright/Cypress + k6
│  ├─ contracts/                  # Pact/hoverfly (nếu cần)
│  └─ data/                       # fixtures & seed
│
├─ .github/workflows/             # CI pipelines
├─ turbo.json                     # TurboRepo pipeline
├─ pnpm-workspace.yaml
├─ package.json
└─ README.md
```

---

## 2) Nguyên tắc tổ chức module

- **Bounded Context** ≈ 1 service trong `apps/*` (DDD light).
- **Contracts-first**: `proto/` & `packages/gql-schema/` là nguồn chân lý; codegen ra client/server stubs.
- **Shared tối thiểu**: chỉ utils/types/giao thức trong `packages/*`; tuyệt đối **không** trộn domain logic.
- **Config theo môi trường**: `packages/config` định nghĩa schema (zod), services import qua `ENV_*` chuẩn.
- **Observability chuẩn hoá**: logger (pino/zap), tracing (OTEL), metrics (Prometheus) ở mọi service.

---

## 3) Chi tiết từng service (templates)

### 3.1 NestJS service (ví dụ: `apps/task`)
```text
apps/task/
├─ src/
│  ├─ main.ts                  # FastifyAdapter + OTEL init
│  ├─ app.module.ts
│  ├─ modules/
│  │  └─ task/
│  │     ├─ task.module.ts
│  │     ├─ task.resolver.ts   # GraphQL
│  │     ├─ task.controller.ts # REST
│  │     ├─ task.service.ts
│  │     ├─ task.repository.ts # Prisma queries
│  │     ├─ task.gateway.ts    # Kafka publisher
│  │     ├─ task.subscriber.ts # Kafka consumer (nếu có)
│  │     ├─ dto/
│  │     └─ entities/
│  ├─ infra/
│  │  ├─ prisma/
│  │  │  ├─ client.ts
│  │  │  └─ migrations/
│  │  ├─ redis/
│  │  ├─ kafka/
│  │  └─ grpc/
│  └─ common/                  # filters, guards, interceptors
├─ prisma/schema.prisma
├─ Dockerfile
├─ helm/ (symlink -> ../../platform/helm/task)
└─ README.md
```

### 3.2 Go service (ví dụ: `apps/realtime-gateway`)
```text
apps/realtime-gateway/
├─ cmd/realtime/               # main.go
├─ internal/
│  ├─ ws/                      # hub, conn, rooms, broker
│  ├─ auth/                    # JWT verify, org scoping
│  ├─ kafka/                   # consumer -> fanout
│  ├─ metrics/                 # prom registry
│  └─ config/
├─ pkg/                        # shared (chỉ trong service)
├─ api/                        # protobuf generated (go)
├─ Dockerfile
└─ README.md
```

### 3.3 Spring service (ví dụ: `apps/doc`)
```text
apps/doc/
├─ src/main/java/.../doc/      # controllers, services, repos
├─ src/main/resources/
├─ build.gradle | pom.xml
├─ Dockerfile
└─ README.md
```

### 3.4 Frontend (Next.js App Router)
```text
apps/web/
├─ app/
│  ├─ (auth)/sign-in/page.tsx
│  ├─ (dashboard)/layout.tsx
│  ├─ tasks/board/page.tsx
│  ├─ chat/(channel)/[id]/page.tsx
│  ├─ drive/page.tsx
│  ├─ calendar/page.tsx
│  └─ settings/page.tsx
├─ components/                 # từ packages/ui + local
├─ lib/                        # sdk, auth, gql client, ws
├─ graphql/                    # fragments, ops (codegen)
├─ public/
└─ README.md
```

---

## 4) Contracts & Codegen

### 4.1 Protobuf (gRPC + Events)
- Lưu tại `proto/*/*.proto`.
- Build với **buf**: lint, breaking-change checks, generate code (TS/Go/Java).
- Events Kafka dùng message protobuf (hoặc JSON schema) với `event_id`, `occurred_at`, `org_id`.

Ví dụ `proto/task/task.proto` (rút gọn):
```proto
syntax = "proto3";
package task.v1;

message Task { string id = 1; string org_id = 2; string title = 3; string status = 4; int32 version = 5; }
message GetTaskReq { string org_id = 1; string id = 2; }
message GetTaskRes { Task task = 1; }

service TaskService {
  rpc GetTask(GetTaskReq) returns (GetTaskRes);
}
```

### 4.2 GraphQL
- SDL lưu ở `packages/gql-schema/**/*.graphql` (subgraphs nếu cần).
- Generate types & operations → `apps/web/graphql/__generated__`, `apps/bff-gateway/src/__generated__`.

### 4.3 OpenAPI/AsyncAPI
- REST specs và event specs trong `contracts/`. Dùng để sinh SDK ngoài (nếu mở API).

### 4.4 Lệnh codegen (scripts/codegen.sh)
```bash
buf lint && buf generate
graphql-codegen
prisma generate
```

---

## 5) Tiêu chuẩn mã & cấu hình

- **TypeScript**: strict, path alias `@common/*`, `@config/*`, `@ui/*`.
- **ESLint/Prettier**: dùng `packages/eslint-config`.
- **Conventional Commits** + **changeset** (tùy chọn) cho versioning các package.
- **Env**: `.env`, `.env.local`, `.env.test`; schema zod trong `packages/config`.
- **Secrets**: không commit `.env`; K8s: sealed-secrets/SOPS/Vault.

---

## 6) Testing & Quality Gates

- **Unit**: jest/vitest cho Nest + React; go test; junit reports.
- **Integration**: testcontainers (DB, Kafka) cho Nest/Go/Java.
- **E2E**: Playwright/Cypress cho web; k6 cho perf.
- **Contract**: buf breaking; GraphQL schema diff; Pact (tuỳ chọn).
- CI bắt buộc: lint, unit, build, prisma migrate diff, buf lint.

---

## 7) Dev & Ops

- `scripts/dev.sh`: khởi local stack (MySQL, Mongo, Redis, Kafka, MinIO, ES, Mailhog).
- Dockerfiles: `platform/docker` (multi-stage, layer cache).
- Helm charts: `platform/helm/<service>`; values dev/stg/prod; kustomize overlays optional.
- Observability: OTEL collector, Prometheus, Loki, Tempo; dashboards trong `platform/grafana`.

---

## 8) Quy ước đặt tên & import

- **Service**: `apps/<domain>` (bff-gateway, identity, task, chat, ...).
- **Package**: `@lark/<name>` (ui, common-ts, sdk-js, config, gql-schema).
- **Topic Kafka**: `<domain>.events.v1` (task.events.v1).
- **Redis keys**: `task:{org}:{id}`, `presence:{org}:{room}`, `rate:{key}`.
- **DB**: MySQL `snake_case` cột, Prisma map types; Mongo `camelCase` document.

---

## 9) Sơ đồ phụ thuộc (Mermaid)

```mermaid
graph LR
  subgraph Frontend
    WEB[apps/web]
  end

  subgraph Gateway
    BFF[apps/bff-gateway]
  end

  subgraph Services_TS
    ID[apps/identity]
    TASK[apps/task]
    NOTI[apps/notification]
    IDX[apps/search-indexer]
    DRIVE[apps/drive]
  end

  subgraph Services_Go
    REAL[apps/realtime-gateway]
    CHAT[apps/chat]
  end

  subgraph Services_Java
    DOC[apps/doc]
    CAL[apps/calendar]
  end

  WEB --> BFF
  BFF --> ID
  BFF --> TASK
  BFF --> CHAT
  BFF --> DOC
  BFF --> CAL
  BFF --> DRIVE
  BFF --> NOTI
  BFF --> REAL

  TASK -.Kafka.-> IDX
  TASK -.Kafka.-> REAL
  CHAT -.Kafka.-> REAL
  TASK -.Kafka.-> NOTI

  classDef svc fill:#eef,stroke:#99f,stroke-width:1px;
  class BFF,ID,TASK,NOTI,IDX,DRIVE,REAL,CHAT,DOC,CAL svc;
```

---

## 10) Makefile / NPM scripts (ví dụ)

**Makefile (gợi ý):**
```make
.PHONY: dev up down build test codegen migrate

dev: up codegen
	@echo "Starting dev services..."; pnpm -w -r run dev

up:
	docker compose up -d

down:
	docker compose down -v

codegen:
	./scripts/codegen.sh

migrate:
	./scripts/migrate.sh

test:
	pnpm -r test -- --reporter=default

build:
	pnpm -r build
```

**turbo.json (rút gọn):**
```json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**"] },
    "dev": { "cache": false },
    "test": { "dependsOn": ["build"] },
    "lint": { "outputs": [] }
  }
}
```

---

## 11) CODEOWNERS (gợi ý, khi scale team)
```
/apps/bff-gateway/        @team-api
/apps/task/               @team-work
/apps/realtime-gateway/   @team-realtime
/apps/web/                @team-frontend
/packages/ui/             @team-frontend
/proto/                   @team-platform
/platform/helm/           @team-devops
```

---

## 12) Onboarding nhanh

1. `pnpm i` → `docker compose up -d` → `pnpm -w dev`.
2. Tạo `.env` từ `.env.example` từng service; seed `tests/data/seed.sql|js`.
3. Sửa schema → `pnpm -F @apps/task prisma migrate dev` → `scripts/codegen.sh`.
4. Mở `apps/web` tại `http://localhost:3000`; đăng nhập, mở Tasks/Chat.

---

> Tài liệu này là “sơ đồ tổ chức code” – dùng kèm với **Architecture.md** và **Database-Design.md** để có bức tranh đầy đủ.
