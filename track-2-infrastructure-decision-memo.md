# Track Decision Memo - CP2: Infrastructure

## Thông tin chung

- **Họ tên:** Đào Xuân Bách
- **Mã sinh viên:** 2A202600640
- **Track chọn:** CP2 - Infrastructure
- **Hướng nghề nghiệp liên quan:** DevOps Engineer, Cloud Engineer, Platform Engineer, Site Reliability Engineer, AI Infrastructure Engineer, MLOps/LLMOps Engineer
- **Mục tiêu:** Phát triển năng lực thiết kế, triển khai, vận hành, giám sát và tối ưu hạ tầng cho AI product trong môi trường gần với production.

---

## B1. Research thị trường tương lai

Sau khi tìm hiểu thị trường lao động, em nhận thấy các vị trí liên quan đến **hạ tầng công nghệ, cloud, DevOps, dữ liệu và AI infrastructure** đang ngày càng quan trọng. Khi doanh nghiệp đưa AI vào sản phẩm thật, họ không chỉ cần người xây model hoặc viết prompt, mà còn cần người có khả năng **triển khai, vận hành, giám sát, debug và giữ cho hệ thống chạy ổn định**.

Theo **World Economic Forum - Future of Jobs Report 2025**, các nhóm kỹ năng liên quan đến **AI, big data, networks, cybersecurity và technology literacy** được dự báo sẽ tiếp tục tăng trưởng. Điều này cho thấy thị trường đang ưu tiên những người vừa hiểu công nghệ, vừa có khả năng làm việc với hệ thống kỹ thuật phức tạp, dữ liệu lớn và hạ tầng số.

Ở mảng cloud-native, **CNCF Annual Cloud Native Survey** cho thấy Kubernetes đang trở thành nền tảng quan trọng cho các workload AI trong môi trường production. Kubernetes không còn chỉ được nhìn như công cụ chạy container, mà dần trở thành lớp hạ tầng để vận hành hệ thống cloud-native, microservice và AI application.

Bên cạnh đó, **Linux Foundation - State of Tech Talent Report 2025** cũng chỉ ra rằng nhiều tổ chức đang gặp khoảng trống kỹ năng ở các mảng **AI, cloud và cybersecurity**. Đây đều là những năng lực có liên quan trực tiếp đến Track 2 Infrastructure.

### Nghề/kỹ năng đang tăng

- Cloud Engineer
- DevOps Engineer
- Platform Engineer
- Site Reliability Engineer
- Data Engineer
- MLOps Engineer
- LLMOps Engineer
- AI Infrastructure Engineer

### Kỹ năng đang khan

- Docker và containerization
- Cloud deployment và cloud operations
- Kubernetes
- Data pipeline cơ bản
- Vector store
- Monitoring
- Structured logging
- Distributed tracing
- CI/CD
- Security và secret management
- Cost optimization

### Kỹ năng/công việc có nguy cơ bị định giá lại

Các công việc chỉ tập trung vào thao tác lặp lại, deploy thủ công, viết code đơn giản hoặc chỉ biết dùng tool ở mức bề mặt có thể bị định giá lại. Khi AI hỗ trợ ngày càng nhiều trong việc viết code và tự động hóa, người làm kỹ thuật cần hiểu sâu hơn về hệ thống, vận hành, bảo mật, reliability và khả năng xử lý sự cố trong production.

### Kết luận B1

Thị trường tương lai không chỉ cần người biết tạo AI product, mà còn cần người biết **đưa sản phẩm AI vào môi trường thật và vận hành lâu dài**. Vì vậy, Track 2 Infrastructure là hướng có tiềm năng tốt vì tập trung vào các năng lực nền tảng như deploy, monitoring, logging, tracing, data pipeline và cloud infrastructure.

---

## B2. Research role 2 chiều

### Role chọn

**Infrastructure Engineer / DevOps Engineer cho AI Product**

Role này tập trung vào việc xây dựng và vận hành nền tảng để sản phẩm AI có thể chạy thật trong môi trường production. Người làm hướng này không nhất thiết phải trực tiếp tạo model AI, nhưng cần đảm bảo hệ thống AI có thể **deploy được, scale được, monitor được, debug được, bảo mật được và hoạt động ổn định**.

---

### Bên ngoài: role này đòi hỏi gì?

