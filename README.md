# Hệ thống Đăng ký Học phần Trực tuyến

Dự án Bài tập lớn cuối kỳ xây dựng hệ thống hỗ trợ sinh viên tra cứu, đăng ký, quản lý học phần và theo dõi học phí trên nền tảng Web chịu tải đột biến (*Spike Load*). Quản trị viên có thể quản lý lớp học phần, điều chỉnh sĩ số, đóng/mở cổng đăng ký và trực tiếp kích hoạt/phân tích số liệu kiểm thử tải trên giao diện.

Hệ thống tập trung giải quyết triệt để bài toán hàng nghìn sinh viên đồng thời tranh chấp các lớp học phần có số chỗ giới hạn, bảo đảm tính toàn vẹn dữ liệu tuyệt đối (chống *Overbooking* bằng khóa bi quan `SELECT ... FOR UPDATE`, *Partial Unique Index*) và chống gửi lặp yêu cầu (*Idempotency-Key* kết hợp khóa tư vấn `pg_advisory_xact_lock`).

---

## 1. Thông tin Nhóm, Thành viên & Phân công Nhiệm vụ

### 1.1. Thông tin chung

| Thông tin | Nội dung |
|---|---|
| **Cơ sở đào tạo** | Học viện Công nghệ Bưu chính Viễn thông (PTIT) |
| **Môn học** | Nhập môn Công nghệ nền tảng |
| **Lớp học phần** | `RIPT1304-20261-02` |
| **Giảng viên hướng dẫn** | Thầy **Nguyễn Xuân Dũng** |
| **Nhóm thực hiện** | **Nhóm 11B** |
| **Tên đề tài** | Hệ thống Đăng ký Học phần Trực tuyến |
| **Năm thực hiện** | Hà Nội – 2026 |

### 1.2. Danh sách thành viên, Công việc phụ trách & Sản phẩm cá nhân

#### 1. Thành viên 1 — Kiến trúc, hạ tầng và vận hành
- **Họ và tên:** Đặng Hoàng Long
- **Mã sinh viên:** `B24DCCC183`
- **Công việc phụ trách:**
  - Phân tích bài toán, phạm vi và các yêu cầu của hệ thống đăng ký học phần cho 3.000 sinh viên.
  - Vẽ sơ đồ kiến trúc và luồng xử lý từ khi sinh viên gửi yêu cầu đến khi nhận kết quả.
  - Phối hợp với thành viên 2 mô tả cách máy chủ xử lý nhiều yêu cầu đồng thời, các bước truy cập cơ sở dữ liệu và các vị trí phải chờ.
  - Xây dựng ít nhất 2 kịch bản tải, nêu rõ giả định, phép tính và mức độ tập trung yêu cầu đầu giờ.
  - Phân tích vai trò của CPU, RAM, hệ điều hành, mạng và ổ đĩa; xác định các điểm có thể gây nghẽn.
  - Ghi lại cấu hình môi trường thử nghiệm và xác định các chỉ số giám sát: CPU, RAM, thời gian phản hồi, lỗi và kết nối cơ sở dữ liệu.
  - Chủ trì chuẩn bị và thực hiện sao lưu, khôi phục với sự hỗ trợ của thành viên 2.
  - Đề xuất chia khung giờ hoặc xếp hàng (Redis Waiting Room); cùng nhóm phân tích giới hạn suy rộng kết quả thử nghiệm tới 3.000 sinh viên.
  - Viết phần thiết kế, hạ tầng và vận hành (Phần 1, 2, 7.3, 8); tổng hợp hồ sơ chung ở đầu tài liệu và ghép báo cáo.
- **Sản phẩm cá nhân:**
  - Sơ đồ kiến trúc phân tầng và luồng xử lý end-to-end.
  - Bảng tính ít nhất 2 kịch bản tải.
  - Bảng mô tả cấu hình hạ tầng ([compose.dev.yml](compose.dev.yml)) và phân tích điểm nghẽn.
  - Hướng dẫn, minh chứng sao lưu và khôi phục CSDL (`pg_dump` / `pg_restore` — Mục 8.5) và script điều phối đo tải `k6` ([run_k6_loadtest.ps1](run_k6_loadtest.ps1), [infra/k6/register_loadtest.js](infra/k6/register_loadtest.js)).
  - Phần báo cáo về hạ tầng, giám sát và chống quá tải ([backend/app/services/queue_service.py](backend/app/services/queue_service.py)).

#### 2. Thành viên 2 — Dịch vụ đăng ký và cơ sở dữ liệu
- **Họ và tên:** Nguyễn Quang Tuấn Anh
- **Mã sinh viên:** `B24DCCC021`
- **Công việc phụ trách:**
  - Thiết kế và tạo các bảng dữ liệu: sinh viên (`users`), lớp học phần (`course_classes`), đăng ký (`registrations`) cùng các bảng nghiệp vụ liên quan (11 nhóm bảng / 13 bảng vật lý).
  - Cấu hình kết nối (`psycopg_pool.ConnectionPool`) giữa dịch vụ FastAPI và cơ sở dữ liệu PostgreSQL 16.
  - Xây dựng API xem thông tin học phần, số chỗ còn lại và đăng ký / hủy đăng ký học phần.
  - Sử dụng giao dịch ACID để việc thêm đăng ký và giảm số chỗ được thực hiện nhất quán.
  - Áp dụng khóa bản ghi (`SELECT ... FOR UPDATE`) và cập nhật có điều kiện để ngăn vượt chỉ tiêu khi nhiều yêu cầu tranh chỗ cuối.
  - Thiết lập ràng buộc chống đăng ký trùng (`Partial Unique Index: uq_registrations_active_user_class`) đối với cùng sinh viên trong cùng lớp học phần.
  - Xử lý yêu cầu gửi lại (`Idempotency-Key` + `pg_advisory_xact_lock`); bảo đảm không tạo thêm đăng ký và không giảm chỗ lần nữa.
  - Ghi log có cấu trúc kết quả, thời gian xử lý (`latency_ms`) và lỗi; xử lý tự động `ROLLBACK` khi giao dịch thất bại.
  - Hỗ trợ sao lưu, khôi phục, đối soát bất biến CSDL và sửa các lỗi phát hiện trong kiểm thử.
  - Viết hướng dẫn cài đặt, chạy dịch vụ và giải thích cơ chế bảo vệ dữ liệu, phân biệt với việc chỉ tăng CPU (Phần 3, 4, 5, 10).
