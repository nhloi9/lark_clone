# Lark‑clone Database Design
> Nguyên tắc: đa tenant (`org_id`) trên mọi bảng/collection; soft‑delete (`deleted_at`) khi áp dụng; **Audit Log** append‑only; **Outbox/Inbox** cho sự kiện; Redis keyspace có quy ước.

---

## 1) Identity (MySQL, Prisma)
```prisma
model Org { id String @id @default(cuid()); name String; createdAt DateTime @default(now()) }
model User { id String @id @default(cuid()); email String @unique; name String?; status String @default("active"); createdAt DateTime @default(now()) }

model OrgMember {
  id       String @id @default(cuid())
  orgId    String
  userId   String
  role     String // owner|admin|member
  joinedAt DateTime @default(now())
  @@unique([orgId, userId])
  @@index([userId])
}

model Team {
  id     String @id @default(cuid())
  orgId  String
  name   String
  @@index([orgId,name])
}

model TeamMember {
  id     String @id @default(cuid())
  orgId  String
  teamId String
  userId String
  role   String // lead|member
  @@unique([orgId, teamId, userId])
}

model ApiKey {
  id        String   @id @default(cuid())
  orgId     String
  name      String
  hash      String   // HMAC-SHA256 của key
  scopes    String   // CSV hoặc JSON
  createdBy String
  createdAt DateTime @default(now())
  lastUsedAt DateTime?
  revokedAt DateTime?
  @@index([orgId, createdBy])
}

model PolicyBinding { // ABAC lightweight
  id        String @id @default(cuid())
  orgId     String
  subjectId String // userId|teamId|role
  resource  String // e.g. "task:*", "doc:{id}"
  action    String // read|write|admin|share
  effect    String // allow|deny
  condJson  String? // điều kiện theo ngữ cảnh
  createdAt DateTime @default(now())
  @@index([orgId, subjectId])
}
```

---

## 2) Task (MySQL, Prisma)
```prisma
model Task {
  id           String   @id @default(cuid())
  orgId        String   @db.VarChar(32)
  title        String   @db.VarChar(255)
  description  String?  @db.Text
  status       String
  priority     Int
  creatorId    String
  assigneeId   String?
  startAt      DateTime?
  dueAt        DateTime?
  estimateMin  Int?
  points       Int?
  parentId     String?  @db.VarChar(36)
  sprintId     String?  @db.VarChar(36)
  boardId      String?  @db.VarChar(36)
  listId       String?  @db.VarChar(36)
  version      Int      @default(1)
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  @@index([orgId, status, dueAt])
  @@index([orgId, assigneeId, status])
  @@index([orgId, sprintId])
  @@unique([orgId, id])
}

model Subtask { id String @id @default(cuid()); orgId String; taskId String; title String; done Boolean @default(false) }
model ChecklistItem { id String @id @default(cuid()); orgId String; taskId String; content String; done Boolean @default(false); order Int }
model Comment { id String @id @default(cuid()); orgId String; taskId String; authorId String; body String; createdAt DateTime @default(now()) }
model Attachment { id String @id @default(cuid()); orgId String; taskId String; fileId String; name String; size Int }
model Dependency { id String @id @default(cuid()); orgId String; taskId String; dependsOnTaskId String; type String }
model Activity { id String @id @default(cuid()); orgId String; taskId String; actorId String; type String; dataJson String; createdAt DateTime @default(now()) }

model Label { id String @id @default(cuid()); orgId String; name String; color String?; @@unique([orgId, name]) }
model TaskLabel { id String @id @default(cuid()); orgId String; taskId String; labelId String; @@unique([orgId, taskId, labelId]) }
model Watcher { id String @id @default(cuid()); orgId String; taskId String; userId String; @@unique([orgId, taskId, userId]) }
model Sprint { id String @id @default(cuid()); orgId String; name String; start DateTime; end DateTime; state String }
model Board { id String @id @default(cuid()); orgId String; name String }
model List { id String @id @default(cuid()); orgId String; boardId String; name String; order Int }

model Outbox { id String @id @default(cuid()); orgId String; aggregate String; aggregateId String; type String; payload String; status String @default("PENDING"); createdAt DateTime @default(now()); sentAt DateTime?; @@index([status, createdAt]) }
model Inbox  { id String @id @default(cuid()); orgId String; source String; eventId String; receivedAt DateTime @default(now()); processedAt DateTime?; dedupKey String @unique }
```

---

## 3) Chat (MongoDB)
```js
// channels
{ _id, org_id, type:"dm|group", name, members:[user_id], created_at, archived_at }
// index: { org_id:1, type:1 }, { org_id:1, members:1 }

// threads
{ _id, org_id, channel_id, root_msg_id, participants:[user_id], last_msg_at }
// index: { org_id:1, channel_id:1, last_msg_at:-1 }

// messages
{ _id, org_id, channel_id, thread_id?, sender_id, body, mentions:[user_id], attachments:[{file_id,name,size}], meta:{}, created_at, edited_at, deleted_at }
// index: { org_id:1, channel_id:1, created_at:1 }, { org_id:1, thread_id:1, created_at:1 }

// receipts
{ _id, org_id, msg_id, user_id, type:"read|delivered", at }
// index: { org_id:1, msg_id:1, user_id:1 }
```

---

## 4) Doc (MongoDB – CRDT/OT)
```js
// documents
{ _id, org_id, title, owner_id, editors:[user_id], created_at, updated_at, snapshot:{ rev, content, cursor_states }, deleted_at }
// index: { org_id:1, updated_at:-1 }

// ops (per doc)
{ _id, org_id, doc_id, rev, actor_id, op, at }
// index: { org_id:1, doc_id:1, rev:1 } // unique
```

