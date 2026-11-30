# RideFlow – Hệ thống Gọi xe Phân tán theo Kiến trúc Microservices & Hướng Sự kiện (DS03)

**Bài tập lớn Học phần: Các hệ thống phân tán** · **Học viện Công nghệ Bưu chính Viễn thông (PTIT) – Khoa CNTT 1**
- **Giảng viên hướng dẫn:** TS. Kim Ngọc Bách
- **Lớp học phần:** E23HTTT02 · **Nhóm thực hiện:** Nhóm 11
- **Sinh viên thực hiện:**
  - Nguyễn Minh Đăng – `B23DCDT045`
  - Phạm Hải Long – `B23DCVT258`
  - Lê Nguyên Nhật Minh – `B23DCVT274`

---

## 📄 Báo cáo Bài tập lớn & Tài liệu Dự án

> **[📘 Xem trực tiếp Báo cáo Bài tập lớn (PDF – `docs/report.pdf`)](docs/report.pdf)** *(hiển thị trực tiếp trên GitHub)*
>
> - 📝 Bản nguồn Word: [`docs/BaoCao_BTL_HeThongPhanTan_Nhom11.docx`](docs/BaoCao_BTL_HeThongPhanTan_Nhom11.docx)
> - 📐 Hợp đồng giao thức: [`contracts/openapi/public-api.yaml`](contracts/openapi/public-api.yaml) (OpenAPI 3.0.3) · [`contracts/asyncapi/asyncapi.yaml`](contracts/asyncapi/asyncapi.yaml) (AsyncAPI 3.0.0 – 17 sự kiện)
> - 📋 Tài liệu kế hoạch & quy ước nhóm: [`CONTRIBUTING.md`](CONTRIBUTING.md) · [`docs/plan/implementation-plan.md`](docs/plan/implementation-plan.md) · [`docs/plan/team-split.md`](docs/plan/team-split.md)

### Tóm tắt nội dung Báo cáo (`docs/report.pdf`)

RideFlow mô phỏng nền tảng gọi xe phân tán (Grab/Uber) theo kiến trúc **Microservices** và **Event-Driven Architecture**, gồm **1 API Gateway**, **6 microservice nghiệp vụ độc lập**, **1 thư viện kỹ thuật dùng chung (`rideflow-common`)** và **1 giao diện Demo Client (React + Vite)** có đồ thị luồng sự kiện trực quan theo thời gian thực. Toàn bộ backend phát triển trên **Java 21, Spring Boot 3.3.4, Spring Cloud 2023.0.3**, tuân thủ đồng nhất **kiến trúc Hexagonal 4 lớp** được kiểm chứng tự động bằng **ArchUnit 1.4.0** trên cả 6 dịch vụ.

| Phần trong Báo cáo | Nội dung chính | Đối chiếu Đề tài DS03 |
|---|---|---|
| **Mở đầu & Tóm tắt** | Thông tin nhóm, phân công theo *vertical slice* (19đ/thành viên), tóm tắt kỹ thuật | Mục 1–3 |
| **Chương 1** | Bối cảnh bài toán, yêu cầu chức năng (FR1–FR6), phi chức năng (NFR1–NFR5), đối chiếu 10 tính năng nâng cao | Mục 4, 7.2, 7.3, 7.5 |
| **Chương 2** | Phân tích 7 thách thức phân tán (V1–V7), lựa chọn giải pháp, kiến trúc tổng thể & Hexagonal + ArchUnit | Mục 5–7 |
| **Chương 3** | Thiết kế REST công khai (`/api/**`) & nội bộ (`/internal/**`), Topology RabbitMQ (17 event), máy trạng thái chuyến & Dynamic Pricing, Consul + Tracing | Mục 8–9 |
| **Chương 4** | Phân tầng nhất quán (ACID nội bộ + Eventual Consistency xuyên service), **Atomic SQL Reservation**, **Saga Orchestration**, khử trùng đa tầng | Mục 10 |
| **Chương 5** | **Transactional Outbox** (`SKIP LOCKED`), **Bounded Retry** (`2s → 5s → 10s`) + **DLQ Reprocess**, **Circuit Breaker (Resilience4j)**, phục hồi sự cố & bảo mật chiều sâu | Mục 11–12 |
| **Chương 6 & Phụ lục** | Ánh xạ công nghệ – mã nguồn, Docker Compose & Multi-instance Scaling, **43 lớp test tự động** + **7 kịch bản E2E**, hạn chế & hướng phát triển, lược đồ 6 DB Flyway | Mục 7.4, 13–19 |