- **Sản phẩm cá nhân:**
  - Mã nguồn dịch vụ đăng ký và Backend API ([backend/app/](backend/app/)).
  - Mô hình dữ liệu ERD, SQL tạo bảng và ràng buộc ([backend/migrations/001_initial_schema.sql](backend/migrations/001_initial_schema.sql)) cùng công cụ đối soát bất biến ([backend/scripts/check_invariants.py](backend/scripts/check_invariants.py)).
  - Cấu hình mẫu ([backend/.env.example](backend/.env.example)) và hướng dẫn chạy chi tiết ([backend/README.md](backend/README.md)).
  - Log JSON minh họa hoạt động giao dịch, khóa dòng và xử lý lỗi của dịch vụ ([backend/app/core/logging.py](backend/app/core/logging.py)).
  - Phần báo cáo giải thích giao dịch, kiểm soát ghi và chống trùng.

#### 3. Thành viên 3 — Giao diện và công cụ thực nghiệm
- **Họ và tên:** Phạm Hoàng Ngân
- **Mã sinh viên:** `B24DCCC214`
- **Công việc phụ trách:**
  - Xây dựng giao diện Web SPA để đăng nhập tài khoản sinh viên giả lập, xem lớp học phần, số chỗ còn lại và gửi yêu cầu đăng ký.
  - Kết nối giao diện với RESTful API; hiển thị rõ kết quả thành công (`200 REGISTERED`), hết chỗ (`409 CLASS_FULL`), đã đăng ký (`409 ALREADY_REGISTERED`), trùng lịch (`409 SCHEDULE_CONFLICT`) hoặc thiếu tiên quyết.
  - Chuẩn bị dữ liệu 3.000 sinh viên giả lập (`SV0001..SV3000`) và danh mục lớp học phần dùng thử nghiệm.
  - Xây dựng công cụ đưa dữ liệu thử nghiệm về trạng thái ban đầu trước mỗi lượt đo.
  - Chuẩn bị chương trình gửi yêu cầu đồng thời, có thể tùy chỉnh số lượng yêu cầu, số lượng sinh viên và mã yêu cầu (`Idempotency-Key`).
  - Xây dựng chức năng lưu kết quả từng đợt thử nghiệm và xuất dữ liệu ra CSV / JSON / Markdown / HTML.
  - Thiết kế mẫu biên bản kiểm thử và bảng tổng hợp số liệu để cả nhóm sử dụng.
  - Tổng hợp log, ảnh chụp màn hình và số liệu sau các buổi kiểm thử; cùng nhóm lập bảng, biểu đồ Recharts và nhận xét.
  - Viết phần giao diện, công cụ thực nghiệm (Phần 6, 7.1, 7.2, 9.2, 9.3); chủ trì tổng hợp bộ Slide thuyết trình với sự đóng góp của hai thành viên còn lại.
- **Sản phẩm cá nhân:**
  - Mã nguồn giao diện người dùng và Trung tâm kiểm thử ([frontend/src/](frontend/src/), [frontend/README.md](frontend/README.md)).
  - Chương trình tạo 3.000 sinh viên, tiền sinh token và đặt lại dữ liệu thử nghiệm ([backend/scripts/seed.py](backend/scripts/seed.py), [backend/scripts/prepare_tokens.py](backend/scripts/prepare_tokens.py), [backend/scripts/reset_lab.py](backend/scripts/reset_lab.py)).
  - Công cụ gửi yêu cầu đồng thời và xuất kết quả ([backend/scripts/run_loadtest_csv.py](backend/scripts/run_loadtest_csv.py), [backend/scripts/run_kt1_kt2_kt3.py](backend/scripts/run_kt1_kt2_kt3.py)).
  - Mẫu biên bản kiểm thử và bảng tổng hợp kết quả ([frontend/kt1_kt2_kt3_results.csv](frontend/kt1_kt2_kt3_results.csv), [frontend/sample-load-test-results.csv](frontend/sample-load-test-results.csv), [frontend/kt_detailed_report.json](frontend/kt_detailed_report.json), [frontend/loadtest_detailed_report.json](frontend/loadtest_detailed_report.json)).
  - Phần báo cáo về giao diện, công cụ thực nghiệm và bộ Slide bảo vệ đồ án.

### 1.3. Ma trận luân phiên vai trò kiểm thử thực nghiệm

Để bảo đảm tính khách quan và kiểm tra chéo, 03 thành viên luân phiên đảm nhận 3 vai trò trong các đợt thực nghiệm:

| Nội dung thử nghiệm | Người chạy thử (*Runner*) | Người kiểm tra dữ liệu (*Database Auditor*) | Người quan sát & ghi nhận (*Logger*) |
|---|---|---|---|
| **KT1** (Đăng ký 1 SV hợp lệ) | Đặng Hoàng Long | Nguyễn Quang Tuấn Anh | Phạm Hoàng Ngân |
| **KT2** (Tranh 1 chỗ cuối cùng) | Nguyễn Quang Tuấn Anh | Phạm Hoàng Ngân | Đặng Hoàng Long |
| **KT3** (Gửi lặp Idempotency) | Phạm Hoàng Ngân | Đặng Hoàng Long | Nguyễn Quang Tuấn Anh |
| **Tải nhẹ** (`10 – 50 VUs`) | Đặng Hoàng Long | Phạm Hoàng Ngân | Nguyễn Quang Tuấn Anh |
| **Tải trung bình** (`100 – 500 VUs`) | Nguyễn Quang Tuấn Anh | Đặng Hoàng Long | Phạm Hoàng Ngân |
| **Tải cao** (`1.000 – 3.000 VUs`) | Phạm Hoàng Ngân | Nguyễn Quang Tuấn Anh | Đặng Hoàng Long |

