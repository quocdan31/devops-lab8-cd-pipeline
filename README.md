# Lab 8: Phát hành Liên tục (CD) — Docker & Jenkins CD Pipeline

- **Sinh viên thực hiện:** Ma Quốc Đan
- **MSSV:** DTC235180041
- **Môn học:** Vận hành & Bảo trì Phần mềm với DevOps
- **Repository:** [https://github.com/quocdan31/devops-lab8-cd-pipeline](https://github.com/quocdan31/devops-lab8-cd-pipeline)

---

## Mục tiêu Lab 8

1. Viết `Dockerfile` với **Multi-stage build**, non-root user và `HEALTHCHECK` để tối ưu Docker image.
2. Sử dụng **Docker Compose** triển khai ứng dụng đa container (**Nginx Reverse Proxy + Node.js App + Redis Cache**).
3. Tag và push Docker image lên **Docker Hub**.
4. Xây dựng **Jenkins CD Pipeline** (`Jenkinsfile`) 6 stages: `Checkout → Docker Build → Docker Scan → Push to Registry → Deploy Container → Verify Deploy`.
5. Kết nối và phân biệt rõ **CI (Bài 7)** và **CD (Bài 8)**.

---

## Cấu trúc Thư mục

```text
devops-lab8-cd-pipeline/
├── Dockerfile              # Multi-stage build (node:18-alpine, non-root appuser, HEALTHCHECK)
├── docker-compose.yml      # Multi-container stack: app + redis + nginx
├── nginx.conf              # Reverse proxy port 80 -> app:3000
├── Jenkinsfile             # Jenkins CD Pipeline (6 stages)
├── .dockerignore           # Loại trừ file không cần thiết khỏi Docker build context
├── .gitignore
├── app/
│   ├── package.json        # devops-lab8-app v2.0.0 (express ^4.21.0)
│   └── server.js           # Endpoints: GET / và GET /health
├── screenshots/
│   └── README.md           # Danh sách ảnh minh chứng cần chụp khi chạy Docker/Jenkins
├── ho_ten_mssv.txt         # Thông tin sinh viên nộp bài
├── Lab8_Report.md          # Báo cáo chi tiết thực hành Lab 8
└── README.md
```

---

## Kiến trúc Multi-container (Docker Compose)

```text
Client (:80) ──▶ Nginx (lab8-nginx:80) ──▶ Node.js App (lab8-app:3000) ──▶ Redis (lab8-redis:6379)
```

| Service | Container | Image | Port | Vai trò |
|---|---|---|---|---|
| `nginx` | `lab8-nginx` | `nginx:alpine` | `80:80` | Reverse proxy tiếp nhận HTTP và chuyển tiếp sang `app:3000` |
| `app` | `lab8-app` | `devops-lab8-app:latest` | `3000:3000` | Ứng dụng Node.js/Express xử lý `/` và `/health` |
| `redis` | `lab8-redis` | `redis:7-alpine` | `6379:6379` | In-memory cache, lưu dữ liệu qua volume `redis-data` |

---

## Hướng dẫn Chạy Nhanh

### Bước 1: Build & Kiểm tra Docker Image (Multi-stage)

```powershell
docker build -t devops-lab8-app:1.0 .
docker images devops-lab8-app
docker run -d -p 3000:3000 --name lab8-app devops-lab8-app:1.0
curl http://localhost:3000/
curl http://localhost:3000/health
```

### Bước 2: Chạy Docker Compose

```powershell
docker stop lab8-app 2>$null; docker rm lab8-app 2>$null
docker compose up -d
docker compose ps
curl http://localhost/
curl http://localhost/health
```

### Bước 3: Tag & Push lên Docker Hub

```powershell
docker login
$env:DOCKER_USER="quocdan31"
docker tag devops-lab8-app:1.0 "$env:DOCKER_USER/devops-lab8-app:1.0"
docker tag devops-lab8-app:1.0 "$env:DOCKER_USER/devops-lab8-app:latest"
docker push "$env:DOCKER_USER/devops-lab8-app:1.0"
docker push "$env:DOCKER_USER/devops-lab8-app:latest"
```

### Bước 4: Chạy Jenkins CD Pipeline

1. Đảm bảo container Jenkins (từ Lab 7 hoặc mới) có quyền truy cập `/var/run/docker.sock` và Docker CLI.
2. Trong Jenkins → **Manage Jenkins → Credentials → Global**, tạo credential kiểu **Username with password** với ID `docker-hub-credentials_1`.
3. Cập nhật `DOCKER_USER` trong `Jenkinsfile` nếu Docker Hub username của bạn khác `quocdan31`.
4. Tạo **Pipeline** job (`DevOps-Lab8-CD-Pipeline`), chọn **Pipeline script from SCM** trỏ tới repo GitHub này (`Jenkinsfile`) và nhấn **Build Now**.

### Bước 5: So sánh CI (Bài 7) vs CD (Bài 8)

| Tiêu chí | CI (Bài 7) | CD (Bài 8) |
|---|---|---|
| **Mục đích** | Kiểm tra code có lỗi không | Đưa code đến tay người dùng |
| **Output** | File `.jar` / artifact | Container đang chạy |
| **Công cụ** | Maven, SonarQube, Nexus | Docker, Docker Hub, K8s |
| **Câu hỏi trả lời** | "An toàn để merge?" | "Sẵn sàng production?" |
| **Tần suất** | Mỗi commit | Mỗi lần CI pass |
| **Thất bại nghĩa là** | Code có bug | Deployment bị lỗi |

### Bước 6: Dọn dẹp

```powershell
docker compose down
docker stop lab8-app lab8-cd-production 2>$null; docker rm lab8-app lab8-cd-production 2>$null
```