---

## 🏗️ Kiến trúc Hệ thống

### Sơ đồ tổng quan

```mermaid
flowchart TB
    UI["🖥️ Demo Client · React + Vite · :5173<br/>Passenger · Driver · Topology Flow · Monitor SSE · Chaos"]
    GW["🚪 API Gateway · :8080<br/>JWT HS256 · X-Correlation-Id · maxSize 64KB · lb:// qua Consul · SSE Tap"]

    subgraph BIZ["6 Microservices nghiệp vụ (Hexagonal + ArchUnit) – mỗi service 1 DB PostgreSQL riêng"]
        direction LR
        USER["👤 user-service<br/>:8081 · rideflow_user"]
        DRIVER["🚗 driver-service<br/>:8082 · rideflow_driver"]
        TRIP["🧾 trip-service<br/>:8083 · rideflow_trip"]
        MATCH["🧭 matching-service<br/>:8084 · rideflow_matching"]
        PAY["💳 payment-service<br/>:8085 · rideflow_payment"]
        NOTI["🔔 notification-service<br/>:8086 · rideflow_notification"]

        TRIP -->|"GET /internal/matching/supply"| MATCH
        MATCH -->|"POST /internal/.../reserve · release (CB)"| DRIVER
        MATCH -->|"POST /internal/.../assign-driver (CB)"| TRIP
    end

    MQ{{"🐇 RabbitMQ 3.13<br/>rideflow.events + DLX rideflow.dlx"}}
    REDIS[("⚡ Redis 7.2 GEO<br/>drivers:available:geo")]
    CONSUL["🧭 Consul 1.19 · :8500<br/>Service Discovery & Health"]
    OBS["🔭 Observability<br/>Jaeger :16686 · Loki/Promtail/Grafana :3000"]

    UI -->|"REST /api/** + SSE"| GW
    GW -->|"lb://<service>"| BIZ
    BIZ -.->|"đăng ký & health 10s"| CONSUL
    GW -.->|"khám phá instance"| CONSUL
    MATCH --- REDIS
    BIZ <-.->|"17 sự kiện AMQP (Outbox/Inbox)"| MQ
    MQ -.->|"monitor.tap.q → SSE"| GW
    BIZ -.->|"OTLP traceId + MDC logs"| OBS
```

* **Đường liền**: Giao tiếp REST đồng bộ (`/api/**` qua Gateway, `/internal/**` nội bộ kèm `Idempotency-Key` và Circuit Breaker).
* **Đường đứt**: Sự kiện bất đồng bộ qua RabbitMQ (`rideflow.events`), khám phá dịch vụ Consul và luồng quan sát OTLP/SSE.

### Trách nhiệm và bất biến dữ liệu từng thành phần