---

## 2. Giới thiệu Dự án & Quy mô Mô phỏng

### Mục tiêu kỹ thuật cốt lõi

- **Bảo toàn bất biến dữ liệu tuyệt đối (ACID & Data Invariants):** Ngăn chặn 100% tình trạng vượt chỉ tiêu (*Overbooking*); đảm bảo `0 <= remaining_seats <= capacity` và `remaining_seats + COUNT(ACTIVE) == capacity`.
- **Chống gửi lặp yêu cầu (Idempotency):** Bắt buộc header `Idempotency-Key` (UUIDv4) trên mọi API thay đổi trạng thái (`POST /register`, `DELETE /registrations/{id}`, `POST /payments`).
- **Kiểm tra ràng buộc nghiệp vụ thời gian thực:** Chặn thiếu môn tiên quyết (`409 PREREQUISITE_NOT_MET`), chặn trùng lịch học theo thứ/tiết (`409 SCHEDULE_CONFLICT`), chặn đăng ký trùng lớp (`409 ALREADY_REGISTERED`) và đồng bộ trạng thái học phí mô phỏng.
- **Điều tiết lưu lượng & Đăng nhập tập trung:** Tích hợp tùy chọn hàng đợi ảo Redis Waiting Room (`QUEUE_ENABLED`) và xác thực SSO qua Keycloak OIDC + PKCE `S256` (`SSO_ENABLED`).

### Đối tượng sử dụng & Chức năng chính

| Đối tượng | Chức năng chính |
|---|---|
| **Sinh viên** (`STUDENT`) | Đăng nhập (mật khẩu hoặc SSO Keycloak), xem Dashboard học tập & học phí, tìm kiếm/lọc lớp học phần, tham gia hàng đợi (khi bật), đăng ký học phần, hủy đăng ký hoàn chỗ, xem danh sách học phần đã đăng ký, thanh toán học phí mô phỏng |
| **Quản trị viên** (`ADMIN`) | Đăng nhập quản trị, xem thống kê tổng quan & trạng thái dịch vụ (`/api/v1/health`), tạo mới lớp học phần, chỉnh sửa sức chứa & đóng/mở lớp tức thời, chạy trực tiếp kịch bản đo tải / `KT1–KT5` trên giao diện và xuất báo cáo CSV/JSON/Markdown/HTML |
| **Người vận hành** | Khởi tạo môi trường Docker Compose, chạy migration/seed dữ liệu mẫu (3.000 sinh viên), chạy kiểm thử nghiệm thu (`KT1–KT5`), đo tải `k6`, sao lưu `pg_dump` / khôi phục `pg_restore` và đối soát `check_invariants.py` |

> **Lưu ý phạm vi phòng Lab:** Chức năng thanh toán (`POST /api/v1/payments`) và hoàn tiền khi hủy lớp là mô phỏng trạng thái nội bộ trong giao dịch PostgreSQL nhằm kiểm chứng tính nguyên tử đa bảng, không kết nối ngân hàng thật. Mật khẩu mẫu phòng Lab (`Demo@123456`) chỉ phục vụ môi trường kiểm thử cục bộ.

---

## 3. Ngăn xếp Công nghệ & Phiên bản Phần mềm

| Phân tầng kiến trúc | Công nghệ / Thư viện | Phiên bản | Vai trò kỹ thuật & Đặc tính vận hành |
|---|---|---|---|
| **Frontend SPA** | React, TypeScript, Vite, Tailwind CSS, React Router, Recharts | `React 19.3`, `TypeScript 6.0`, `Vite 8.3`, `Tailwind CSS v4.3`, `React Router v7.18`, `Recharts 3.10` | Ứng dụng SPA, trực quan hóa biểu đồ độ trễ/thông lượng thời gian thực, tự động đính kèm Bearer Token & `Idempotency-Key`. |
| **Backend API** | Python, FastAPI, Uvicorn, Pydantic v2, pydantic-settings | `Python 3.11 / 3.12`, `FastAPI 0.162.0`, `Uvicorn 0.54.0`, `Pydantic 2.14.2` | RESTful API hiệu năng cao (19 endpoints), xác thực đầu vào nghiêm ngặt, chuẩn hóa phản hồi lỗi JSON Envelope v3.0. |
| **Cơ sở dữ liệu** | PostgreSQL | `16.4 Alpine` | Lưu trữ giao dịch ACID, khóa dòng `SELECT ... FOR UPDATE`, khóa tư vấn `pg_advisory_xact_lock`, `Partial Unique Index`. |
| **Database Driver** | `psycopg[binary]`, `psycopg-pool` | `3.3.6` / `3.3.3` | Truy vấn SQL thuần tham số hóa (không dùng ORM), quản lý Connection Pool riêng trên từng Uvicorn worker. |
| **Bảo mật & Phiên** | `argon2-cffi`, `hashlib`, `secrets` | `argon2-cffi 25.1.0` (Argon2id) | Băm mật khẩu chống Brute-force, cấp phát Opaque Session Token 32-byte CSPRNG lưu dưới dạng băm SHA-256. |
| **SSO OIDC (Tùy chọn)** | Keycloak, `PyJWT[crypto]`, `httpx` | `Keycloak 26.0.5`, `PyJWT 2.15.1` | Đăng nhập một lần OIDC Authorization Code + PKCE (`S256`), cookie ràng buộc `dkhp_sso_bind` và `exchange_code` dùng 1 lần. |
| **Hàng đợi ảo (Tùy chọn)** | Redis, `redis-py` | `Redis 7.4` (`7.4.1`), `redis-py 5.3.1` | Phòng chờ ảo FIFO (`WAITING` / `READY`) bằng Lua script nguyên tử và giới hạn tần suất (Rate Limiting). |
| **Kiểm thử & Đo tải** | Grafana k6, Python Async HTTPX, Ruff | `k6 v0.54+` (`grafana/k6:latest`), `HTTPX 0.28.1`, `Ruff 0.17.3` | Đo tải đa mức (`10` đến `3.000` VUs), tự động hóa 5 kịch bản nghiệm thu `KT1–KT5` và đối soát bất biến dữ liệu. |
| **Đóng gói & Triển khai** | Docker Desktop, Docker Compose, Node.js, npm | `Compose Spec 3.8+`, `Node.js >= 20.x`, `npm >= 10.x` | Đóng gói đồng bộ các dịch vụ `postgres`, `migrate`, `api`, `redis`, `keycloak`. |

