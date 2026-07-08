# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Kiến trúc sư Giải pháp Phần mềm (Solutions Architect) chuyên nghiệp. Tôi đang xây dựng một dịch vụ gửi thông báo (Notification Service) bằng Spring Boot để gửi email và SMS khuyến mãi đến khoảng 1 triệu người dùng. Nếu gửi đồng bộ (Synchronous) thì hệ thống chắc chắn bị nghẽn (Timeout). Tôi cần một giải pháp xử lý bất đồng bộ (Asynchronous processing).

Hãy phân tích kiến trúc cho bài toán này thông qua 3 kỹ thuật sau:
1. **Multiple Options (Nhiều phương án):** Hãy đề xuất ít nhất 3 phương án kiến trúc bất đồng bộ khác nhau có thể tích hợp với Spring Boot (ví dụ: dùng @Async cục bộ, dùng Message Queue bên ngoài, hoặc giải pháp lập lịch tác vụ qua Cơ sở dữ liệu).
2. **Trade-offs (Đánh giá ưu nhược điểm):** Hãy lập bảng so sánh chi tiết giữa 3 phương án trên dựa trên các tiêu chí: Độ phức tạp triển khai, Tính tin cậy (khả năng bảo toàn tin nhắn), Khả năng mở rộng (Scalability), và Tiêu hao tài nguyên hệ thống.
3. **Phân tích giả định (What-if Scenario):** Hãy phân tích kịch bản rủi ro cao sau: "Nếu máy chủ Spring Boot đột ngột bị sập (crash) khi đang gửi dở hàng trăm nghìn thông báo, hoặc nếu nhà cung cấp dịch vụ Email/SMS bên thứ ba phản hồi rất chậm/nghẽn". Mỗi phương án trong 3 phương án trên sẽ đối phó với rủi ro này như thế nào?

Cuối cùng, hãy đưa ra khuyến nghị phương án tối ưu nhất kèm theo mã nguồn Java Spring Boot mẫu đại diện cho giải pháp được đề xuất đó.
```

---

## 2. Kết quả phân tích kiến trúc và mã nguồn do AI sinh ra

### Phản hồi từ AI:

> ### 1. Đề xuất 3 Phương án Kiến trúc (Multiple Options)
> * **Phương án 1: Sử dụng `@Async` (In-memory Thread Pool):** Sử dụng hồ chứa luồng (thread pool) cục bộ của Spring Boot để xử lý bất đồng bộ trực tiếp trong bộ nhớ RAM của ứng dụng.
> * **Phương án 2: Sử dụng Message Queue (RabbitMQ / Apache Kafka):** Đẩy thông báo thành các message vào hàng đợi trung gian (Message Broker). Ứng dụng Spring Boot sẽ có các worker lắng nghe và xử lý tiêu thụ tin nhắn từ hàng đợi này một cách bất đồng bộ.
> * **Phương án 3: Sử dụng DB-backed Job Scheduler (Spring Batch + DB / Quartz):** Lưu trạng thái của 1 triệu thông báo cần gửi vào cơ sở dữ liệu (Database) với trạng thái `PENDING`. Dùng một tác vụ định kỳ quét cơ sở dữ liệu theo lô (chunk-based) và thực hiện gửi.

---

### 2. Bảng so sánh và Đánh giá Ưu/Nhược điểm (Trade-offs)

| Tiêu chí so sánh | Phương án 1: `@Async` (In-memory) | Phương án 2: Message Queue (RabbitMQ) | Phương án 3: DB-backed Job (Quartz/Batch) |
| :--- | :--- | :--- | :--- |
| **Độ phức tạp triển khai** | **Cực thấp**: Chỉ cần cấu hình Annotation `@EnableAsync` và `@Async` của Spring. | **Trung bình - Cao**: Cần cài đặt và duy trì cụm máy chủ trung gian (Broker RabbitMQ/Kafka). | **Trung bình**: Cần thiết kế bảng DB, viết logic quét DB theo lô (batch/chunk) và lập lịch. |
| **Tính tin cậy (Bảo toàn tin)** | **Rất thấp**: Nếu ứng dụng tắt hoặc sập, toàn bộ hàng đợi trong RAM sẽ bị mất trắng. | **Rất cao**: Message được lưu trữ bền vững (persistent) trên đĩa cứng của Broker, không sợ sập máy chủ worker. | **Rất cao**: Dữ liệu nằm trong DB quan hệ, trạng thái gửi được cập nhật rõ ràng thông qua Transaction. |
| **Khả năng mở rộng** | **Thấp**: Bị giới hạn bởi tài nguyên phần cứng (CPU, RAM) của duy nhất máy chủ chạy ứng dụng. | **Cực kỳ cao**: Dễ dàng nhân bản (scale out) thêm nhiều worker Spring Boot để tiêu thụ hàng đợi nhanh hơn. | **Trung bình**: Bị nghẽn cổ chai ở tốc độ đọc/ghi của Database nếu scale nhiều máy chủ quét trùng lặp. |
| **Tiêu hao tài nguyên** | Ít tiêu hao lúc khởi tạo, nhưng dễ gây lỗi tràn bộ nhớ (OOM) nếu hàng đợi RAM quá lớn. | Tiêu tốn thêm tài nguyên chạy Broker riêng biệt nhưng giải phóng tải RAM cho ứng dụng Spring. | Gây tải lớn lên Database do liên tục thực hiện các truy vấn đọc/ghi cập nhật trạng thái theo lô. |

---

### 3. Phân tích kịch bản giả định (What-if Scenario)

#### Kịch bản A: Máy chủ Spring Boot đột ngột bị sập (Crash) giữa chừng khi đang gửi dở
* **Phương án 1 (`@Async`):** **Thất bại hoàn toàn**. Toàn bộ số lượng thông báo đang nằm trong hàng đợi bộ nhớ RAM (chưa kịp gửi) sẽ biến mất không thể phục hồi.
* **Phương án 2 (Message Queue):** **An toàn**. Các tin nhắn chưa được xử lý vẫn nằm trên hàng đợi RabbitMQ (chế độ bền vững - Durable). Khi máy chủ Spring khởi động lại, các worker sẽ tiếp tục tiêu thụ và gửi tiếp mà không mất tin nào.
* **Phương án 3 (DB-backed):** **An toàn**. Trạng thái của các thông báo vẫn nằm trong DB là `PENDING` hoặc `PROCESSING`. Khi máy chủ hoạt động lại, tiến trình quét sẽ đọc các bản ghi chưa hoàn thành (`status != 'SUCCESS'`) để tiếp tục xử lý.

#### Kịch bản B: Đối tác Email/SMS bên thứ ba bị nghẽn kết nối và phản hồi rất chậm
* **Phương án 1 (`@Async`):** Các luồng (thread) bị giữ chân chờ phản hồi, nhanh chóng làm cạn kiệt (exhaust) Thread Pool. Các yêu cầu gửi mới sẽ bị từ chối và ứng dụng Spring Boot có thể bị sập hoàn toàn vì OutOfMemoryError.
* **Phương án 2 (Message Queue):** Có cơ chế kiểm soát lưu lượng tự nhiên (Backpressure). Worker chỉ kéo số lượng tin nhắn vừa đủ khả năng xử lý. Nếu đối tác lỗi, tin nhắn được đẩy vào Dead Letter Queue (DLQ) để tự động thử lại sau (Retry Policy) mà không làm nghẽn hệ thống.
* **Phương án 3 (DB-backed):** Tiến trình quét theo lô sẽ bị chậm lại nhưng không ảnh hưởng trực tiếp đến người dùng. Chúng ta dễ dàng cập nhật số lần thử lại (retry count) trong bảng DB và tạm dừng tiến trình quét nếu phát hiện lỗi hệ thống diện rộng.

---

### 4. Khuyến nghị và Mã nguồn mẫu sử dụng Message Queue (RabbitMQ)

**Khuyến nghị:** Đối với quy mô **1 triệu người dùng**, phương án **Sử dụng Message Queue (RabbitMQ)** là giải pháp tối ưu nhất để đảm bảo khả năng mở rộng tốt, không làm mất tin nhắn khi sập nguồn và xử lý lỗi gửi lại (retry) cực kỳ linh hoạt.

#### Mã nguồn Java Spring Boot cấu hình gửi bất đồng bộ qua RabbitMQ:

```java
// 1. Lớp Message đại diện cho thông báo cần gửi
import java.io.Serializable;