| Thành phần | Cổng / DB | Trách nhiệm cốt lõi | Bất biến dữ liệu sở hữu |
|---|---|---|---|
| `api-gateway` | `:8080` *(không DB)* | Cửa vào duy nhất `/api/**`, xác thực JWT HS256, tước header giả (`X-User-Id`, `X-User-Role`, `X-Driver-Id`), gắn `X-Correlation-Id`, chặn body > 64 KB (`413`), định tuyến `lb://` qua Consul, phát SSE `/api/monitor/events` | Chặn tuyệt đối `/internal/**` từ bên ngoài (`404`) |
| `user-service` | `expose 8081` / `rideflow_user` | Đăng ký (`PASSENGER`/`DRIVER`), đăng nhập, băm mật khẩu BCrypt, cấp JWT HS256 (hạn 8h) | `uq_users_email`; cấm tự đăng ký `ADMIN` |
| `driver-service` | `expose 8082` / `rideflow_driver` | Hồ sơ, trạng thái (`OFFLINE`/`AVAILABLE`/`RESERVED`/`ON_TRIP`), vị trí GPS, **Atomic SQL Reserve/Release**, `DriverReservationSweeper` (lease 90s) | Tại một thời điểm, 1 tài xế thuộc tối đa 1 chuyến |
| `trip-service` | `expose 8083` / `rideflow_trip` | Máy trạng thái chuyến đi (`TripStatus`), tính cước Haversine (`12.000đ + 4.000đ/km`) × **Dynamic Pricing** (`1.00–2.00`), timeout nhận chuyến 60s, lưu `trip_status_history`, phát sự kiện qua Outbox | Chuyển trạng thái hợp lệ theo `TripStatus.NEXT` (sai → `409`) |
| `matching-service` | `expose 8084` / `rideflow_matching` + Redis | Đồng bộ **Redis GEO** (`GEOADD`/`ZREM`/`GEOSEARCH`), API nguồn cung 3 km, **Saga Orchestrator** (`MatchingSagaCoordinator`), bù trừ `COMPENSATED`, `SagaRecoveryJob`, **Resilience4j Circuit Breaker** | Mỗi chuyến đi có tối đa 1 Saga (`uq_saga_trip`) |
| `payment-service` | `expose 8085` / `rideflow_payment` | Tiêu thụ `trip.completed` qua Inbox, giả lập cổng thanh toán, phát `payment.succeeded` / `payment.failed` qua Outbox | Mỗi chuyến chỉ thu tiền đúng 1 lần (`uq_payment_trip`) |
| `notification-service` | `expose 8086` / `rideflow_notification` | Gửi thông báo cho khách & tài xế; thử lại có giới hạn `2s → 5s → 10s` → `.dlq`; API đẩy xử lý lại DLQ (`reprocess`) | Mỗi cặp `(event_id, consumer)` chỉ xử lý đúng 1 lần |
| `rideflow-common` | Thư viện JAR | `EventEnvelope`, `OutboxWriter`/`OutboxRelay` (`FOR UPDATE SKIP LOCKED`), `InboxGuard`, `CorrelationIdFilter`, `RideflowArchRules`, cấu hình OTLP & AMQP retry chung | Chỉ chứa mã kỹ thuật; không chứa domain dùng chung |

---

## ⚙️ Các Cơ chế Phân tán Cốt lõi & 10 Tính năng Nâng cao (Mục 7.5)