---

## 4. Cấu trúc Thư mục & Vị trí Minh chứng

### 4.1. Cây cấu trúc thư mục thực tế của dự án

```text
DangKyHocPhanTrucTuyen/
├── frontend/                           # Giao diện người dùng (React 19 + TypeScript + Vite 8)
│   ├── public/                         # Tài nguyên tĩnh & file CSV mẫu kiểm thử tải
│   ├── src/
│   │   ├── assets/                     # Logo PTIT và ảnh QR thanh toán minh họa
│   │   ├── components/                 # Layout chung, thẻ thông tin, modal đăng ký & biểu đồ
│   │   ├── hooks/                      # Custom React hooks quản lý trạng thái & xác thực
│   │   ├── pages/                      # Các trang: auth/, student/, admin/ (gồm Testing.tsx)
│   │   ├── routes/                     # Định tuyến & bảo vệ route theo vai trò (STUDENT/ADMIN)
│   │   ├── services/                   # Axios client & các service gọi API Backend (/api/v1/*)
│   │   ├── types/                      # Khai báo kiểu dữ liệu TypeScript
│   │   └── utils/                      # Tiện ích sinh Idempotency-Key (UUIDv4) & xử lý CSV
│   ├── .env.example                    # Mẫu cấu hình biến môi trường Frontend
│   ├── index.html                      # Trang HTML gốc của SPA
│   ├── kt1_kt2_kt3_results.csv         # Minh chứng CSV kết quả 5 kịch bản nghiệm thu KT1–KT5
│   ├── kt_detailed_report.json         # Minh chứng JSON đối soát Before/After của KT1–KT5
│   ├── sample-load-test-results.csv    # Minh chứng CSV đo tải đa mức (10 -> 3.000 VUs)
│   ├── loadtest_detailed_report.json   # Minh chứng JSON đối soát chi tiết các mức đo tải
│   ├── package.json                    # Khai báo dependencies và scripts Frontend
│   ├── tsconfig.json                   # Cấu hình TypeScript
│   ├── vite.config.ts                  # Cấu hình Vite & middleware chạy kiểm thử trực tiếp từ UI
│   └── README.md                       # Tài liệu chi tiết phân hệ Frontend
├── backend/                            # Máy chủ API & xử lý nghiệp vụ (FastAPI + PostgreSQL 16)
│   ├── app/
│   │   ├── api/                        # Các routers RESTful (19 endpoints) & kiểm tra hợp đồng
│   │   ├── core/                       # Cấu hình, bảo mật Argon2id/SHA-256, JSON logging, rate limit
│   │   ├── db/                         # Quản lý psycopg_pool.ConnectionPool & bộ chạy migration
│   │   ├── repositories/               # Truy vấn SQL thuần tham số hóa (psycopg v3)
│   │   ├── schemas/                    # Lược đồ dữ liệu Pydantic v2 nghiêm ngặt
│   │   ├── services/                   # Điều phối giao dịch ACID, khóa dòng, Idempotency, Queue, SSO
│   │   └── main.py                     # Khởi tạo ứng dụng FastAPI, lifespan & CORS middleware
│   ├── migrations/
│   │   └── 001_initial_schema.sql      # Lược đồ 11 nhóm bảng CSDL, CHECK constraints & Partial Unique Index
│   ├── scripts/
│   │   ├── sql/check_invariants.sql    # Truy vấn SQL thuần đối soát 5 bất biến dữ liệu
│   │   ├── migrate.py                  # CLI áp dụng SQL migrations có kiểm tra checksum
│   │   ├── seed.py                     # CLI khởi tạo 3.000 sinh viên & lớp học phần (--mode ui/loadtest)
│   │   ├── reset_lab.py                # CLI đưa CSDL & Redis về trạng thái sạch giữa các lượt test
│   │   ├── prepare_tokens.py           # CLI tiền sinh 3.000 access_token phục vụ đo tải
│   │   ├── check_invariants.py         # CLI đối soát 5 bất biến toàn vẹn dữ liệu trên PostgreSQL
│   │   ├── run_kt1_kt2_kt3.py          # CLI tự động chạy 5 kịch bản nghiệm thu KT1–KT5 & xuất CSV/JSON
│   │   ├── run_loadtest_csv.py         # CLI bắn tải đồng thời Async HTTPX (10..3.000 VUs) & xuất CSV/JSON
│   │   ├── export_openapi_and_examples.py # CLI xuất đặc tả OpenAPI JSON & mẫu response chuẩn
│   │   └── local_pg.py                 # Tiện ích khởi chạy PostgreSQL 16 cục bộ (tùy chọn)
│   ├── .env.example                    # Mẫu cấu hình biến môi trường Backend
│   ├── Dockerfile                      # Cấu hình đóng gói container Backend API
│   ├── pyproject.toml                  # Khai báo gói Python & cấu hình công cụ
│   ├── requirements.lock               # Phiên bản thư viện Python đã khóa cố định
│   └── README.md                       # Tài liệu chi tiết phân hệ Backend
├── infra/
│   ├── k6/
│   │   └── register_loadtest.js        # Kịch bản đo tải Grafana k6 cho POST /api/v1/register
│   └── keycloak/
│       └── dkhp-realm.json             # Cấu hình realm mẫu tự động nạp cho Keycloak OIDC
├── compose.dev.yml                     # Cấu hình Docker Compose (postgres, migrate, api, redis, keycloak)
├── run_k6_loadtest.ps1                 # Script PowerShell tự động điều phối k6 & xuất CSV
├── .gitignore
└── README.md                           # Tài liệu tổng quan toàn hệ thống (file hiện tại)
```

