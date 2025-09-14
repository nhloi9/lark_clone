# Lark‑clone Architecture
## Mục tiêu
Xây một hệ Lark‑like để rèn full‑stack: đa dịch vụ (Go/Nest/Spring), API (GraphQL/REST/gRPC), event‑driven (Kafka), cache (Redis), DB (MySQL/Mongo), realtime, search, notifications, audit, DevOps hoàn chỉnh. **Task Service chuyển sang NestJS** với Prisma + MySQL.

---

## 1) Kiến trúc tổng quan
```
[ Web / Mobile (Next.js hoặc React Router v7) ]
           | GraphQL/REST
           v
   BFF / API Gateway (NestJS)
   - AuthN/Z (JWT/OPA/ABAC)
   - Rate limit / Circuit break / Aggregation
   - GraphQL Federation (subgraphs optional)
           |            
           | REST/gRPC           WebSocket/SSE
           v                      v
      Microservices <---- Kafka ----> Realtime Gateway (Go)
   (Nest/Go/Spring)
           |
   MySQL / MongoDB / MinIO / Redis / Elasticsearch
           |
        Audit Log (MySQL, append‑only)
```

### 1.1 Bảng dịch vụ (điều chỉnh: Task -> NestJS)
| Service | Công nghệ | Trách nhiệm chính | Lý do tách |
|---|---|---|---|
| **BFF / API Gateway** | NestJS (GraphQL + REST) | Entry point, hợp nhất dữ liệu, auth guard, rate‑limit | Giảm chatty calls & cô lập logic trình bày API |
| **Realtime Gateway** | Go (WS/SSE) | Kết nối dài, fan‑out theo room | Tối ưu tcp/ws khác HTTP |
| **Identity** | NestJS + MySQL | Users/Orgs/Teams/Roles, token, policy | ACID, trung tâm uỷ quyền |
| **Chat** | Go + Mongo + Redis | DM/Channel/Thread, read‑receipt, typing/presence | Append‑heavy, document store |
| **Doc** | Spring + Mongo | CRDT/OT docs, snapshot + updates | Thuật toán đồng bộ đặc thù |
| **Task** | **NestJS + MySQL + Redis + Kafka** | Tasks/subtasks, assignee, due, activity, deps | Ràng buộc & giao dịch → RDBMS |
| **Calendar** | Spring + MySQL | Event/Attendee/RSVP, free/busy | Quy tắc lịch (RRULE, TZ) |
| **Drive** | Go + MinIO + MySQL | Pre‑signed upload, metadata, permission | I/O lớn, security cô lập |
| **Notification** | NestJS + Redis + Kafka | In‑app/email/web‑push, retry & rules | Worker async |
| **Search** | NestJS/Go + Elasticsearch | Ingest từ events, index & query | Pipeline riêng |
| **Audit Log** | Go + MySQL | Bất biến, tuân thủ | Lớp an toàn độc lập |

### 1.2 Giao tiếp
- **North‑south**: Client → BFF: GraphQL (primary) + REST cho tải tệp.
- **East‑west**: gRPC giữa services cho RPC tốc độ cao; REST chỉ khi cần tiện dụng/công cụ.
- **Event‑driven**: Kafka làm backbone; mọi thay đổi domain phát events (outbox pattern), Search/Notification/Realtime subscribe.
- **Cache**: Redis (cluster/Sentinel) cho key‑value, locks, pubsub nhẹ.

### 1.3 Đa tenant & an ninh
- `org_id` gắn mọi bản ghi. Row‑level security tại BFF (policy‑enforcer) + tại service theo scope.
- Token: Access (15m) + Refresh (rotating) + mTLS/grpc giữa nội bộ; JWT có `org_id`, `roles`, `scopes`.

---

## 2) Mô hình dữ liệu & contracts chung
### 2.1 Protobuf (cho gRPC + event payload)
- Entity tối thiểu: `User`, `Org`, `Team`, `Task`, `Comment`, `Doc`, `Message`, `FileRef`.
- Chuẩn hoá `ResourceID = { org_id, id }` để tránh đụng khoá.

### 2.2 Kafka topics (tenant‑aware)
- `task.events.v1` (key=`org_id:task_id`): `TaskCreated/Updated/Deleted/Assigned/Completed/DueSoon`.
- `doc.events.v1`, `chat.events.v1`, `calendar.events.v1`, `drive.events.v1` ...
- `notification.commands.v1` cho yêu cầu gửi.

### 2.3 Outbox & tiêu thụ
- Mỗi service có bảng `outbox` (MySQL) + worker xuất bản Kafka idempotent.
- Consumer sử dụng **exactly‑once‑ish**: transactional outbox/inbox hoặc offset table + idempotency key.

---

## 3) BFF / API Gateway (NestJS)
- **GraphQL Gateway** + subgraphs khi cần; hoặc schema‑stitching từ REST/gRPC.
- **Guards**: JWT verify, policy ABAC (subject, action, resource, context). Có thể tích hợp OPA/oso/casbin.
- **Rate limit**: Redis token bucket; phân biệt org/user/IP.
- **Aggregation**: ví dụ `GetTaskHome` -> gom `tasks`, `dueSoon`, `inbox`, `calendar windows`.

---

## 4) Realtime Gateway (Go)
- WS/SSE quản lý room: `org:{org}|team:{team}|user:{id}|doc:{id}|task:{id}`.
- Nhận events từ Kafka -> fan‑out theo room; backpressure & write coalescing.
- Presence/typing dùng Redis streams/pubsub để cross‑node.

