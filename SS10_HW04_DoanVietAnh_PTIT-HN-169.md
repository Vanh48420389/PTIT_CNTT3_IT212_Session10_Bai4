\[Vai trò\]  
Hãy đóng vai một Kiến trúc sư Hệ thống (System Architect) và Chuyên gia Phân tích Nghiệp vụ (Business Analyst) chuyên thiết kế hạ tầng cho các nền tảng thương mại điện tử chịu tải cao (High-Traffic/Flash Sale).  
\[Mục tiêu\]  
Viết phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements \- NFR) cho hệ thống backend \`Guai-api\` của dự án Shop AI. Hệ thống đang chuẩn bị hạ tầng cho các sự kiện có lượng truy cập đột biến và cần các tiêu chuẩn kỹ thuật khắt khe.  
\[Ràng buộc nội dung\]  
Bắt buộc phân tích và đưa ra chỉ tiêu kỹ thuật định lượng (đo lường được) cho 3 khía cạnh trọng tâm sau:  
1\. Thời gian phản hồi (Response Time): Đưa ra giới hạn thời gian phản hồi tối đa (ở phân vị P95) cho các endpoint tra cứu và tìm kiếm sản phẩm.  
2\. Hiệu suất cơ sở dữ liệu MySQL: Thiết lập chỉ tiêu thời gian truy vấn đọc/ghi và BẮT BUỘC đề xuất chiến lược Indexing cụ thể để tối ưu truy vấn trong lúc traffic cao.  
3\. Luồng xác thực JWT (Bảo mật & Độ trễ): Quy định độ trễ tối đa cho việc cấp phát/xác thực token và các tiêu chuẩn bảo mật bắt buộc đối với luồng JWT này.  
\[Định dạng đầu ra\]  
Chỉ xuất kết quả dưới dạng Bảng Markdown (Markdown Table) chuyên nghiệp, bao gồm các cột:   
\- Mã NFR (ID)  
\- Khía cạnh (Aspect)  
\- Mô tả Yêu cầu (Detailed Requirement)  
\- Chỉ tiêu kỹ thuật (Metrics / KPIs)  
\- Chiến lược & Giải pháp đề xuất (Strategy & Solutions) 

| Mã NFR (ID) | Khía cạnh (Aspect) | Mô tả Yêu cầu (Detailed Requirement) | Chỉ tiêu kỹ thuật (Metrics / KPIs) | Chiến lược & Giải pháp đề xuất (Strategy & Solutions) |
| ----- | ----- | ----- | ----- | ----- |
| **NFR-001** | **Thời gian phản hồi (Response Time)** | Đảm bảo hệ thống Guai-api phản hồi cực nhanh đối với các tác vụ có lưu lượng truy cập lớn nhất (tra cứu danh mục, xem chi tiết và tìm kiếm sản phẩm) trong các sự kiện Flash Sale để không làm gián đoạn trải nghiệm mua sắm. | \- **P95 Response Time:** ≤ 200ms (95% lượng request phải được trả về dưới 200ms). \- **P99 Response Time:** ≤ 500ms. \- **Throughput:** Hỗ trợ tối thiểu 10,000 RPS (Requests Per Second) trên các endpoint tìm kiếm/tra cứu. \- **Error Rate:** \< 0.1% trong điều kiện tải tối đa. | \- **Caching Đa Tầng:** Áp dụng Redis Cluster để cache dữ liệu tĩnh (thông tin sản phẩm, cấu hình). Sử dụng cơ chế Cache-Aside và Local Cache (Caffeine) cho dữ liệu cực nóng. \- **Search Engine:** Không tìm kiếm full-text bằng MySQL (LIKE %...%), bắt buộc đẩy dữ liệu sang Elasticsearch hoặc OpenSearch để xử lý query tìm kiếm. \- **Load Shedding:** Tích hợp API Gateway với thuật toán Rate Limiting (Token Bucket) và Circuit Breaker (Resilience4j) để chặn spam request. |
| **NFR-002** | **Hiệu suất cơ sở dữ liệu MySQL** | Tối ưu hóa thời gian thực thi truy vấn đọc/ghi, ngăn chặn tình trạng nghẽn cổ chai (bottleneck) và Deadlock tại các bảng cốt lõi (Sản phẩm, Đơn hàng, Tồn kho) khi traffic tăng đột biến. | \- **Read Latency:** ≤ 20ms cho mỗi query đọc. \- **Write Latency:** ≤ 50ms cho mỗi query ghi/cập nhật. \- **CPU Utilization:** Dưới 75% trên Database Server trong giờ cao điểm. \- **Slow Queries:** 0 query nào vượt quá 1 giây không được cache. | \- **Chiến lược Indexing Bắt Buộc:**  1\. Composite Indexing: Xây dựng index phức hợp cho các mệnh đề WHERE, ORDER BY đi liền nhau (Ví dụ: idx\_category\_status\_created(category\_id, status, created\_at)). 2\. Covering Indexes: Đảm bảo các query tra cứu nhanh chỉ đọc từ cây Index mà không phải tra cứu lại bảng gốc (tránh Table Lookup/Row Fetch). 3\. Tránh Index rác: Không đánh index trên các cột có độ chọn lọc thấp (Low Cardinality) như is\_active hay gender. \- **Kiến trúc DB:** Phân tách Master-Slave (Read-Write Splitting). Master chuyên xử lý đơn/ghi tồn kho, các Node Slave phục vụ truy vấn đọc. Sử dụng Connection Pooling (HikariCP) với thông số max-pool-size được tuning chính xác. |
| **NFR-003** | **Luồng xác thực JWT (Bảo mật & Độ trễ)** | Cấp phát và xác thực định danh (Authorization) thông qua JWT phải diễn ra mượt mà, độ trễ cực thấp trên từng request nhưng vẫn phải tuân thủ các chuẩn an ninh chống lại tấn công giả mạo (Spoofing) hay đánh cắp phiên (Session Hijacking). | \- **Verify Latency:** Thời gian giải mã và xác thực token trên mỗi request ≤ 5ms. \- **Issue/Refresh Latency:** Thời gian cấp phát mới hoặc làm mới token (Login/Refresh) ≤ 150ms. \- **Token TTL:** Access Token tồn tại cực ngắn (10 \- 15 phút), Refresh Token giới hạn trong 7 ngày. |  |