---

## 5) Calendar (MySQL)
```prisma
model CalendarEvent {
  id        String  @id @default(cuid())
  orgId     String
  creatorId String
  title     String
  desc      String?
  startAt   DateTime
  endAt     DateTime
  allDay    Boolean @default(false)
  rrule     String?
  tz        String
  location  String?
  status    String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  @@index([orgId, startAt])
}

model Attendee { id String @id @default(cuid()); orgId String; eventId String; userId String; rsvp String; updatedAt DateTime @updatedAt; @@unique([orgId, eventId, userId]) }
model Reminder { id String @id @default(cuid()); orgId String; eventId String; method String; minutes Int; @@index([orgId, eventId]) }
```

---

## 6) Drive (MySQL + MinIO)
```prisma
model File {
  id        String   @id @default(cuid())
  orgId     String
  name      String
  mime      String
  size      Int
  folderId  String?
  ownerId   String
  version   Int      @default(1)
  storageKey String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  deletedAt DateTime?
  @@index([orgId, folderId])
}

model FileVersion {
  id         String @id @default(cuid())
  orgId      String
  fileId     String
  version    Int
  storageKey String
  size       Int
  createdAt  DateTime @default(now())
  @@unique([orgId, fileId, version])
}

model Folder { id String @id @default(cuid()); orgId String; parentId String?; name String; createdAt DateTime @default(now()); @@unique([orgId, parentId, name]) }

model Share {
  id        String @id @default(cuid())
  orgId     String
  resource  String // file|folder
  resourceId String
  subjectId String // userId|teamId|public
  role      String  // viewer|editor|owner
  expiresAt DateTime?
  createdAt DateTime @default(now())
  @@index([orgId, resource, resourceId])
}

model UploadSession {
  id        String @id @default(cuid())
  orgId     String
  fileId    String?
  storageKey String
  status    String // initiated|completed|aborted
  createdBy String
  createdAt DateTime @default(now())
  expiresAt DateTime
}
```

---

## 7) Notification (MySQL)
```prisma
model Notification {
  id        String @id @default(cuid())
  orgId     String
  userId    String
  channel   String  // inapp|email|webpush
  type      String  // TaskAssigned, DueSoon, Mentioned...
  payload   String
  status    String  @default("pending") // pending|sent|failed|read
  createdAt DateTime @default(now())
  sentAt    DateTime?
  readAt    DateTime?
  @@index([orgId, userId, status])
}

model Template { id String @id @default(cuid()); orgId String; key String; channel String; subject String?; body String; locale String?; @@unique([orgId, key, channel, locale]) }

model Rule { id String @id @default(cuid()); orgId String; when String; then String; enabled Boolean @default(true) }
```

---

## 8) Search (Elasticsearch – mapping gợi ý)
```json
{
  "mappings": {
    "properties": {
      "org_id": {"type": "keyword"},
      "type": {"type": "keyword"},
      "title": {"type": "text", "analyzer": "standard"},
      "body": {"type": "text"},
      "labels": {"type": "keyword"},
      "assignee_id": {"type": "keyword"},
      "status": {"type": "keyword"},
      "due_at": {"type": "date"},
      "updated_at": {"type": "date"}
    }
  }
}
```

---

## 9) Audit Log (MySQL – append‑only)
```prisma
model AuditLog {
  id        String   @id @default(cuid())
  orgId     String
  actorId   String
  actorType String   // user|service
  action    String   // task.update, file.share, policy.bind...
  resource  String   // task, file, doc...
  resourceId String
  dataJson  String
  ip        String?
  userAgent String?
  createdAt DateTime @default(now())
  @@index([orgId, resource, resourceId, createdAt])
}
```

---

## 10) Webhooks (MySQL)
```prisma
model WebhookEndpoint { id String @id @default(cuid()); orgId String; url String; secret String; events String; status String @default("active"); createdAt DateTime @default(now()) }
model WebhookDelivery { id String @id @default(cuid()); endpointId String; eventId String; payload String; status String; attempts Int @default(0); lastError String?; nextRetryAt DateTime?; createdAt DateTime @default(now()) }
```

---

## 11) Bảng dùng chung (MySQL)
- `IdempotencyKey(id, org_id, scope, key, created_at, expires_at)` – chống ghi lặp.
- `KVStore(namespace, key, value, version, updated_at)` – cấu hình động có version.
- `Migrations(service, version, applied_at)` – theo dõi phiên bản schema từng service.

---

## 12) Redis keyspace (định ước)
- `sess:{sessionId}` → user_ctx (TTL)
- `task:{org}:{id}` → cache đối tượng
- `locks:{resource}:{id}` → mutex (PX TTL)
- `presence:{org}:{room}` → sets thành viên online
- `rate:{key}` → token bucket
- `stream:{topic}` → Redis Stream nếu cần

---

## 13) ER khái quát & hiệu năng
- **Liên kết**: 
  - Identity: Org 1‑N Member; Org 1‑N Team; Team N‑N User.
  - Task: Org 1‑N Board → List → Task; Task 1‑N Comment/Attachment/Activity/Checklist/Subtask; Task N‑N Label; Task N‑N User (Watcher).
  - Calendar: Event 1‑N Attendee/Reminder.
  - Drive: Folder cây; Folder 1‑N File; File 1‑N FileVersion; Share ↔ (file|folder).
  - Notification: User 1‑N Notification.
- **Indexing**: composite theo truy vấn thực tế; theo dõi bằng EXPLAIN/pt-query-digest.
- **Partitioning**: có thể theo `org_id` cho bảng lớn (Task, AuditLog).
- **Consistency**: FK chọn lọc; optimistic‑lock; outbox/inbox idempotent.