| Cơ chế / Tính năng | Lớp / Cấu hình tiêu biểu trong mã nguồn | Điểm hiện thực nổi bật |
|---|---|---|
| **Atomic SQL Reservation** | `DriverJpaRepository.atomicReserve`, `DriverCommands` | `UPDATE drivers SET status='RESERVED'... WHERE id=:id AND status='AVAILABLE'` (khóa dòng PostgreSQL, thua → `409 Conflict`) + `DriverReservationSweeper` nhả quá hạn lease 90s |
| **Saga Orchestration & Compensation** | `MatchingSagaCoordinator`, `SagaRecoveryJob`, `DriverRejectedListener` | Commit trạng thái vào `matching_sagas` trước mỗi bước REST; lỗi gán chuyến → `COMPENSATING` → `release` tài xế → `COMPENSATED` + phát `trip.no-driver`; tự phục hồi khi crash |
| **Transactional Outbox & Inbox** | `OutboxWriter`, `OutboxRelay`, `InboxGuard` (`rideflow-common`) | Ghi `outbox_event` cùng giao dịch nghiệp vụ, quét mỗi 500ms với `FOR UPDATE SKIP LOCKED`; khử trùng consumer bằng `INSERT INTO inbox_event ... ON CONFLICT DO NOTHING` |
| **Idempotency đa tầng** | `idempotency_record`, `uq_saga_trip`, `uq_payment_trip` | `Idempotency-Key` trên `POST /api/trips` và toàn bộ lệnh `/internal/**` (`/reserve`, `/release`, `/assign-driver`) lưu kèm `status_code` & `response_body` |
| **Bounded Retry & DLQ Reprocess** | `rideflow-common.yml`, `RideflowMessaging`, `NotificationDlqController` | Spring AMQP retry tối đa 4 lần (`2s → 5s → 10s`, `default-requeue-rejected=false`) → `rideflow.dlx` → `<queue>.dlq`; API `POST /api/notifications/dlq/reprocess` |
| **1–4. Gateway, Outbox, Compose, SSE UI** | `api-gateway`, `deploy/docker-compose.yml`, `src/demo-client` | 1 Dockerfile multi-stage chung; Demo Client hiển thị đồ thị Topology động + bảng Monitor SSE thời gian thực |
| **5. Redis GEO Projection** | `RedisDriverLocator`, `DriverProjectionListener` | Cập nhật `drivers:available:geo` theo sự kiện `driver.*`; truy vấn `GEOSEARCH` tìm 5 ứng viên gần nhất |
| **6. Consul Service Discovery** | `rideflow-common.yml`, `api-gateway/application.yml` | Instance ID ngẫu nhiên `${spring.application.name}-${random.uuid}`, health check 10s, định tuyến cân bằng tải `lb://<service>` |
| **7. Dynamic Pricing (Surge)** | `Fare`, `SurgePricing`, `InternalMatchingSupplyController` | Hệ số `clamp(chuyến chờ / tài xế rảnh trong 3 km, 1.00, 2.00)`, tự động hạ cấp mềm về `1.00` nếu lỗi mạng |
| **8. Resilience4j Circuit Breaker** | `HttpDriverServiceClient`, `HttpTripServiceClient`, `matching/application.yml` | `slidingWindowSize=5`, `minimumNumberOfCalls=3`, `failureRateThreshold=50%`, `waitDurationInOpenState=5s`, tự chuyển `HALF_OPEN` |
| **9. Multi-instance Scaling** | `scripts/scale.sh`, `expose` cổng nội bộ | Scale song song nhiều bản sao `matching-service` & `trip-service` không trùng lặp nhờ Competing Consumers + `SKIP LOCKED` + `UNIQUE(trip_id)` |
| **10. Distributed Tracing & Logging** | Jaeger (`:16686`), `deploy/observability/` (Loki/Promtail/Grafana `:3000`) | Micrometer OpenTelemetry nối liền `traceId` và `X-Correlation-Id` xuyên suốt REST + RabbitMQ + MDC log |

### Luồng chính: Đặt xe → Saga ghép tài xế → Chạy chuyến → Thanh toán

