
---

# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

### 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao do bạn thiết kế

**Prompt:**
> **[Role]** Hãy đóng vai trò là một Senior Spring Boot Developer kiêm Technical Mentor giàu kinh nghiệm.
> **[Goal]** Nhiệm vụ của bạn là hướng dẫn tôi (một lập trình viên mới làm quen với Reactive Programming) cách tích hợp API vận chuyển của bên thứ 3 một cách bất đồng bộ bằng `WebClient` trong Spring WebFlux.
> **[Tasks - Kỹ năng học kỹ thuật]** Hãy trình bày theo 3 phần sau:
> 1. **(Level-based Explanation):** Giải thích cơ chế hoạt động bất đồng bộ và Non-blocking của `WebClient` ở 2 cấp độ:
>    - *Cấp độ 1 (Beginner):* Sử dụng phép ẩn dụ trong cuộc sống thực tế như việc đặt món ăn tại nhà hàng để giải thích.
>    - *Cấp độ 2 (Senior):* Đi sâu vào kỹ thuật với các thuật ngữ cốt lõi: Event Loop, Reactive Streams, Mono/Flux.
> 2. **(Comparative Analysis):** Lập một bảng so sánh chi tiết giữa `RestTemplate` (Blocking) và `WebClient` (Non-blocking). Tiêu chí bắt buộc: Mức tiêu thụ tài nguyên hệ thống (Thread, RAM) và Số lượng kết nối tối đa khi hệ thống phải xử lý 10,000 yêu cầu đồng thời.
> 3. **(Practical Examples):** Viết mã nguồn Java Spring Boot cho class `DeliveryIntegrationService` sử dụng `WebClient` để gửi thông tin đơn hàng (POST request).
>    - **Ràng buộc:** Cấu hình Connection Timeout là 5 giây. Tích hợp cơ chế tự động Retry 3 lần nếu gặp lỗi sập mạng hoặc Timeout trước khi ném ra ngoại lệ. Ghi log các bước bằng `@Slf4j`.
> **[Format]** Trình bày rõ ràng bằng Markdown, sử dụng bảng biểu và khối mã (code block) có chú thích tiếng Việt.

---

### 2. Minh chứng chạy thực tế (Phản hồi từ AI)

Chào bạn, để làm chủ được `WebClient` và tư duy lập trình Reactive, chúng ta sẽ đi từ khái niệm cốt lõi đến so sánh thực tế, và cuối cùng là bắt tay vào viết code chuẩn Production nhé.

#### Phần 1: Giải thích cơ chế Non-blocking của WebClient (Đa cấp độ)

**Cấp độ 1: Dành cho người mới bắt đầu (Phép ẩn dụ Nhà hàng)**
Hãy tưởng tượng bạn đi ăn ở một nhà hàng Fast-food.
* **Cơ chế cũ (Blocking - RestTemplate):** Bạn đến quầy gọi món. Nhân viên thu ngân (Thread) nhận order của bạn, đi vào bếp và **đứng chờ** cho đến khi món ăn nấu xong mới mang ra đưa cho bạn. Trong lúc đó, nhân viên này không thể phục vụ khách hàng nào khác. Khách đông -> cần thuê thêm rất nhiều nhân viên -> tốn kém.
* **Cơ chế mới (Non-blocking - WebClient):** Bạn gọi món, nhân viên thu ngân đưa cho bạn một thiết bị rung (tương đương `Mono`). Nhân viên đó lập tức quay sang nhận order của người tiếp theo. Bạn ra bàn ngồi chờ (không làm nghẽn quầy). Khi bếp nấu xong, thiết bị rung lên (Sự kiện/Callback), bạn ra lấy đồ ăn. Nhờ vậy, chỉ cần 1-2 nhân viên là có thể phục vụ hàng trăm khách hàng cùng lúc.

**Cấp độ 2: Dành cho Senior Developer (Deep Dive)**
`WebClient` hoạt động dựa trên thư viện Project Reactor và máy chủ Netty theo mô hình sự kiện.
* **Event Loop:** Thay vì mô hình "1 Thread per Request", WebClient sử dụng một nhóm nhỏ các luồng (Event Loop Threads). Khi gọi API I/O ra bên ngoài, luồng này không bị block để đợi HTTP response. Nó lập tức được giải phóng để xử lý các tác vụ khác.
* **Reactive Streams:** Khi HTTP response trả về mạng, một sự kiện (event) được kích hoạt đẩy vào Event Loop để tiếp tục xử lý kết quả.
* **Mono/Flux:** Đây là các kiểu dữ liệu trả về của Reactor. `Mono` đại diện cho luồng dữ liệu trả về 0 hoặc 1 phần tử (như 1 HTTP Response), trong khi `Flux` đại diện cho 0 đến N phần tử. Chúng chỉ thực sự thực thi khi có một hàm `.subscribe()` (hoặc Spring tự động subscribe khi trả về cho client).

