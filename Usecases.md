# Lark‑clone — Use Cases (MVP → Stretch)

**Mục tiêu**: Liệt kê các use case cấp sản phẩm cho bản Lark‑like, kèm user story (Given/When/Then), acceptance criteria, events, API endpoints, và độ ưu tiên (MVP/Next/Stretch).  
**Phạm vi**: Identity, BFF, Task, Chat, Doc, Calendar, Drive, Notifications, Search, Realtime, Admin/Audit, Webhooks.

---

## 0) Personas & Bối cảnh
- **Owner/Admin**: tạo tổ chức, mời thành viên, quản trị quyền.
- **Member**: làm việc hàng ngày với Tasks/Chat/Drive/Docs/Calendar.
- **Guest/External** (Next): truy cập một số tài nguyên được chia sẻ.
- **System**: các worker/tác nhân nền (scheduler, indexer, notifier).

**Giả định chung**
- Hệ thống đa tenant qua `org_id`.
- BFF là entry point: GraphQL (chính), REST cho upload/webhook.
- Mọi thay đổi domain phát **Kafka events** qua Outbox.

**Định dạng acceptance chung**
- **Given** trạng thái ban đầu, **When** hành động, **Then** kết quả dự kiến.
- API chạm: GraphQL/REST/gRPC; Event phát/nhận; Cache/Realtime cập nhật.

**Ưu tiên**
- `MVP` = cần có trong 6 tuần.
- `Next` = ngay sau MVP (8–12 tuần).
- `Stretch` = nâng cao/chuyên sâu.

---

## 1) Identity & Access (MVP)
### UC‑ID‑01: Đăng nhập / đăng ký
**Mô tả**: Người dùng đăng ký bằng email + mật khẩu (hoặc magic‑link), tạo org mặc định.  
**Given** chưa có tài khoản, **When** nhập email/mật khẩu, **Then** tạo `User`, phát `UserCreated`, cấp JWT, tạo `Org` + `OrgMember(owner)`.

**AC**
- [ ] Email duy nhất; mật khẩu hash (argon2/bcrypt).
- [ ] JWT chứa `user_id`, `org_id`, `roles`.
- [ ] Rate limit 5/min/IP (BFF).

**API**: `POST /auth/signup`, `POST /auth/login` (REST), `mutation signIn` (GraphQL).  
**Events**: `identity.user.created.v1`.  
**Priority**: MVP.

### UC‑ID‑02: Mời thành viên vào org
**Given** Owner ở org, **When** gửi invite, **Then** tạo `OrgMember(pending)` và gửi email invite.  
**AC**: token 72h, chỉ Owner/Admin, audit log ghi.

**API**: `mutation inviteMember(orgId,email,role)`; **Events**: `org.member.invited`.  
**Priority**: MVP.

### UC‑ID‑03: Phân quyền (ABAC rút gọn)
**Given** Member, **When** truy cập tài nguyên, **Then** allow/deny theo `PolicyBinding`/scope.  
**AC**: policy ở BFF, cache 60s, audit decision (debug).  
**Priority**: MVP.

---

## 2) Task Management (MVP)
### UC‑TK‑01: Tạo task
**Given** user trong org, **When** create task với `title`, **Then** ghi Task, phát `TaskCreated`, cache invalidate, realtime fan‑out `task:list`/`board`.

**AC**
- [ ] Title bắt buộc, length ≤ 255.
- [ ] Optimistic UI (FE), server tăng `version`.
- [ ] Idempotency‑Key (10 phút).

**API**: `mutation createTask(input)`; REST `POST /tasks`.  
**Events**: `task.created`.  
**Priority**: MVP.

### UC‑TK‑02: Sửa thuộc tính task (status/assignee/due)
**Given** task tồn tại, **When** update, **Then** lưu + phát `TaskUpdated` + Activity log + noti nếu `assignee` đổi.

**AC**
- [ ] Optimistic locking qua `version`.
- [ ] Activity tạo bản ghi đầy đủ diff tối thiểu (field, old→new).

**API**: `mutation updateTask(id,input,version)`; **Events**: `task.updated`.  
**Priority**: MVP.

### UC‑TK‑03: Kéo thả task giữa các list/board (Kanban)
**AC**
- [ ] Chặn race bằng lock Redis khi reorder.
- [ ] Live update cho các client trong board.

**API**: `mutation moveTask(id,listId,order,version)`; **Events**: `task.moved`.  
**Priority**: MVP.

### UC‑TK‑04: Comment & Mentions
**AC**
- [ ] Notify @mentions (in‑app); highlight context.  
**API**: `mutation addComment(taskId,body)`; **Events**: `task.commented`.  
**Priority**: MVP.

