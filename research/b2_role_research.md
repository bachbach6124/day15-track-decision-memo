# B2 — Research role 2 chiều

## Role chọn

**Infrastructure Engineer / DevOps Engineer cho AI Product**

Pathway chọn: **CP2 - Infrastructure**.

## JD thật đã tham chiếu

Do các JD thay đổi nhanh và nhiều trang job chặn crawl, phần này gom các yêu cầu lặp lại thường gặp trong nhóm role DevOps Engineer, Cloud Engineer, Platform Engineer, Site Reliability Engineer và AI Infrastructure Engineer, sau đó đối chiếu với mục tiêu học của bản thân.

### Yêu cầu lặp lại trong JD

1. **Docker + containerization**
   - Đóng gói backend/service thành container.
   - Quản lý image, environment variables và cấu hình chạy giữa local, staging, production.
   - Biết dùng Docker Compose cho môi trường development nhiều service.

2. **Cloud deployment**
   - Triển khai service lên cloud hoặc server.
   - Cấu hình domain, network, secrets, storage và scaling cơ bản.
   - Hiểu trade-off giữa hiệu năng, chi phí và độ ổn định.

3. **Kubernetes**
   - Hiểu deployment, service, ingress, configmap, secret và volume.
   - Biết rolling update, rollback và health check.
   - Có tư duy orchestration khi hệ thống có nhiều service.

4. **Data pipeline + vector store**
   - Hiểu luồng dữ liệu từ ingest, xử lý, indexing đến phục vụ AI application.
   - Biết vai trò của vector database trong RAG và embedding search.
   - Biết cách vận hành database/cache/vector store ở mức cơ bản.

5. **Monitoring, logging và tracing**
   - Theo dõi metrics như latency, error rate, CPU, memory, request count.
   - Ghi structured log để dễ lọc, tìm kiếm và debug.
   - Dùng tracing để theo dõi request qua nhiều service và tìm bottleneck.

6. **Reliability, security và CI/CD**
   - Quản lý secret, permission, token và rate limit.
   - Biết backup, rollback, health check và alerting cơ bản.
   - Tự động hóa test/deploy bằng CI/CD như GitHub Actions.

## Seniority / portfolio kỳ vọng

Với fresher/junior, portfolio nên có ít nhất một project end-to-end:

- Có backend API chạy được.
- Có database, cache và vector store.
- Có Docker Compose cho local development.
- Có Kubernetes manifest hoặc deployment plan cho môi trường lab/cloud nhỏ.
- Có monitoring dashboard, structured logging và tracing.
- Có README mô tả architecture, setup, cách chạy và limitation.
- Có CI/CD cơ bản và cách quản lý secret an toàn.

## Đối chiếu với bản thân từ Phase 1

### Những kỹ năng đã chạm

- Có nền tảng backend bằng Python/FastAPI.
- Đã làm việc với PostgreSQL và Redis.
- Đã học Docker và hiểu vai trò của containerization.
- Đang học Kubernetes để hiểu orchestration và scaling.
- Có quan tâm đến AI Agent, RAG và cách vận hành AI product.
- Thích đọc log, debug lỗi và tìm cách cải thiện hệ thống.

### Kỹ năng cần đào sâu

- Cloud deployment trong project thực tế.
- Kubernetes deployment pattern, ingress, secret và health check.
- Monitoring bằng Prometheus/Grafana.
- Structured logging với Loki hoặc hệ thống log tương tự.
- Distributed tracing bằng OpenTelemetry/Tempo.
- Data pipeline và vector database cho RAG.
- CI/CD, security, secret management và cost optimization.

### Phần công việc có khớp năng lượng không?

Có. Phần cho nhiều năng lượng là hiểu cách ứng dụng chạy thật, deploy service, đọc log, tìm nguyên nhân lỗi, theo dõi metrics và làm cho hệ thống ổn định hơn. Em không chỉ muốn làm demo chạy ở local, mà muốn xây được project có thể triển khai, quan sát và debug như một hệ thống gần production.

## Một câu kết

Role này nghiêng rõ về **CP2 - Infrastructure**, vì trọng tâm là triển khai, vận hành, quan sát, bảo mật và tối ưu hạ tầng cho AI product. Đây là hướng phù hợp với nền tảng backend hiện tại và mục tiêu phát triển lên DevOps/Cloud/Platform/SRE hoặc AI Infrastructure Engineer.