### 4.2. Bảng tổng hợp vị trí minh chứng trong kho mã nguồn (Evidence Locations)

| Hạng mục minh chứng | Vị trí tệp / Đường dẫn trong Repository | Mô tả nội dung minh chứng |
|---|---|---|
| **1. Thiết kế CSDL 3NF & Partial Unique Index** | [backend/migrations/001_initial_schema.sql](backend/migrations/001_initial_schema.sql) | Khởi tạo 11 nhóm bảng, ràng buộc `CHECK (remaining_seats >= 0)` và chỉ mục `uq_registrations_active_user_class`. |
| **2. Khóa bi quan `FOR UPDATE` & Chống trùng lịch** | [backend/app/services/registration_service.py](backend/app/services/registration_service.py) | Hiện thực giao dịch ACID đăng ký/hủy học phần, thứ tự khóa chống Deadlock, kiểm tra tiên quyết và giao cắt tiết học. |
| **3. Cơ chế `Idempotency-Key` & Khóa tư vấn** | [backend/app/services/idempotency_service.py](backend/app/services/idempotency_service.py) | Khóa tư vấn `pg_advisory_xact_lock`, lưu snapshot kết quả vào `idempotency_records` và trả cờ `Idempotent-Replayed: true`. |
| **4. Hàng đợi ảo Redis Waiting Room (Lua)** | [backend/app/services/queue_service.py](backend/app/services/queue_service.py) | Điều tiết FIFO (`WAITING` / `READY`) và kiểm tra vé `X-Queue-Token` bảo vệ Connection Pool. |
| **5. Kịch bản & Số liệu Nghiệm thu `KT1–KT5`** | - Script: [backend/scripts/run_kt1_kt2_kt3.py](backend/scripts/run_kt1_kt2_kt3.py)<br>- Kết quả CSV: [frontend/kt1_kt2_kt3_results.csv](frontend/kt1_kt2_kt3_results.csv)<br>- Báo cáo Before/After JSON: [frontend/kt_detailed_report.json](frontend/kt_detailed_report.json) | Minh chứng thực thi và kết quả đối soát `PASS` cả 5 kịch bản `KT1` (Đăng ký chuẩn), `KT2` (Tranh chỗ cuối), `KT3` (Gửi lặp), `KT4` (Trùng lịch), `KT5` (Hủy nhả chỗ & tranh lại). |
| **6. Kịch bản & Số liệu Đo tải (`10–3.000 VUs`)** | - Script k6: [infra/k6/register_loadtest.js](infra/k6/register_loadtest.js)<br>- Điều phối PS1: [run_k6_loadtest.ps1](run_k6_loadtest.ps1)<br>- Async Runner: [backend/scripts/run_loadtest_csv.py](backend/scripts/run_loadtest_csv.py)<br>- Kết quả CSV: [frontend/sample-load-test-results.csv](frontend/sample-load-test-results.csv)<br>- Báo cáo JSON: [frontend/loadtest_detailed_report.json](frontend/loadtest_detailed_report.json) | Minh chứng kịch bản bắn tải đồng thời từ 10 đến 3.000 VUs sử dụng `SharedArray` token sinh sẵn và bảng số liệu `Avg`, `P95`, `P99`, `RPS`. |
| **7. Công cụ Đối soát 5 Bất biến Dữ liệu** | - CLI Python: [backend/scripts/check_invariants.py](backend/scripts/check_invariants.py)<br>- SQL thuần: [backend/scripts/sql/check_invariants.sql](backend/scripts/sql/check_invariants.sql) | Kiểm chứng tự động 5 bất biến toàn vẹn dữ liệu trên PostgreSQL sau mỗi đợt đo tải và sau khi khôi phục sao lưu. |
| **8. Script Khởi tạo 3.000 SV & Reset Lab** | - Seed 3.000 SV: [backend/scripts/seed.py](backend/scripts/seed.py)<br>- Tiền sinh Token: [backend/scripts/prepare_tokens.py](backend/scripts/prepare_tokens.py)<br>- Reset phòng Lab: [backend/scripts/reset_lab.py](backend/scripts/reset_lab.py) | Sinh tập dữ liệu định danh `SV0001..SV3000`, `AD0001`, xuất `./exports/loadtest_tokens.json` *(gitignore)* và làm sạch giao dịch giữa các lượt đo. |
| **9. Trung tâm Kiểm thử Trực quan trên Web** | - Giao diện: [frontend/src/pages/admin/Testing.tsx](frontend/src/pages/admin/Testing.tsx)<br>- Biểu đồ: [frontend/src/pages/admin/TestingLineChart.tsx](frontend/src/pages/admin/TestingLineChart.tsx) | Giao diện `/admin/testing` cho phép bấm chạy trực tiếp, xem bảng đối soát `Before -> After`, biểu đồ phân bổ mã HTTP và xuất báo cáo `.md` / `.html` / `.csv`. |
| **10. Log Dịch vụ, Xuất OpenAPI, SSO & Sao lưu** | - Structured Logger: [backend/app/core/logging.py](backend/app/core/logging.py)<br>- Xuất OpenAPI: [backend/scripts/export_openapi_and_examples.py](backend/scripts/export_openapi_and_examples.py)<br>- Realm Keycloak: [infra/keycloak/dkhp-realm.json](infra/keycloak/dkhp-realm.json)<br>- Sao lưu CSDL: `./dkhp_snapshot.dump` *(sinh khi chạy Mục 8.5, đã gitignore)* | Ghi log JSON thời gian xử lý & lỗi; xuất mẫu phản hồi chuẩn; cấu hình OIDC PKCE và minh chứng quy trình `pg_dump` / `pg_restore`. |