Một Infrastructure Engineer cho AI product thường cần những năng lực chính sau:

#### 1. Docker

Biết đóng gói ứng dụng thành container để môi trường chạy nhất quán từ local, staging đến production.

#### 2. Cloud Deploy

Biết triển khai ứng dụng lên môi trường cloud, hiểu cách cấu hình service, domain, environment variables, secrets, network và cơ chế scaling cơ bản.

#### 3. Data Pipeline

Hiểu cách dữ liệu đi qua hệ thống: thu thập, xử lý, lưu trữ, indexing và phục vụ cho AI application.

#### 4. Vector Store

Biết vai trò của vector store trong các hệ thống RAG, embedding search và AI retrieval. Đây là thành phần quan trọng khi xây dựng AI product cần truy xuất tri thức riêng của doanh nghiệp hoặc người dùng.

#### 5. Monitoring

Biết theo dõi sức khỏe hệ thống thông qua metrics như request count, latency, error rate, CPU, memory, database connection và queue length.

#### 6. Structured Logging

Biết ghi log có cấu trúc để dễ tìm kiếm, lọc, debug và phân tích lỗi khi hệ thống chạy thật.

#### 7. Tracing

Biết theo dõi một request khi nó đi qua nhiều service khác nhau để tìm bottleneck, lỗi hoặc điểm chậm trong hệ thống.

#### 8. Reliability, Security và Cost

Có tư duy về độ ổn định, quản lý secret, phân quyền, rate limit, backup, rollback và tối ưu chi phí khi triển khai.

---

### Bên trong: mình đang có gì, thiếu gì, thích gì?

Em thấy bản thân phù hợp với Track 2 Infrastructure vì em quan tâm đến backend, hệ thống, deploy và cách một ứng dụng vận hành sau khi được đưa lên môi trường thật. Em không chỉ muốn dừng ở việc viết code chạy được ở local, mà muốn hiểu cách đưa sản phẩm lên server/cloud, theo dõi lỗi, đo hiệu năng và cải thiện độ ổn định của hệ thống.

#### Điểm em đang có

- Có nền tảng lập trình backend bằng Python/FastAPI.
- Đã làm việc với database và cache như PostgreSQL, Redis.
- Đã học Docker và hiểu vai trò của containerization.
- Đang học Kubernetes để hiểu cách orchestration và scaling hoạt động.
- Có hứng thú với monitoring, logging và tracing.
- Có quan tâm đến AI Agent, RAG, LLM application và cách đưa AI product vào vận hành.
- Thích debug hệ thống, đọc log, tìm nguyên nhân lỗi và cải thiện cách ứng dụng chạy.

#### Điểm em còn thiếu

- Chưa có nhiều kinh nghiệm triển khai cloud trong project thực tế.
- Cần học sâu hơn về Kubernetes và deployment pattern.
- Cần hiểu rõ hơn về data pipeline và vector store.
- Cần luyện thêm monitoring, structured logging và tracing trong project có nhiều thành phần.
- Cần học thêm CI/CD, security, secret management và cost optimization.
- Cần có project hoàn chỉnh chứng minh khả năng triển khai và vận hành AI product.

### Kết luận B2

Track 2 Infrastructure phù hợp với em vì nó nằm đúng giữa các phần em đang quan tâm: **backend + Docker/Kubernetes + cloud deploy + monitoring + AI product**. Đây là hướng có nhu cầu thực tế cao, vì sản phẩm AI muốn chạy ngoài thị trường đều cần một nền tảng hạ tầng ổn định, dễ quan sát và dễ mở rộng phía sau.

---

## B3. Track Decision Memo

### Track em chọn

Em chọn **CP2 - Infrastructure**.

### Lý do chọn

Em chọn Track 2 vì em quan tâm đến cách một sản phẩm công nghệ, đặc biệt là sản phẩm AI, được triển khai và vận hành trong thực tế. Theo em, AI product không chỉ cần model tốt hay prompt tốt, mà còn cần một hệ thống hạ tầng đủ ổn định để chạy lâu dài, dễ theo dõi lỗi, dễ mở rộng và dễ bảo trì khi có người dùng thật.

