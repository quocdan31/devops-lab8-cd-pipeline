# BÁO CÁO THỰC HÀNH LAB 8: PHÁT HÀNH LIÊN TỤC (CD) — DOCKER & JENKINS CD PIPELINE

**Họ và tên:** Ma Quốc Đan  
**MSSV:** DTC235180041  
**Môn học:** Vận hành & Bảo trì Phần mềm với DevOps  
**GitHub Repository:** [https://github.com/quocdan31/devops-lab8-cd-pipeline](https://github.com/quocdan31/devops-lab8-cd-pipeline)

---

## 1. Mục tiêu Bài Thực hành

- Đóng gói ứng dụng Node.js bằng `Dockerfile` áp dụng **Multi-stage build**, non-root user (`appuser`) và `HEALTHCHECK`.
- Triển khai ứng dụng nhiều container với **Docker Compose** (`app` + `redis` + `nginx`).
- Thực hành quy trình đẩy Docker image lên **Docker Hub**.
- Xây dựng **Jenkins CD Pipeline** 6 bước (`Checkout → Docker Build → Docker Scan → Push to Registry → Deploy Container → Verify Deploy`).
- Phân biệt và kết nối quy trình **CI (Bài 7)** với **CD (Bài 8)**.

---

## 2. Cấu hình Đã Triển khai trong Dự án

### Bước 1: Sample App & Dockerfile (Multi-stage Build)
- `app/package.json`: Khai báo ứng dụng `devops-lab8-app` phiên bản `2.0.0`, phụ thuộc `express` (`^4.21.0`).
- `app/server.js`: Cung cấp 2 endpoint HTTP:
  - `GET /`: Trả JSON gồm `message`, `version`, `env`, `timestamp`, `host`.
  - `GET /health`: Trả JSON `{ status: 'OK', uptime }` phục vụ healthcheck.
- `Dockerfile`:
  - **Stage 1 (`builder`):** Base `node:18-alpine`, copy `app/package.json` và chạy `npm install --production`.
  - **Stage 2 (production):** Base `node:18-alpine`, chỉ copy `node_modules` từ stage `builder` và mã nguồn `app/`, tạo user non-root `appuser` (UID `1001`, group `appgroup`), cấu hình `EXPOSE 3000` và `HEALTHCHECK` kiểm tra `/health`.

### Bước 2: Docker Compose & Nginx Reverse Proxy
- `docker-compose.yml` định nghĩa 3 services kết nối qua bridge network `app-network`:
  - `app` (`lab8-app`, port `3000:3000`, `NODE_ENV=production`, `REDIS_HOST=redis`, `depends_on: redis`).
  - `redis` (`lab8-redis`, image `redis:7-alpine`, port `6379:6379`, volume `redis-data:/data`).
  - `nginx` (`lab8-nginx`, image `nginx:alpine`, port `80:80`, mount `./nginx.conf:/etc/nginx/conf.d/default.conf:ro`, `depends_on: app`).
- `nginx.conf` cấu hình reverse proxy cổng `80` chuyển tiếp `/` và `/health` tới `http://app:3000`.

### Bước 3: Tag & Push lên Docker Hub
- Chuẩn bị quy trình tag và push image `devops-lab8-app:1.0` và `devops-lab8-app:latest` lên Docker Hub registry.

### Bước 4: Jenkins CD Pipeline (`Jenkinsfile`)
- `Jenkinsfile` gồm 6 stages:
  1. **Checkout:** `checkout scm` lấy mã nguồn từ GitHub.
  2. **Docker Build:** Build image `${DOCKER_IMAGE}:${BUILD_NUMBER}` và `latest`.
  3. **Docker Scan:** Chạy `docker scout quickview` (tùy chọn, bỏ qua nếu chưa cài Scout).
  4. **Push to Registry:** Dùng credential `docker-hub-credentials_1` để `docker login` và `docker push`.
  5. **Deploy Container:** Dừng/xóa container cũ `lab8-cd-production` (nếu có) và chạy container mới ở cổng `3002:3000`.
  6. **Verify Deploy:** Gọi `curl -f http://host.docker.internal:3002/health` và `curl http://host.docker.internal:3002/`.

### Bước 5: So sánh CI (Bài 7) vs CD (Bài 8)

| Tiêu chí | CI (Bài 7) | CD (Bài 8) |
|---|---|---|
| **Mục đích** | Kiểm tra code có lỗi không | Đưa code đến tay người dùng |
| **Output** | File `.jar` / artifact | Container đang chạy |
| **Công cụ** | Maven, SonarQube, Nexus | Docker, Docker Hub, K8s |
| **Câu hỏi trả lời** | "An toàn để merge?" | "Sẵn sàng production?" |
| **Tần suất** | Mỗi commit | Mỗi lần CI pass |
| **Thất bại nghĩa là** | Code có bug | Deployment bị lỗi |

#### Kết nối CI (Bài 7) + CD (Bài 8)
- **CI (Bài 7)** đảm bảo code được biên dịch, chạy unit test, quét chất lượng (SonarQube) và đóng gói artifact/image.
- **CD (Bài 8)** nhận kết quả đã pass CI để build Docker image chuẩn hóa, quét bảo mật, đẩy lên registry (Docker Hub / Nexus) và tự động triển khai container kèm kiểm tra healthcheck sau deploy.

### Bước 6: Dọn dẹp
- Sử dụng `docker compose down` và xóa các container thử nghiệm (`lab8-app`, `lab8-cd-production`) để giải phóng tài nguyên sau khi hoàn tất lab.

---

## 3. Kết quả Kiểm thử Thực tế & Ảnh Minh chứng

- **Kiểm thử Node.js local (`node v24.13.0`, `npm 11.6.2`):**
  - Cài đặt dependencies (`npm install --omit=dev` trong `app/`): `added 68 packages, found 0 vulnerabilities`.
  - Chạy `node server.js` trên cổng `3000`:
    - `GET http://localhost:3000/` → `{"message":"DevOps Lab 8 — CD Pipeline","version":"2.0.0","env":"development","timestamp":"2026-12-04T00:22:44.695Z","host":"LAPTOP-KCORTBGA"}`
    - `GET http://localhost:3000/health` → `{"status":"OK","uptime":2.4122907}`
- **Bước 1 — Docker Build (Multi-stage vs Non-multi-stage):**
  - `devops-lab8-app:1.0` (multi-stage): `132MB`
  - `devops-lab8-app:fat` (non-multi-stage): `137MB`
  - Chạy `lab8-app` trên cổng `3000`:
    - `GET http://localhost:3000/` → `{"message":"DevOps Lab 8 — CD Pipeline","version":"2.0.0","env":"development","timestamp":"2026-12-04T00:27:48.438Z","host":"6fd344b839c6"}`
    - `GET http://localhost:3000/health` → `{"status":"OK","uptime":2.721102087}`
- **Bước 2 — Docker Compose (`lab8-app`, `lab8-nginx`, `lab8-redis`):**
  - Khởi động thành công 3 containers trên network `lap8_app-network` (`lab8-app` đạt trạng thái `healthy`).
  - Test qua Nginx reverse proxy (port `80`):
    - `GET http://localhost/` → `{"message":"DevOps Lab 8 — CD Pipeline","version":"2.0.0","env":"production","timestamp":"2026-12-04T00:28:34.593Z","host":"db0a1a06f938"}`
    - `GET http://localhost/health` → `{"status":"OK","uptime":5.030828144}`
- **Bước 3 — Push & Pull Docker Hub (`qddan/devops-lab8-app`):**
  - Đã push thành công tags `1.0` và `latest` lên `docker.io/qddan/devops-lab8-app` (`digest: sha256:647f128b3fa937a87070266b6a393dc215608225ee92dcf811914abb06894b50`).
  - Test `docker pull qddan/devops-lab8-app:1.0` và chạy container `lab8-test-pull` trên cổng `3001`:
    - `GET http://localhost:3001/` → `{"message":"DevOps Lab 8 — CD Pipeline","version":"2.0.0","env":"development","timestamp":"2026-12-04T00:29:51.361Z","host":"0adba06e84a9"}`
- **Bước 4 — Chuẩn bị Jenkins (`lab7-jenkins`):**
  - Đã cài đặt `docker.io` (`Docker version 26.1.5+dfsg1`) trong container `lab7-jenkins`, kiểm tra `git version 2.47.3`, `/usr/bin/curl`, `host.docker.internal` (`192.168.65.254`), và cấp quyền `/var/run/docker.sock`.
  - Đang chờ đăng nhập Jenkins UI (`http://localhost:8080`) để tạo job `DevOps-Lab8-CD-Pipeline`, thêm credential `docker-hub-credentials_1` và chạy 6 stages CD pipeline + chụp ảnh minh chứng vào thư mục `screenshots/`.