---

## 5. Hướng dẫn Cài đặt & Chuẩn bị Môi trường

### Yêu cầu hệ thống

- **Docker Desktop** (khuyến nghị để chạy PostgreSQL 16.4, Backend API, Redis 7.4, Keycloak 26.0.5 và `grafana/k6`).
- **Node.js** `>= 20.x` và **npm** `>= 10.x` (để chạy giao diện Frontend).
- **Python** `3.11` hoặc `3.12` (nếu muốn chạy Backend hoặc các script kiểm thử trực tiếp trên máy).

### Bước 1: Chuẩn bị biến môi trường Backend & Docker Compose

Mở PowerShell tại thư mục gốc dự án (`DangKyHocPhanTrucTuyen`):

```powershell
if (-not (Test-Path ".env")) { Copy-Item "backend\.env.example" ".env" }
if (-not (Test-Path "backend\.env")) { Copy-Item "backend\.env.example" "backend\.env" }
```

### Bước 2: Chuẩn bị biến môi trường và cài đặt thư viện Frontend

```powershell
Set-Location "frontend"
if (-not (Test-Path ".env")) { Copy-Item ".env.example" ".env" }
npm install
Set-Location ".."
```

Giá trị mặc định trong `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:8080/api
VITE_SSO_AUTH_URL=http://localhost:8080/api/v1/auth/sso/login
VITE_SSO_CALLBACK_URL=http://localhost:5173/sso/callback
```

---

## 6. Hướng dẫn Dựng & Chạy Hệ thống

### 6.1. Dựng Backend & PostgreSQL bằng Docker Compose (Khuyến nghị)

Mở **Docker Desktop**, sau đó chạy tại thư mục gốc `DangKyHocPhanTrucTuyen`:

```powershell
# 1. Khởi chạy PostgreSQL 16, chạy migration tự động và bật API ở cổng 8080
docker compose -f compose.dev.yml up -d --build

# 2. Nạp dữ liệu mẫu chế độ giao diện (3.000 sinh viên SV0001..SV3000, AD0001 và 3 lớp LHP001..LHP003)
docker compose -f compose.dev.yml exec api python -m scripts.seed --mode ui

# 3. Kiểm tra trạng thái các container
docker compose -f compose.dev.yml ps
```

*(Tùy chọn — Chế độ đầy đủ bật thêm Redis Waiting Room và Keycloak SSO):*

```powershell
docker compose -f compose.dev.yml --profile full up -d --build
```

### 6.2. Chạy Backend trực tiếp bằng Python (Không qua container `api`)

Nếu chỉ dùng Docker cho PostgreSQL (`docker compose -f compose.dev.yml up -d postgres`) và muốn chạy FastAPI trực tiếp trên máy:

```powershell
Set-Location "backend"
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.lock
pip install -e .

# Chạy migration và nạp dữ liệu mẫu
python -m scripts.migrate
python -m scripts.seed --mode ui

# Khởi chạy máy chủ FastAPI tại cổng 8080
uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload
```

Xem thêm chi tiết toàn bộ 19 API Endpoints tại [backend/README.md](backend/README.md).

### 6.3. Chạy Giao diện Frontend

Mở một cửa sổ PowerShell mới tại thư mục `frontend`:

```powershell
Set-Location "frontend"
npm run dev
```

- Giao diện Web chạy tại: **`http://localhost:5173`**
- Kiểm tra kiểu TypeScript, đóng gói production và kiểm tra chuẩn mã nguồn:

```powershell
npm run build
npm run lint
```

### 6.4. Tài khoản mẫu để đăng nhập trên giao diện

Sau khi chạy lệnh `seed --mode ui`:

| Vai trò | Mã đăng nhập | Mật khẩu | Ghi chú |
|---|---|---|---|
| **Sinh viên** (đã hoàn thành môn tiên quyết `CS101`) | `SV0001` | `Demo@123456` | Đăng ký được cả `LHP001`, `LHP002`, `LHP003` |
| **Sinh viên** (chưa tích lũy môn tiên quyết `CS101`) | `SV0002` .. `SV3000` | `Demo@123456` | Dùng để kiểm thử chặn thiếu tiên quyết ở `LHP001` |
| **Quản trị viên** | `AD0001` | `Demo@123456` | Chọn công tắc **Quản trị viên** ở đầu màn hình đăng nhập |

---

## 7. Cấu hình Đăng nhập SSO Keycloak (OIDC + PKCE S256)

Dự án tích hợp sẵn luồng đăng nhập SSO theo chuẩn **OIDC Authorization Code + PKCE S256** qua file cấu hình tự động [infra/keycloak/dkhp-realm.json](infra/keycloak/dkhp-realm.json) (`realm: dkhp`, `client_id: dkhp-backend`, tài khoản Keycloak mẫu `sv0001` / `Demo@123456` ánh xạ tới `SV0001`).

Để bật tính năng đăng nhập SSO:
1. Trong file `.env` (và `backend/.env`), cập nhật:
   ```env
   SSO_ENABLED=true
   OIDC_TOKEN_ENDPOINT=http://keycloak:8080/realms/dkhp/protocol/openid-connect/token
   OIDC_JWKS_URI=http://keycloak:8080/realms/dkhp/protocol/openid-connect/certs
   OIDC_CLIENT_ID=dkhp-backend
   OIDC_CLIENT_SECRET=dev-only-keycloak-secret-override-in-env
   ```