### UC‑TK‑05: Due reminder
**AC**
- [ ] Cron scan, phát `TaskDueSoon`; noti tới assignee/watchers.  
**Priority**: MVP.

---

## 3) Chat (MVP)
### UC‑CH‑01: Tạo kênh nhóm / DM
**AC**: chỉ mời người trong org; DM auto‑create khi nhắn lần đầu.  
**API**: `mutation createChannel`, `mutation openDM(userId)`; **Events**: `chat.channel.created`.  
**Priority**: MVP.

### UC‑CH‑02: Gửi tin nhắn + realtime
**AC**
- [ ] Fan‑out WS cho các thành viên; lưu Mongo append‑only.
- [ ] Read receipt khi mở channel.  
**API**: `mutation sendMessage(channelId,body)`; **Events**: `chat.message.sent`, `chat.message.read`.  
**Priority**: MVP.

### UC‑CH‑03: Typing & presence
**API**: WS events `typing:start/stop`, presence Redis (TTL).  
**Priority**: MVP.

---

## 4) Drive (MVP)
### UC‑DR‑01: Upload file (presigned)
**AC**
- [ ] Presign PUT (5 phút), finalize ghi metadata, version=1.
- [ ] Quota org (Next).  
**API**: `mutation createUploadSession`, `mutation finalizeUpload(sessionId)`; **Events**: `drive.file.created`.  
**Priority**: MVP.

### UC‑DR‑02: Chia sẻ nội bộ
**AC**: assign role viewer/editor tới user/team; audit.  
**API**: `mutation share(resource,id,subject,role)`; **Priority**: MVP.

---

## 5) Calendar (MVP)
### UC‑CA‑01: Tạo/sửa/xoá sự kiện
**AC**: RRULE (tuần 4), reminder (email mock/in‑app).  
**API**: `mutation createEvent`, `updateEvent`; **Events**: `calendar.event.created`.  
**Priority**: MVP.

### UC‑CA‑02: Mời người tham dự & RSVP
**AC**: attendee list, rsvp update, noti.  
**Priority**: MVP.

---

## 6) Doc (MVP Stub → Next)
### UC‑DC‑01: Tạo tài liệu & lưu snapshot
**AC**
- [ ] Lưu snapshot 5s/lần hoặc onBlur.
- [ ] Chưa cần OT/CRDT (Next).  
**API**: `mutation createDoc`, `mutation saveSnapshot(docId,content,rev)`; **Events**: `doc.snapshot.saved`.  
**Priority**: MVP (stub).

### UC‑DC‑02 (Next): Cộng tác thời gian thực (OT/CRDT)
**AC**: conflict‑free, order đảm bảo, presence con trỏ.  
**Priority**: Next.

---

## 7) Notifications (MVP)
### UC‑NO‑01: In‑app notifications
**Triggers**: TaskAssigned, DueSoon, Mentioned, CalendarInvite.  
**AC**
- [ ] Dropdown + inbox; mark‑as‑read; badge count realtime.  
**API**: `query notifications`, `mutation readNotification(id)`; **Events**: `notification.created`.  
**Priority**: MVP.

### UC‑NO‑02: Email mock
**AC**: gửi qua MailHog/log; retry + DLQ.  
**Priority**: MVP.

---

## 8) Search (MVP → Next)
### UC‑SE‑01: Tìm kiếm Task
**AC**: filter status/assignee/labels; highlight.  
**API**: `query search(query,type:[task])`; **Events**: indexer tiêu thụ `task.events.v1`.  
**Priority**: MVP.

### UC‑SE‑02 (Next): Tìm chat/file/event/doc
**Priority**: Next.

---

## 9) Realtime (MVP)
### UC‑RT‑01: Join/leave rooms & push events
**Rooms**: `org:{}`, `user:{}`, `channel:{}`, `task:{}`.  
**AC**: auth WS bằng JWT; rejoin khi reconnect; backpressure.  
**Priority**: MVP.

---

## 10) Admin, Audit & Webhooks (MVP → Next)
### UC‑AD‑01: Audit trail theo resource
**AC**: filter theo thời gian/resource; export CSV (Next).  
**Priority**: MVP.

### UC‑WB‑01: Webhook outbound (Next)
**AC**: deliveries, retries, signing secret.  
**Priority**: Next.

---

## 11) Frontend — Flows chính (MVP)
### UC‑FE‑01: Onboarding
**Flow**: Sign‑in → Create/Join Org → Create Team → Invite → Landing dashboard.  
**AC**: lưu last org/team; redirect hợp lý.

### UC‑FE‑02: Task Board
**Flow**: List board → Create task → Drag & drop → Comment → Mention.  
**AC**: realtime reflect; optimistic UI; toasts lỗi.