Track này phù hợp với em vì em đã có nền tảng về backend, database, Redis và Docker. Em cũng đang học Kubernetes và muốn đi sâu hơn vào cloud deploy, monitoring, structured logging và tracing. Đây đều là các kỹ năng cốt lõi của CP2 Infrastructure và cũng là các kỹ năng cần thiết khi vận hành sản phẩm AI.

### Mục tiêu sau khi chọn Track 2

Sau track này, em muốn có khả năng tự triển khai một AI product hoàn chỉnh, từ phần ứng dụng đến phần vận hành, với các thành phần sau:

- Backend API
- Database
- Cache
- Vector store
- Data pipeline cơ bản
- Docker container
- Cloud deployment
- Monitoring dashboard
- Structured logging
- Distributed tracing
- CI/CD cơ bản
- Secret management

### Kỹ năng cần tập trung học

1. **Docker:** đóng gói và chạy ứng dụng nhất quán.
2. **Cloud Deploy:** đưa sản phẩm lên môi trường thật và cấu hình vận hành cơ bản.
3. **Data Pipeline:** xử lý và luân chuyển dữ liệu cho AI product.
4. **Vector Store:** lưu trữ và truy vấn embedding cho RAG.
5. **Monitoring:** theo dõi sức khỏe hệ thống bằng metrics.
6. **Structured Logging:** ghi log rõ ràng, dễ tìm kiếm và debug.
7. **Tracing:** theo dõi request qua nhiều service.
8. **CI/CD:** tự động hóa kiểm thử và triển khai.
9. **Security:** quản lý secret, token, permission và rate limit.
10. **Cost Optimization:** tối ưu tài nguyên khi deploy.

### Kế hoạch học tiếp

Trong giai đoạn tiếp theo, em sẽ tập trung học theo thứ tự ưu tiên:

1. Docker nâng cao
2. Kubernetes cơ bản đến trung cấp
3. Cloud deployment
4. Prometheus và Grafana cho monitoring
5. Structured logging với Loki hoặc hệ thống log tương tự
6. Tracing với OpenTelemetry và Tempo
7. PostgreSQL/Redis monitoring
8. Vector database và data pipeline cho RAG
9. LLM/Agent observability với Langfuse hoặc Phoenix
10. CI/CD và security cơ bản cho production

### Project chứng minh năng lực

Em dự định làm một project AI product quy mô nhỏ nhưng có đầy đủ các phần infrastructure quan trọng:

- AI Agent hoặc RAG application
- Backend bằng FastAPI
- Database PostgreSQL
- Cache Redis
- Vector store
- Docker Compose cho local development
- Kubernetes deployment cho môi trường lab hoặc cloud nhỏ
- Monitoring bằng Prometheus/Grafana
- Logging có cấu trúc
- Tracing request bằng OpenTelemetry
- CI/CD bằng GitHub Actions

Project này sẽ giúp em chứng minh rằng mình không chỉ biết viết ứng dụng AI, mà còn biết triển khai, vận hành, quan sát và debug hệ thống AI trong môi trường gần với thực tế.

### Kết luận cuối

Hướng chuyên sâu phù hợp nhất với em hiện tại là **CP2 - Infrastructure** vì nó tận dụng được nền tảng backend hiện tại, phù hợp với sở thích về hệ thống và có nhu cầu cao trong thị trường lao động. Đây cũng là nền tảng quan trọng để sau này em có thể phát triển lên các vai trò như **DevOps Engineer, Cloud Engineer, Platform Engineer, Site Reliability Engineer hoặc AI Infrastructure Engineer**.

---

## Tài liệu tham khảo

- World Economic Forum. *The Future of Jobs Report 2025*. <https://reports.weforum.org/docs/WEF_Future_of_Jobs_Report_2025.pdf>
- Linux Foundation. *2025 State of Tech Talent Report*. <https://www.linuxfoundation.org/research/open-source-jobs-report-2025>
- Cloud Native Computing Foundation. *CNCF Annual Cloud Native Survey*. <https://www.cncf.io/wp-content/uploads/2026/01/CNCF_Annual_Survey_Report_final.pdf>
- Cloud Native Computing Foundation. *Kubernetes Established as the De Facto Operating System for AI*. <https://www.cncf.io/announcements/2026/01/20/kubernetes-established-as-the-de-facto-operating-system-for-ai-as-production-use-hits-82-in-2025-cncf-annual-cloud-native-survey/>