2. Khởi động Keycloak và cập nhật container `api`:
   ```powershell
   docker compose -f compose.dev.yml --profile sso up -d
   ```

---

## 8. Kiểm thử Nghiệm thu, Đo tải (k6) & Sao lưu Khôi phục

### 8.1. Tại sao sử dụng Grafana k6 kết hợp Token sinh sẵn (`SharedArray`)?

1. **Vượt qua giới hạn kết nối trình duyệt:** Trình duyệt thông thường giới hạn khoảng 6 kết nối đồng thời trên cùng một tên miền, không thể giả lập hàng nghìn sinh viên bấm đăng ký cùng một mili-giây.
2. **Hiệu năng cao bằng Go goroutines:** `k6` cho phép một máy cá nhân giả lập từ `10` đến `3.000` người dùng ảo (`VUs`) đồng thời với mức tiêu thụ RAM/CPU thấp.
3. **Cô lập chi phí băm mật khẩu Argon2id:** Thuật toán Argon2id được thiết kế tốn CPU (50–100 ms/lượt). Nhờ nạp sẵn 3.000 token vào `SharedArray`, bài đo phản ánh chính xác năng lực xử lý khóa dòng và giao dịch của `POST /api/v1/register`.
4. **Đo lường phân vị chính xác:** Tự động xuất các chỉ số `Avg`, `P95`, `P99`, `RPS` ra CSV để trực quan hóa biểu đồ trên `/admin/testing`.

### 8.2. Luồng Kiểm thử & Đo tải Toàn trình (5 bước khép kín)

```text
[1. Reset & Seed Loadtest]  -->  Làm sạch bảng giao dịch, mở lớp mục tiêu (LHP001 / LHP997 / LHP999)
            │
            ▼
[2. Prepare 3.000 Tokens]   -->  Cấp sẵn 3.000 phiên (SV0001..SV3000) trong bảng sessions
            │
            ▼
[3. Bắn tải POST /register] -->  k6 / Async Runner gửi đồng thời kèm Bearer Token & Idempotency-Key
            │                    Backend khóa dòng (SELECT ... FOR UPDATE), kiểm tra điều kiện,
            │                    trừ remaining_seats = remaining_seats - 1 & ghi bảng registrations
            ▼
[4. Đối soát Invariants]    -->  Kiểm tra SQL: remaining_seats + COUNT(ACTIVE) == capacity,
            │                    không vượt sĩ số (remaining_seats >= 0), không trùng ACTIVE
            ▼
[5. Xuất Báo cáo & Biểu đồ] -->  Ghi file CSV / JSON -> Hiển thị trực tiếp trên /admin/testing
```

### 8.3. Chạy 5 kịch bản kiểm thử nghiệm thu tính đúng đắn (`KT1` – `KT5`)

Script [backend/scripts/run_kt1_kt2_kt3.py](backend/scripts/run_kt1_kt2_kt3.py) tự động thực thi và kiểm chứng 5 kịch bản tranh chấp cốt lõi:

| Mã kịch bản | Nội dung kiểm thử | Kỳ vọng nghiệm thu (`PASS`) |
|---|---|---|
| **KT1** | Một sinh viên hợp lệ (`SV0001`) đăng ký khi lớp còn chỗ (`50` chỗ) | Thêm đúng `1` đăng ký (`active = 1`), giảm đúng `1` chỗ (`remaining_seats = 49`) |
| **KT2** | Nhiều sinh viên (`50` SV: `SV0001..SV0050`) gửi đồng thời tranh **1 chỗ cuối cùng** (`capacity = 1, remaining_seats = 1`) | Chỉ thêm đúng `1` đăng ký (`1` nhận `200 REGISTERED`, `49` nhận `409 CLASS_FULL`), không vượt chỉ tiêu (`remaining_seats = 0`) |
| **KT3** | Cùng một sinh viên (`SV0001`) gửi lặp yêu cầu (`Idempotency-Key` giống nhau) và gửi đồng thời nhiều yêu cầu (`50` request) | Không tạo đăng ký trùng (`active = 1`), không giảm thêm chỗ (`remaining_seats = 49`) |
| **KT4** | Kiểm tra chặn trùng lịch học: `20` sinh viên đang học lớp `LHP998` (*Thứ 2, tiết 1–3*) gửi đồng thời yêu cầu đăng ký vào lớp `LHP997` (*Thứ 2, tiết 2–4*, còn `50` chỗ) | Chặn 100% với mã lỗi `409 SCHEDULE_CONFLICT` (`20/20` request), không tạo đăng ký mới (`active = 0`), giữ nguyên `50/50` chỗ |
| **KT5** | **Hủy học phần hoàn chỗ & Tranh chỗ vừa nhả ra**: Lớp đầy `10/10` (`remaining_seats = 0`), `SV0001` gọi `DELETE` hủy nhả `1` chỗ -> `30` sinh viên bên ngoài đua `POST` tranh chỗ đó | `SV0001` nhận `200 REGISTRATION_CANCELLED` (+1 chỗ), đúng `1/30` SV mới lấy được chỗ (`200 REGISTERED`), `29` SV nhận `409 CLASS_FULL`, giữ chuẩn `10/10` |

```powershell
# Chạy mặc định tại thư mục gốc dự án
$env:PYTHONUTF8="1"; py -3.11 backend/scripts/run_kt1_kt2_kt3.py

# Hoặc tùy chỉnh quy mô sinh viên tranh chấp ở KT2, KT4, KT5
$env:PYTHONUTF8="1"; py -3.11 backend/scripts/run_kt1_kt2_kt3.py --competing-students 1000 --conflict-students 50 --regrab-students 100
```

### 8.4. Chạy đo tải đa mức (`10` đến `3.000` VUs)