```mermaid
sequenceDiagram
    autonumber
    actor P as Hành khách
    actor Dr as Tài xế
    participant GW as API Gateway
    participant T as trip-service
    participant M as matching-service
    participant R as Redis GEO
    participant D as driver-service
    participant Pay as payment-service
    participant N as notification-service

    P->>GW: POST /api/trips (JWT + Idempotency-Key)
    GW->>T: Chuyển tiếp kèm X-User-Id (lb://trip-service)
    T->>M: GET /internal/matching/supply (bán kính 3 km)
    M-->>T: Số tài xế rảnh → tính cước Haversine × surge
    T-)M: trip.created (qua Transactional Outbox)
    M->>R: GEOSEARCH tìm tối đa 5 tài xế gần nhất
    M->>D: POST /internal/drivers/{id}/reserve (Atomic SQL, lease 90s)
    alt Tranh chấp đồng thời (tài xế vừa bị chuyến khác giữ)
        D-->>M: 409 Conflict → thử ứng viên kế tiếp
    end
    M->>T: POST /internal/trips/{id}/assign-driver
    alt Gán chuyến thất bại (503 / Circuit Breaker OPEN)
        M->>D: POST /internal/drivers/{id}/release (Saga Compensation)
        M-)T: trip.no-driver → đóng chuyến NO_DRIVER
    end
    T-)N: trip.driver-assigned → thông báo khách & tài xế
    Dr->>GW: POST /api/trips/{id}/accept → arrive → start → complete
    GW->>T: Chuyển trạng thái ACCEPTED → ARRIVED → IN_PROGRESS → COMPLETED
    T-)Pay: trip.completed
    T-)D: trip.completed → trả tài xế về AVAILABLE
    Pay-)T: payment.succeeded → chuyến PAID
    Pay-)N: Thông báo thanh toán thành công
```

---

## 📂 Cấu trúc Repository

```text
Prj-HeThongPhanTan-Nhom11/
├── README.md                                  # Tổng quan, kiến trúc, hướng dẫn chạy, kiểm thử & liên kết báo cáo
├── CONTRIBUTING.md                            # Quy ước kiến trúc (R0–R9), quy trình Git & checklist review
├── .env.example                               # Mẫu biến môi trường (copy thành .env trước khi chạy)
├── pom.xml                                    # Maven multi-module gốc (Java 21, Spring Boot 3.3.4, 8 module)
├── mvnw, mvnw.cmd, .mvn/                      # Maven Wrapper
├── .github/workflows/ci.yml                   # GitHub Actions CI: ./mvnw verify + npm build
│
├── docs/                                      # ── BÁO CÁO & TÀI LIỆU ──
│   ├── report.pdf                             # Báo cáo Bài tập lớn chính thức (PDF, 38 trang)
│   ├── BaoCao_BTL_HeThongPhanTan_Nhom11.docx  # Bản nguồn Word của Báo cáo Bài tập lớn
│   └── plan/                                  # Kế hoạch triển khai, phân công nhóm & quy trình làm việc
│
├── contracts/                                 # ── HỢP ĐỒNG GIAO THỨC ──
│   ├── openapi/public-api.yaml                # Đặc tả REST API công khai (OpenAPI 3.0.3)
│   └── asyncapi/asyncapi.yaml                 # Đặc tả 17 sự kiện bất đồng bộ (AsyncAPI 3.0.0)
│
├── src/                                       # ── MÃ NGUỒN ──
│   ├── libs/rideflow-common/                  # EventEnvelope, Outbox/Inbox, CorrelationId, Retry/DLQ, ArchUnit
│   ├── services/
│   │   ├── api-gateway/                       # :8080 – JWT, RequestSize 64KB, Consul lb://, SSE Event Tap
│   │   ├── user-service/                      # :8081 – Đăng ký/đăng nhập, BCrypt, JWT HS256
│   │   ├── driver-service/                    # :8082 – Trạng thái/GPS, Atomic SQL Reserve, Lease Sweeper 90s
│   │   ├── trip-service/                      # :8083 – Vòng đời chuyến, Haversine + Dynamic Pricing
│   │   ├── matching-service/                  # :8084 – Redis GEO, Saga Orchestrator, Compensation, Circuit Breaker
│   │   ├── payment-service/                   # :8085 – Thanh toán mô phỏng (idempotent theo trip_id)
│   │   └── notification-service/              # :8086 – Thông báo khách/tài xế, Retry 2s/5s/10s → DLQ Reprocess
│   └── demo-client/                           # :5173 – Giao diện React + Vite (Passenger, Driver, Flow, Monitor, Chaos)
│
├── deploy/                                    # ── TRIỂN KHAI HẠ TẦNG ──
│   ├── docker-compose.yml                     # Cụm Docker Compose (Postgres, RabbitMQ, Redis, Consul, Jaeger + 7 app)
│   ├── Dockerfile                             # Multi-stage Dockerfile dùng chung cho cả 7 service Java
│   ├── postgres/init-databases.sql            # Khởi tạo 6 database PostgreSQL độc lập (rideflow_*)
│   └── observability/                         # Cấu hình Loki, Promtail và Grafana Dashboard (profile observability)
│
├── scripts/                                   # start.sh, compose.sh, fault.sh (tiêm lỗi), scale.sh, load.sh (đo tải)
└── tests/e2e/                                 # Kịch bản kiểm thử E2E: regression, flow-a/b/c/e/restart, cc2-assign, a3
```