public class NotificationMessage implements Serializable {
    private String email;
    private String content;

    public NotificationMessage() {}

    public NotificationMessage(String email, String content) {
        this.email = email;
        this.content = content;
    }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getContent() { return content; }
    public void setContent(String content) { this.content = content; }
}

// 2. Lớp gửi Message vào hàng đợi (Publisher)
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Service;

@Service
public class NotificationPublisher {
    
    private final RabbitTemplate rabbitTemplate;
    public static final String QUEUE_NAME = "notification.queue";

    public NotificationPublisher(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    /**
     * Đẩy yêu cầu gửi email vào hàng đợi RabbitMQ (Bất đồng bộ)
     */
    public void publishNotification(NotificationMessage message) {
        // Thực hiện đẩy tin nhắn vào hàng đợi trong vòng vài mili-giây, giải phóng luồng API ngay lập tức
        rabbitTemplate.convertAndSend(QUEUE_NAME, message);
    }
}

// 3. Lớp tiêu thụ và xử lý gửi Email thực tế (Consumer)
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Service;

@Service
public class NotificationConsumer {

    /**
     * Worker tiêu thụ tin nhắn từ hàng đợi để gửi Email thực tế.
     * Có thể scale-out tăng số lượng Worker này lên để xử lý tải 1 triệu bản ghi nhanh hơn.
     */
    @RabbitListener(queues = NotificationPublisher.QUEUE_NAME)
    public void consumeNotification(NotificationMessage message) {
        try {
            // Giả lập logic kết nối đến bên thứ ba để gửi email
            System.out.println("Đang gửi email bất đồng bộ tới: " + message.getEmail());
            Thread.sleep(100); // Giả lập độ trễ kết nối mạng 100ms
            System.out.println("Gửi thành công tới: " + message.getEmail());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            System.err.println("Giao trình bị gián đoạn: " + e.getMessage());
            // Trong thực tế sẽ đẩy vào Dead Letter Queue (DLQ) hoặc thử lại nếu lỗi mạng
        }
    }
}
```
