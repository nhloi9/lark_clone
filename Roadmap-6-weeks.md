# Lark‑clone Roadmap (6 Weeks / ~1.5 months)

**Timeline:** 6 tuần, từ Tuần 1 → Tuần 6  
**Mục tiêu:** Hoàn thiện MVP Lark‑like gồm: Identity, BFF, Task (NestJS), Chat (Go), Doc (Spring stub), Calendar, Drive, Notification, Search, Realtime; Frontend Next.js (App Router) tích hợp đầy đủ; DevOps (CI/CD, monitoring).  
**Nguyên tắc:** Ưu tiên **Task** + **Realtime** + **Identity** + **BFF** trước; các module khác đạt mức MVP đủ demo. Mọi service phát sự kiện Kafka (outbox).

---

## Checklist tổng (MVP Done)
- [ ] Đăng nhập/đăng ký, multi‑tenant org/team, ABAC (read/write) cơ bản
- [ ] Task board (list/kanban), create/update/move, comment, labels, due/reminder
- [ ] Chat kênh & DM tối thiểu, realtime message & read receipt
- [ ] Doc stub: mở/tạo tài liệu, snapshot đơn giản (chưa cần OT hoàn chỉnh)
- [ ] Calendar xem/thêm event, attendee, nhắc nhở cơ bản
- [ ] Drive upload (presigned), xem/thay đổi quyền chia sẻ nội bộ
- [ ] Notifications in‑app (badge, inbox), email mock
- [ ] Search (tasks + messages) qua Elasticsearch
- [ ] Audit log hiển thị theo resource
- [ ] CI/CD + Observability (Prometheus/Grafana, Loki, Sentry), runbook cơ bản

---

## Phân vai (gợi ý)
- **BE‑Nest**: Task, Identity, BFF, Notification, Search adapter
- **BE‑Go**: Realtime Gateway, Chat service, Drive uploader (nếu cần)
- **BE‑Spring**: Doc stub + Calendar service
- **FE**: Next.js App Router, UI/UX, GraphQL gateway client, uploads, SSE/WS
- **DevOps**: IaC/Helm, clusters, pipelines, monitoring
> Solo dev có thể bám theo thứ tự tuần dưới đây.

---