Mỗi microservice nghiệp vụ đều tuân thủ cùng một cấu trúc **Hexagonal Architecture 4 lớp** (được kiểm tra tự động bởi `ArchitectureTest` khi chạy `./mvnw verify`):
* `domain/` — Thực thể và quy tắc nghiệp vụ Java thuần (không phụ thuộc Spring/JPA/AMQP).
* `application/` — Các use case điều phối và interface `port/out/`.
* `adapter/` — `in/web` (REST Controller), `in/messaging` (RabbitMQ Listener + `InboxGuard`), `in/scheduler`, `out/persistence` (JPA + Flyway), `out/http` (REST Client + Circuit Breaker), `out/redis`.
* `infrastructure/` — Cấu hình bean Spring, queue, bảo mật.

---

## 🚀 Hướng dẫn Cài đặt & Chạy Hệ thống

### Yêu cầu môi trường
* **Docker Desktop** (đang chạy), **Git Bash** (trên Windows) hoặc **Bash** (Linux/macOS), **Node.js 18+**.
* *(Tùy chọn)* **JDK 21+** nếu muốn chạy `./mvnw verify` trực tiếp ngoài Docker.

### Khởi chạy nhanh toàn bộ hệ thống

```bash
# 1. Tạo tệp cấu hình môi trường (đảm bảo JWT_SECRET >= 32 ký tự)
cp .env.example .env

# 2. Build và khởi chạy hạ tầng + 7 service Java (tự động chờ tới khi toàn bộ báo UP)
bash scripts/start.sh

# 3. (Tùy chọn) Bật thêm cụm gom log tập trung Loki + Promtail + Grafana (:3000)
docker compose --env-file .env -f deploy/docker-compose.yml --profile observability up -d

# 4. Khởi chạy giao diện Demo Client tại http://localhost:5173
cd src/demo-client && npm install && npm run dev
```

### Các cổng truy cập

| Giao diện / Dịch vụ | Địa chỉ | Ghi chú |
|---|---|---|
| **Demo Client UI** | http://localhost:5173 | Giao diện Hành khách, Tài xế, Đồ thị luồng & Kịch bản lỗi |
| **API Gateway & Health** | http://localhost:8080/api/monitor/health | Trạng thái tổng hợp của 6 microservice qua Consul |
| **Consul UI** | http://localhost:8500 | Danh sách instance đăng ký & trạng thái health check |
| **RabbitMQ Management** | http://localhost:15672 | Đăng nhập theo `RABBITMQ_USERNAME` / `RABBITMQ_PASSWORD` trong `.env` |
| **Jaeger Tracing UI** | http://localhost:16686 | Tra cứu trace phân tán xuyên REST + RabbitMQ |
| **Grafana Dashboard** | http://localhost:3000 | Khi bật `--profile observability` (lọc log theo `correlationId` / `traceId`) |

* Dừng toàn bộ hệ thống: `bash scripts/compose.sh down` *(thêm `-v` nếu muốn xóa sạch dữ liệu volume)*.