#### Phần 2: Bảng so sánh RestTemplate và WebClient dưới tải cao

Kịch bản: Hệ thống bị dội bom với **10,000 yêu cầu đồng thời (Concurrent Requests)** gọi sang API Vận chuyển bên thứ ba.

| Tiêu chí | `RestTemplate` (Mô hình Blocking I/O) | `WebClient` (Mô hình Non-blocking I/O) |
| :--- | :--- | :--- |
| **Mô hình luồng (Thread Model)** | One Thread per Request (Cần 10,000 threads). | Event Loop (Chỉ cần số lượng threads bằng số core CPU, vd: 4-8 threads). |
| **Tiêu thụ RAM** | Rất cao. Mỗi thread trong Java tiêu tốn khoảng 1MB bộ nhớ stack. 10,000 reqs = ~10GB RAM chỉ để tạo thread. | Rất thấp. Các request được quản lý dưới dạng Event, tốn vài MB RAM cho hàng vạn request. |
| **Hành vi khi đạt 10,000 reqs** | Nhanh chóng cạn kiệt Thread Pool (Thread Exhaustion), ứng dụng treo cứng, trả về lỗi `Connection refused` hoặc sập do `OutOfMemoryError`. | Vẫn hoạt động mượt mà. Event Loop tiếp nhận và xử lý sự kiện liên tục mà không bị nghẽn hệ thống chính. |
| **Trạng thái luồng** | IDLE (Ngủ/Chờ đợi) trong lúc chờ đối tác vận chuyển phản hồi. | ACTIVE (Luôn hoạt động) xử lý các request/response luân phiên. |

#### Phần 3: Mã nguồn thực tiễn (Practical Example)

Dưới đây là class `DeliveryIntegrationService` sử dụng `WebClient` với cấu hình Timeout 5s và Retry 3 lần an toàn:

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientRequestException;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.time.Duration;
import java.util.concurrent.TimeoutException;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public DeliveryIntegrationService(WebClient.Builder webClientBuilder) {
        // Khởi tạo WebClient với Base URL của đối tác
        this.webClient = webClientBuilder
                .baseUrl("[https://api.shipping-partner.com/v1](https://api.shipping-partner.com/v1)")
                .build();
    }

    /**
     * Gửi thông tin đơn hàng sang đối tác vận chuyển (Non-blocking)
     */
    public Mono<String> syncOrderToDeliveryPartner(OrderDTO order) {
        log.info("Bắt đầu đồng bộ đơn hàng {} sang đối tác vận chuyển...", order.getOrderId());

        return this.webClient.post()
                .uri("/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(order)
                .retrieve()
                .bodyToMono(String.class) // Chuyển đổi HTTP response body thành Mono<String>
                .timeout(Duration.ofSeconds(5)) // Ràng buộc 1: Timeout 5 giây
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2)) // Ràng buộc 2: Retry 3 lần, mỗi lần cách nhau 2s (cấp số nhân)
                        .filter(this::isNetworkOrTimeoutError) // Chỉ retry khi lỗi mạng hoặc timeout
                        .doBeforeRetry(retrySignal -> 
                            log.warn("Đồng bộ thất bại lần {}. Đang thử lại...", retrySignal.totalRetries() + 1))
                )
                .doOnSuccess(response -> log.info("Đồng bộ đơn hàng {} THÀNH CÔNG: {}", order.getOrderId(), response))
                .doOnError(error -> log.error("Đồng bộ đơn hàng {} THẤT BẠI sau các lần thử: {}", order.getOrderId(), error.getMessage()));
    }

    /**
     * Hàm phụ trợ kiểm tra xem lỗi có phải do mạng hoặc timeout hay không
     */
    private boolean isNetworkOrTimeoutError(Throwable throwable) {
        return throwable instanceof TimeoutException || 
               throwable instanceof WebClientRequestException;
    }
}

// DTO mô phỏng
class OrderDTO {
    private String orderId;
    // ... các trường khác
    public String getOrderId() { return orderId; }
}