## Tuần 1 — Foundation & Identity/BFF/Task skeleton
**Goals**
- Monorepo scaffold (apps/**), shared packages, codegen, lint/format.
- Identity + BFF + Task (NestJS) khởi tạo; MySQL/Mongo/Redis/Kafka/ES/MinIO qua Docker Compose Dev.
- Frontend Next.js scaffold + auth flow (sign‑in/org switch).

**Backend**
- BFF (NestJS): GraphQL Gateway schema khung; REST pass‑through; JWT guard; rate‑limit Redis.
- Identity (NestJS + MySQL): Org, User, OrgMember, Team, TeamMember, PolicyBinding (rút gọn).
- Task (NestJS + Prisma): schema & migrations; CRUD cơ bản; optimistic lock.
- Infra dev: Docker Compose dịch vụ stateful + seed dữ liệu mẫu.

**Frontend**
- Next.js App Router + shadcn/tailwind + auth pages, org selector.
- Layout tổng: sidebar (Chat/Tasks/Docs/Calendar/Drive), header (search, notifications).

**DevOps/Tooling**
- GitHub Actions: build/test/lint PR; docker build templates.
- Logging (pino/zap), tracing OTEL wiring cơ bản (local).

**Deliverables**
- Repos chạy `docker compose up` + `pnpm dev`/`npm run dev` toàn hệ.
- Đăng nhập vào FE, gọi GraphQL `me`, thấy danh sách tasks trống.

---

## Tuần 2 — Task Service hoàn thiện + Outbox/Kafka + Realtime infra
**Goals**
- Task domain: labels, checklist, comments, attachments (metadata), watchers, sprints/boards/lists.
- Outbox publisher → Kafka `task.events.v1`; Search consumer stub.
- Realtime Gateway (Go) scaffold + room model; WS auth/join/leave.

**Backend**
- Task: endpoints GraphQL/REST + gRPC nội bộ; Idempotency‑Key; versioning; Redis cache + locks.
- Notification stub: lắng `TaskDueSoon` (cron) → tạo in‑app notification.
- Search (adapter): consumer ghi ES chỉ cho Task (title/description/labels).

**Frontend**
- Task UI: board (kanban) + list view; create/edit/move; inline comment drawer.
- WS client: kết nối Realtime, subscribe `task:{id}`, live update status/title.

**DevOps**
- Kafka topics + consumer groups; DLQ basic; dashboards p95 cho Task API.

**Deliverables**
- Kanban hoạt động realtime (move, rename); events xuất hiện trong Kafka; ES có index tasks.

---

## Tuần 3 — Chat MVP + Presence + Notifications in‑app
**Goals**
- Chat service (Go + Mongo): channels (team/group), DM, messages, receipts.
- Realtime: presence (Redis), typing, fan‑out theo room, backpressure.
- Notifications in‑app UI + inbox + badge.

**Backend**
- Chat API: create channel, send message, list messages; receipts read.
- Realtime Gateway: channels `org:{}`, `channel:{}`, `user:{}`; typing/presence; batching writes.
- Notification service (Nest): rules đơn giản (mention → notify), in‑app store.
- BFF resolvers tổng hợp: home feed (tasks due soon + mentions + recent chats).

**Frontend**
- Chat UI: left list (channels/DM), center messages, right info; typing indicator; read receipts.
- Notifications dropdown + page; mark‑as‑read; toasts.

**Deliverables**
- Nhắn tin realtime; badge noti cập nhật; mentions tạo noti và deep‑link vào chat.

---

## Tuần 4 — Drive + Calendar MVP & Email mock
**Goals**
- Drive: upload presigned MinIO, versions, share nội bộ; metadata MySQL.
- Calendar: event CRUD, attendee, reminder (cron) + RRULE libs.
- Email pipeline mock (log hoặc MailHog) cho reminders/mentions.

**Backend**
- Drive service (Go/Nest): presign (PUT), finalize; File/FileVersion/Share/Folder schema.
- Calendar (Spring + MySQL): events/attendees/reminders; iCal RRULE parse.
- Notification: email sender mock; in‑app + email rules.
- BFF: federate Drive/Calendar resolvers.

**Frontend**
- Drive UI: tree + list, preview cơ bản (images), share modal.
- Calendar UI: month/week/day, create event, invite attendees, reminder settings.

**Deliverables**
- Upload file > xem/đổi tên/chia sẻ; Calendar tạo/sửa/xoá, xem free/busy đơn giản; email mock ghi log.

---

## Tuần 5 — Search mở rộng + Doc stub + Audit & Webhooks
**Goals**
- Search: index chat messages + files metadata + calendar titles.
- Doc: tạo/mở tài liệu, snapshot đơn giản; stream ops mock (chưa cần OT đầy đủ).
- Audit Log UI và Webhook endpoints (deliveries + retries).

**Backend**
- Search consumers bổ sung; query BFF hợp nhất.
- Doc (Spring + Mongo): documents + ops collection; snapshot mỗi N ops (fake ops nếu cần demo).
- Audit Log (MySQL append‑only); Webhooks (deliveries with retries & signing).

**Frontend**
- Global search (cmd+k): task/chat/doc/file/event; highlight; filters.
- Doc editor stub: rich‑text basic (Plate.js/TipTap), auto‑save snapshot 5s/lần.
- Audit viewer: filter theo resource; Webhook admin page.

**Deliverables**
- Search đa nguồn; Doc mở/chỉnh sửa cơ bản (1 user); Audit list/chi tiết; Webhook test bằng ngrok/mock server.

---

## Tuần 6 — Hardening, Perf, UAT & Launch
**Goals**
- Ổn định, tối ưu, test, tài liệu hoá; demo scenario end‑to‑end.
- Perf: p95 targets; caching; N+1 audits; backpressure tuning.

**Backend**
- Rate limiting tinh chỉnh (org/user); circuit breaker BFF; retry policies Kafka.
- Runbooks: Redis failover, Kafka broker down, DB deadlock, WS thundering herd.
- Security: mTLS nội bộ, secrets management tối thiểu, validation cứng input.

**Frontend**
- Polish UX: skeletons, optimistic UI cho Task/Chat, toasts thống nhất.
- Error boundaries; offline toasts; accessibility cơ bản.

**QA/UAT**
- Test ma trận: auth/tenant, permissions, concurrency (WS), retry/outbox.
- Kịch bản demo: Onboarding org→mời team→tạo board→task→chat mention→attach file→calendar invite→noti→search→audit log.

**Deliverables**
- Bản demo ổn định; tài liệu README per service; dashboard Grafana & alerting cơ bản.

---

## Mốc & chấp nhận (Acceptance Criteria)
- **Week 2**: Kanban realtime, events Kafka, ES index tasks.
- **Week 3**: Chat realtime + noti in‑app hoạt động.
- **Week 4**: Drive upload/share + Calendar CRUD + email mock.
- **Week 5**: Search đa nguồn + Doc stub + Audit/Webhooks.
- **Week 6**: Demo E2E + SLO đạt ngưỡng p95 (BFF<120ms, Task read<80ms).

---

## Rủi ro & giảm thiểu
- **Scope creep**: khoá phạm vi MVP; backlog “stretch”.
- **Stateful complexity**: dùng Docker Compose dev; K8s chỉ nếu cần demo production‑like.
- **Realtime scaling**: batch & coalesce; giới hạn fan‑out; TTL presence.
- **DB schema drift**: chạy migrate bắt buộc CI.
- **Search consistency**: outbox/inbox idempotent; reindex script tuần 6.
- **Solo bandwidth**: ưu tiên luồng Task→Chat→Drive/Calendar; Doc chỉ stub.

---

## Stretch (nếu còn thời gian)
- GraphQL Federation hoàn chỉnh; permission service riêng (policy graph);
- Realtime diff patches; web‑push; SSO OAuth; mobile PWA; multi‑region demo.
