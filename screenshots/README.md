# Danh sách Screenshots Cần Nộp (Lab 8)

Chụp và lưu các ảnh sau vào thư mục này sau khi chạy Docker Desktop, Docker Hub và Jenkins:

1. `01-docker-build.png` — Kết quả lệnh `docker build -t devops-lab8-app:1.0 .`
2. `02-docker-images-size.png` — Kết quả `docker images devops-lab8-app` (so sánh multi-stage `1.0` vs `fat`)
3. `03-compose-ps.png` — Kết quả `docker compose ps` (3 services `app`, `redis`, `nginx` đang chạy)
4. `04-docker-hub.png` — Giao diện Docker Hub hiển thị repo `devops-lab8-app` và tags (`1.0`, `latest`)
5. `05-jenkins-cd-pipeline.png` — Jenkins Stage View hiển thị 6 stages CD màu xanh
6. `06-verify-deploy.png` — Kết quả `curl http://localhost/` hoặc `curl http://localhost:3002/`
7. `07-ci-vs-cd-table.png` — Bảng so sánh CI vs CD (trong `Lab8_Report.md` / `README.md`)