- **Cách A — Chạy trực tiếp trên Giao diện Web (Khuyên dùng):**
  1. Đăng nhập tài khoản Quản trị viên (`AD0001` / `Demo@123456`) tại `http://localhost:5173/login`.
  2. Mở **Trung tâm kiểm thử** (`http://localhost:5173/admin/testing`).
  3. Bấm **"▶ Chạy đo tải ngay"** (chọn preset `10, 50, 100 VUs` đến `3.000 VUs`) hoặc **"Chạy kiểm thử KT1 – KT5 ngay"**.
  4. Xem trực tiếp **Bảng đối soát `Before → After`**, **Biểu đồ phân bổ mã HTTP**, **Biểu đồ Recharts** (`Avg`, `P95`, `P99`, `RPS`) và bấm xuất báo cáo **Markdown (`.md`) / HTML (`.html`) / CSV (`.csv`)**.

- **Cách B — Chạy bằng Grafana k6 qua PowerShell:**
  ```powershell
  # Chạy 3 mức tải nhanh (10, 50, 100 VUs)
  .\run_k6_loadtest.ps1 -VuLevels 10,50,100

  # Chạy toàn bộ các mức tải đến 3.000 VUs
  .\run_k6_loadtest.ps1
  ```

- **Cách C — Chạy bằng Python Async HTTPX Benchmark Runner:**
  ```powershell
  $env:PYTHONUTF8="1"; py -3.11 backend/scripts/run_loadtest_csv.py
  ```

### 8.5. Quy trình Sao lưu (`pg_dump`), Khôi phục (`pg_restore`) & Đối soát Toàn vẹn (`check_invariants.py`)

Tại thư mục gốc dự án, chạy lần lượt 3 bước để sao lưu nóng CSDL đang chạy ra `./dkhp_snapshot.dump`, khôi phục vào một database kiểm chứng độc lập (`dkhp_restore_verify`) và kiểm tra 5 bất biến dữ liệu:

```powershell
# 1. SAO LƯU: Chạy pg_dump tạo file dkhp_snapshot.dump và lấy ra thư mục dự án
docker exec backend-dkhp-postgres-1 pg_dump -U dkhp_user -d dkhp_dev --format=custom --no-owner --no-privileges -f /tmp/dkhp_snapshot.dump
docker cp backend-dkhp-postgres-1:/tmp/dkhp_snapshot.dump ./dkhp_snapshot.dump

# 2. KHÔI PHỤC: Tạo database riêng (dkhp_restore_verify) và chạy pg_restore đưa dữ liệu vào đó
docker exec backend-dkhp-postgres-1 psql -U dkhp_user -d postgres -c "DROP DATABASE IF EXISTS dkhp_restore_verify;"
docker exec backend-dkhp-postgres-1 psql -U dkhp_user -d postgres -c "CREATE DATABASE dkhp_restore_verify;"
docker exec backend-dkhp-postgres-1 pg_restore -U dkhp_user -d dkhp_restore_verify --no-owner --no-privileges /tmp/dkhp_snapshot.dump

# 3. KIỂM TRA: Chạy check_invariants.py đối soát 5 bất biến toàn vẹn dữ liệu sau khôi phục
docker exec backend-dkhp-api-1 python -m scripts.check_invariants --database-url "postgresql://dkhp_user:dkhp_dev_pass@postgres:5432/dkhp_restore_verify"
```
*(Khi Bước 3 trả về JSON có `"ok": true` và toàn bộ `"violation_count": 0`, bản sao lưu và khôi phục đạt toàn vẹn 100%).*

---

## 9. Kiểm tra Kết nối & Xử lý Lỗi Thường gặp

### Bảng địa chỉ các dịch vụ

| Dịch vụ | Địa chỉ |
|---|---|
| **Frontend (Vite Dev Server)** | `http://localhost:5173` |
| **Backend API Base URL** | `http://localhost:8080/api/v1` |
| **Swagger UI (Tài liệu OpenAPI 3.1)** | `http://localhost:8080/docs` |
| **Healthcheck Endpoint** | `http://localhost:8080/api/v1/health` |
| **Keycloak Admin / OIDC** (khi bật profile `sso`) | `http://localhost:8081` |

### Các lỗi thường gặp & Cách khắc phục

| Hiện tượng / Thông báo lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified` | Docker Desktop chưa bật hoặc Engine chưa khởi động xong. | Mở **Docker Desktop**, đợi trạng thái *Engine running* rồi chạy lại lệnh `docker compose`. |
| Mở `localhost:5432/docs` báo `ERR_EMPTY_RESPONSE` | Nhầm cổng nhị phân của PostgreSQL (`5432`) với cổng HTTP của Backend (`8080`). | Truy cập Swagger UI tại đúng địa chỉ **`http://localhost:8080/docs`**. |
| Đăng nhập `AD0001` báo sai vai trò / tài khoản | Đang để công tắc vai trò là **Sinh viên** khi nhập mã `AD0001`. | Chuyển công tắc trên đầu form đăng nhập sang **Quản trị viên** trước khi đăng nhập `AD0001`. |
| Đăng nhập `SV0001` báo `401 INVALID_CREDENTIALS` | CSDL mới chạy migration tạo bảng nhưng chưa nạp dữ liệu mẫu. | Chạy `docker compose -f compose.dev.yml exec api python -m scripts.seed --mode ui`. |
| Nhấn nút SSO báo `503 SERVICE_UNAVAILABLE` | Mặc định `SSO_ENABLED=false` để ưu tiên đăng nhập nội bộ và đo tải. | Bật `SSO_ENABLED=true` trong `.env` và chạy `docker compose -f compose.dev.yml --profile sso up -d` theo Mục 7. |

---

## 10. Tài liệu Chi tiết Từng Phân hệ

- **Tài liệu chi tiết Backend & CSDL PostgreSQL:** [backend/README.md](backend/README.md)
- **Tài liệu chi tiết Frontend SPA:** [frontend/README.md](frontend/README.md)