---

## 🧪 Kiểm thử Tự động, E2E & Mở rộng Đa bản sao

Dự án bao gồm **43 lớp kiểm thử tự động** (JUnit 5, ArchUnit, Testcontainers PostgreSQL/Redis thật) trên cả 8 module Java và **bộ kịch bản E2E** chạy trực tiếp qua API Gateway:

```bash
# 1. Chạy toàn bộ 43 lớp unit/integration/concurrency test + kiểm tra kiến trúc ArchUnit
./mvnw verify          # Trên Windows CMD/PowerShell: .\mvnw.cmd verify

# 2. Chạy bộ kiểm thử E2E trên cụm Docker Compose đang chạy
bash tests/e2e/regression.sh
bash tests/e2e/flow-a.sh
bash tests/e2e/flow-b.sh
bash tests/e2e/cc2-assign.sh
bash tests/e2e/flow-c.sh
bash tests/e2e/flow-e.sh
bash tests/e2e/flow-restart.sh
bash tests/e2e/a3-payment-events.sh

# 3. Kiểm chứng mở rộng ngang (scale 2 matching-service + 2 trip-service) & đo tải
bash scripts/scale.sh 2 2
bash scripts/load.sh 10 50
```

---

## 🎬 7 Kịch bản Trình diễn Bắt buộc (Mục 7.4)

Tài khoản seed sẵn để demo trên giao diện (mật khẩu chung `demo1234`):
* **Hành khách:** `passenger1@rideflow.demo`, `passenger2@rideflow.demo`
* **Tài xế:** `driver1@rideflow.demo` (`D01`), `driver2@rideflow.demo` (`D02`), `driver3@rideflow.demo` (`D03`)

| # | Kịch bản trình diễn | Thao tác trên Demo UI / Script | Kết quả kiểm chứng |
|---|---|---|---|
| **1** | Khởi động dịch vụ độc lập & Tài xế Online | `bash scripts/compose.sh up -d <svc>`; bảng **Driver** đăng nhập `driver1` → bật **Online** + cập nhật GPS | 6 service báo `UP` trên thanh trạng thái & Consul (`:8500`); `D01` chuyển sang `AVAILABLE` trên Redis GEO |
| **2** | Luồng đặt xe trọn vẹn (**Flow A**) | Bảng **Passenger** bấm **Đặt xe** → bảng **Driver** bấm **Accept → Arrive → Start → Complete** *(hoặc `bash tests/e2e/flow-a.sh`)* | Chuyến đi qua đủ trạng thái tới `PAID`; hiển thị cước Haversine × surge; gửi thông báo cho 2 bên; `D01` về lại `AVAILABLE` |
| **3** | Hai khách đặt cùng lúc tranh 1 tài xế (**Flow B**) | Chỉ để `D01` Online → bấm nút **Đặt 2 chuyến cùng lúc** ở mục Flow B *(hoặc `bash tests/e2e/flow-b.sh`)* | Nhờ **Atomic SQL Reservation**, đúng 1 chuyến giữ được `D01` (`DRIVER_ASSIGNED`), chuyến còn lại nhận `409` → `NO_DRIVER`, không gán trùng |
| **4** | Tắt dịch vụ giữa luồng & Phục hồi (**Restart**) | `bash scripts/fault.sh kill payment-service` trước khi Complete → bật lại bằng `start` *(hoặc `bash tests/e2e/flow-restart.sh`)* | Chuyến giữ ở `COMPLETED`, sự kiện chờ bền vững trong queue durable; khi `payment-service` bật lại tự xử lý lên `PAID` |
| **5** | Retry có giới hạn → DLQ → Reprocess (**Flow C**) | Đặt tỉ lệ lỗi `notification` = `1` → tạo sự kiện → chờ retry `2s → 5s → 10s` → tắt lỗi (`0`) → bấm **Đẩy lại DLQ** *(hoặc `bash tests/e2e/flow-c.sh`)* | Tin lỗi đi vào `.dlq` (hiển thị bộ đếm DLQ trên UI); sau khi bấm Reprocess, DLQ về `0` và thông báo chuyển `SENT` |
| **6** | Sự kiện trùng lặp chỉ xử lý 1 lần (**Flow D**) | Bấm nút **Gửi lại** trên một sự kiện ở bảng Events *(cùng `eventId`)* | `InboxGuard` chặn sự kiện trùng tại bảng `inbox_event`, không sinh bản ghi thanh toán hoặc thông báo thứ hai |
| **7** | Lỗi gán chuyến → Bù trừ Saga (**Flow E**) | Bật **Bật lỗi assign** ở mục Flow E → khách bấm **Đặt xe** *(hoặc `bash tests/e2e/flow-e.sh`)* | Saga giữ được `D01` nhưng gán vào `trip-service` lỗi (`503`) → tự động chạy `COMPENSATING`, nhả `D01` về `AVAILABLE`, đóng chuyến `NO_DRIVER`, kết thúc `COMPENSATED` |