---

## 5) **Task Service (NestJS) – Chi tiết**
### 5.1 Domain
- **Task**(id, org_id, title, description, status, priority, creator_id, assignee_id, due_at, start_at, estimate, points, sprint_id?, board_id?, list_id?, parent_id?)
- **Subtask**(id, task_id, title, done)
- **ChecklistItem**(id, task_id, content, done, order)
- **Comment**(id, task_id, author_id, body, attachments[], created_at)
- **Attachment**(id, task_id, file_id, name, size)
- **Dependency**(id, task_id, depends_on_task_id, type)
- **Activity**(id, task_id, actor_id, type, data_json, created_at)
- **Label**, **Watcher**, **CustomField**, **Sprint/Board/List** (tuỳ phạm vi)

### 5.2 MySQL schema (Prisma gợi ý)
```prisma
model Task {
  id           String   @id @default(cuid())
  orgId        String   @db.VarChar(32)
  title        String   @db.VarChar(255)
  description  String?  @db.Text
  status       String   // todo|in_progress|done|archived...
  priority     Int      // 1..5
  creatorId    String
  assigneeId   String?
  startAt      DateTime?
  dueAt        DateTime?
  estimateMin  Int?     // ước lượng phút
  points       Int?     // cho agile
  parentId     String?  @db.VarChar(36)
  sprintId     String?  @db.VarChar(36)
  boardId      String?  @db.VarChar(36)
  listId       String?  @db.VarChar(36)
  version      Int      @default(1) // optimistic lock
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  @@index([orgId, status, dueAt])
  @@index([orgId, assigneeId, status])
  @@index([orgId, sprintId])
  @@unique([orgId, id])
}
```
(Thêm Subtask, ChecklistItem, Comment, Attachment, Dependency, Activity; Label/Watcher/Sprint/Board/List xem Database Design)

### 5.3 Redis
- **Read‑through cache**: `task:{org}:{id}` TTL 30–120s; invalidation qua events.
- **Locks**: di chuyển cột/list, reorder checklist (SET NX PX).
- **Counters**: số comment, watchers, unread.

### 5.4 API
- **GraphQL**: Query `task`, `tasks` (cursor), Mutations `createTask`, `updateTask(version)`, `moveTask`, `completeTask`.
- **gRPC**: `GetTask`, `ListTasks`, `CreateTask`, `UpdateTask`.
- **REST**: `POST /tasks`, `PATCH /tasks/:id`, `GET /tasks/:id`.

### 5.5 Events & nền
- Phát `TaskCreated/Updated/Assigned/Completed` → `task.events.v1` (Kafka).
- **Schedulers**: `dueSoon` → Notification/Realtime.
- **Outbox**: bảng outbox + worker publisher idempotent.

### 5.6 Permission & nhất quán
- ABAC qua Identity/Policy. Optimistic locking (`version`), Idempotency‑Key, Transaction + outbox.

### 5.7 Cấu trúc code (NestJS)
```
apps/task-service
 ├─ src/
 │   ├─ main.ts (FastifyAdapter)
 │   ├─ app.module.ts
 │   ├─ modules/
 │   │   └─ task/
 │   │      ├─ task.module.ts
 │   │      ├─ task.resolver.ts  // GraphQL
 │   │      ├─ task.controller.ts // REST
 │   │      ├─ task.service.ts
 │   │      ├─ task.repository.ts // Prisma queries
 │   │      ├─ task.gateway.ts    // Kafka publisher
 │   │      ├─ task.subscriber.ts // Kafka consumer (nếu cần)
 │   │      ├─ dto/
 │   │      └─ entities/
 │   ├─ infra/
 │   │   ├─ prisma/
 │   │   ├─ redis/
 │   │   ├─ kafka/
 │   │   └─ grpc/
 │   └─ common/
 └─ prisma/schema.prisma
```

---

## 6) Search Service (ingest pipeline)
- Consumer đa topic → normalizer → ES bulk index (idempotent).

## 7) Notification Service
- Rules (when→then), channels in‑app/email/web‑push; retries & DLQ.

## 8) Audit Log
- Append‑only, không chặn transaction domain.

## 9) DevOps & Observability
- Docker multi‑stage; K8s + HPA; MySQL primary/replica, Mongo RS, Redis Sentinel/Cluster, Kafka 3 brokers, MinIO EC.
- CI/CD GitHub Actions + ArgoCD/Helm; Prisma migrate.
- OpenTelemetry + Prometheus/Grafana + Loki/Tempo; Sentry; Alloy agent.
- Security: mTLS, Vault/SOPS, Trivy, OPA.

## 10) Kế hoạch chuyển Task Spring→NestJS
1) Inventory API/schema/event. 2) Thiết kế schema mục tiêu. 3) Build song song. 4) Shadow traffic (dual‑read). 5) Dual‑write. 6) Backfill & re‑emit. 7) Cutover đọc. 8) Cutover ghi. 9) Decommission.
Rollback: feature‑flag BFF; thay đổi DB backward‑compatible.

## 11) SLO & Runbooks
- BFF p95 <120ms; Task read p95 <80ms, write <150ms; outbox lag <5s.
- Runbooks: Kafka down, Redis failover, DB deadlock, WS herd, reindex.

## 12) Lộ trình mở rộng
- GraphQL Federation thực; Realtime: zstd/binary frames/delta; Permission service; Work graph cross‑link.