### UC‑FE‑03: Chat
**Flow**: Open channel → Load history → Typing → Send → Read receipt.  
**AC**: infinite scroll; jump to oldest unread.

### UC‑FE‑04: Drive & Calendar
**Drive**: Upload → Rename → Share.  
**Calendar**: Create → Invite → Reminder → RSVP.

### UC‑FE‑05: Search & Noti
**Search**: Cmd+K → type → results multi‑type.  
**Noti**: Dropdown → Mark as read → Deep link.

---

## 12) Non‑functional Use Cases
### UC‑NF‑01: Observability
**AC**: mỗi request có trace id; metrics p95; logs có org/user (ẩn danh hoá hợp lý).

### UC‑NF‑02: Security
**AC**: JWT validate, input validation, RBAC/ABAC, rate limits, secrets rotation (Next).

### UC‑NF‑03: Performance
**Targets**: BFF p95 < 120ms; Task read p95 < 80ms; Realtime fan‑out < 200ms 99p.

### UC‑NF‑04: Reliability
**AC**: Outbox idempotent; retries; DLQ; reindex script; backup MinIO/DB (Next).

---

## 13) Use Case → API/Events Ma trận (rút gọn)

| UC | API | Event pub/sub | Cache/Realtime | Priority |
|----|-----|----------------|----------------|----------|
| UC‑ID‑01 | `/auth/login` GraphQL `signIn` | `identity.user.created` | session cache | MVP |
| UC‑TK‑01 | `createTask` | `task.created` | cache bust, push `task:list` | MVP |
| UC‑TK‑02 | `updateTask` | `task.updated` | invalidate, push `task:{id}` | MVP |
| UC‑TK‑03 | `moveTask` | `task.moved` | reorder lock + push board | MVP |
| UC‑CH‑02 | `sendMessage` | `chat.message.sent/read` | fan‑out `channel:{id}` | MVP |
| UC‑DR‑01 | `createUploadSession/finalize` | `drive.file.created` | n/a | MVP |
| UC‑CA‑01 | `createEvent` | `calendar.event.created` | noti reminders | MVP |
| UC‑NO‑01 | `notifications` | `notification.created` | badge update | MVP |
| UC‑SE‑01 | `search` | consume `task.events.v1` | n/a | MVP |

---

## 14) Sơ đồ trình tự (ví dụ)

### 14.1 Create Task (BFF ↔ Task ↔ Kafka ↔ Realtime)
```mermaid
sequenceDiagram
  participant FE as Frontend
  participant BFF as BFF Gateway
  participant TASK as Task Service
  participant KAFKA as Kafka
  participant RT as Realtime

  FE->>BFF: GraphQL mutation createTask
  BFF->>TASK: gRPC CreateTask
  TASK->>TASK: DB tx + Outbox.insert(TaskCreated)
  TASK-->>BFF: Task{id,version=1}
  BFF-->>FE: Task{id,version=1}
  TASK->>KAFKA: publish TaskCreated (outbox worker)
  KAFKA->>RT: consume TaskCreated
  RT-->>FE: WS event task.created
```

### 14.2 Send Message (Chat)
```mermaid
sequenceDiagram
  participant FE as Frontend
  participant BFF as BFF Gateway
  participant CHAT as Chat Service
  participant RT as Realtime

  FE->>BFF: GraphQL sendMessage
  BFF->>CHAT: REST/gRPC send
  CHAT->>CHAT: persist message (Mongo)
  CHAT-->>BFF: message{id}
  BFF-->>FE: message{id}
  CHAT-->>RT: emit channel event
  RT-->>FE: WS message
```

---

## 15) Backlog Next/Stretch (chọn lọc)
- SSO (Google/Microsoft), SCIM provision.
- External guest, share public links (Drive).
- Doc CRDT/OT hoàn chỉnh + comments + presence cursors.
- Web‑push; mobile PWA; offline cache.
- Rules engine nâng cao (temporal windows, throttling policies).
- Multi‑region demo; cold‑start index warmers; feature flags platform.

---

## 16) Acceptance Runbook (MVP)
- **Test data**: seed 1 org, 3 users, 2 teams, 3 boards, 20 tasks, 2 channels.
- **Smoke**: sign‑in → create task → move → comment @mention → ws reflect → noti badge.
- **Perf quick‑check**: k6 200 RPS Task read; chat send 50 msgs/s trong 30s → không drop WS.
- **Resilience**: kill Kafka broker 1 → outbox retry < 10s; Redis restart → WS reconnect.

---

_Use cases này dùng kèm **Architecture.md**, **Database-Design.md**, **Roadmap-6-weeks.md** và **Code-Organization.md** để dẫn dắt triển khai._