---

## 👥 Phân công Thành viên Nhóm 11

Mỗi thành viên phụ trách trọn vẹn một lát cắt dọc (*vertical slice*: Domain → API/Messaging → Persistence → Kiểm thử → Tính năng nâng cao mục 7.5):

| STT | Thành viên | MSSV | Dịch vụ & Tính năng nâng cao (7.5) phụ trách | Kịch bản Demo |
|---|---|---|---|---|
| **1** | **Nguyễn Minh Đăng** (A) | `B23DCDT045` | `user-service`, `trip-service` (máy trạng thái vòng đời, tính cước Haversine, Outbox, assign idempotent), xác thực JWT tại `api-gateway`, Passenger Panel. **Nâng cao 7.5:** Consul Service Discovery (`lb://`), Dynamic Pricing (`surge 1.00–2.00`). | Flow A, Flow E *(trip)* |
| **2** | **Phạm Hải Long** (B) | `B23DCVT258` | `driver-service` (Atomic SQL Reservation, Lease Sweeper 90s), `matching-service` (Saga Orchestrator, Compensation, `SagaRecoveryJob`, Reject flow), Driver Panel, tổng hợp Báo cáo (`docs/report.pdf`). **Nâng cao 7.5:** Circuit Breaker (Resilience4j), Multi-instance Scaling. | Flow B, Flow E *(saga)* |
| **3** | **Lê Nguyên Nhật Minh** (C) | `B23DCVT274` | `payment-service`, `notification-service` (Bounded Retry → DLQ, Reprocess), Redis GEO Projection trong `matching-service`, GitHub Actions CI, Monitor & Chaos Panel, kịch bản đo tải. **Nâng cao 7.5:** Distributed Tracing (Jaeger), Centralized Logging (Loki/Promtail/Grafana). | Flow C, Flow D, Restart |

---

## 📚 Công nghệ Sử dụng

* **Backend & Gateway:** Java 21, Spring Boot 3.3.4, Spring Cloud 2023.0.3 (Gateway, Consul Discovery, LoadBalancer, CircuitBreaker Resilience4j), Spring Data JPA, Spring AMQP, JJWT 0.12.6.
* **Cơ sở dữ liệu & Hạ tầng:** PostgreSQL 16, Flyway, RabbitMQ 3.13, Redis 7.2 (Geospatial), HashiCorp Consul 1.19.
* **Quan sát & Kiểm thử:** Micrometer Tracing + OpenTelemetry, Jaeger 1.57, Grafana Loki 3.0, Promtail 3.0, Grafana 11.0, JUnit 5, ArchUnit 1.4.0, Testcontainers 1.21.4.
* **Frontend:** React 18, Vite 5, Server-Sent Events (SSE).
