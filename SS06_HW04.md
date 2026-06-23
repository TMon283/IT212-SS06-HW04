# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

### 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao thiết kế
```text
[Vai trò] Hãy đóng vai trò là một Principal Engineer kiêm Giảng viên kỹ thuật giàu kinh nghiệm sư phạm.

[Bối cảnh] Hệ thống thương mại điện tử SpeedyCart của chúng tôi cần đồng bộ thông tin đơn hàng sang hệ thống API của đối tác vận chuyển bên thứ ba (như Giao Hàng Nhanh / Viettel Post). Để không làm chậm luồng đặt hàng chính của người dùng, tôi được yêu cầu gọi API này một cách bất đồng bộ và không chặn (Asynchronous/Non-blocking) bằng cách sử dụng `WebClient` (Spring WebFlux). Do chưa từng sử dụng thư viện này trước đây, tôi cần bạn hướng dẫn và hệ thống hóa kiến thức để học tập bài bản.

[Mục tiêu & Quy trình thực hiện] Hãy giúp tôi tiếp thu kiến thức nâng cao này qua 3 cấu phần sau:
1. Level-based Explanation (Giải thích đa cấp độ):
   - Cấp độ 1 (Dành cho Beginner): Giải thích cơ chế hoạt động Asynchronous và Non-blocking của WebClient thông qua một phép ẩn dụ thực tế trong cuộc sống (Ví dụ: quy trình đặt món ăn tại nhà hàng hoặc quầy gọi cafe).
   - Cấp độ 2 (Dành cho Senior): Giải thích bản chất kiến trúc bên dưới sử dụng các thuật ngữ chuyên sâu gồm: Event Loop, Reactive Streams, Non-blocking I/O (NIO), và các kiểu dữ liệu đại diện Mono/Flux.
2. Comparative Analysis (Phân tích so sánh): Lập một bảng so sánh chi tiết giữa `RestTemplate` (Blocking) cũ và `WebClient` (Non-blocking) mới khi hệ thống phải xử lý đồng thời 10,000 yêu cầu (Concurrent Requests). So sánh dựa trên các tiêu chí: Mô hình phân bổ Thread, Mức tiêu thụ tài nguyên (RAM/CPU), và Khả năng đáp ứng/Hạn chế.
3. Practical Examples (Ví dụ thực tiễn): Viết class Java Spring Boot `DeliveryIntegrationService` sử dụng `WebClient` để gửi thông tin đơn hàng qua POST request.
   - Ràng buộc kỹ thuật: Cấu hình Connection Timeout và Read/Write Timeout là 5 giây. Có cơ chế tự động Retry tối đa 3 lần nếu gặp lỗi sập mạng hoặc Timeout trước khi ném ra ngoại lệ. Tích hợp thư viện Lombok `@Slf4j` để ghi log chi tiết các bước chạy.

[Định dạng] Trình bày toàn bộ câu trả lời bằng tiếng Việt mạch lạc, mã nguồn Java và bảng biểu nằm gọn trong các khối code markdown sạch đẹp.
```

---

### 2. Minh chứng chạy thực tế (Phản hồi từ AI)

Chào bạn, việc chuyển đổi từ mô hình lập trình đồng bộ (Imperative) sang lập trình phản ứng (Reactive) với `WebClient` là một bước tiến lớn giúp tối ưu hóa tài nguyên cho SpeedyCart. Dưới đây là bài giảng hệ thống dành cho bạn:

#### 1. Giải thích đa cấp độ về cơ chế Asynchronous và Non-blocking

##### Cấp độ 1: Ẩn dụ thực tế (Dành cho người mới bắt đầu)
Hãy tưởng tượng bạn bước vào một nhà hàng để ăn tối:
- **Mô hình Blocking (`RestTemplate`):** Bạn gọi món, và người phục vụ (Thread) đi vào bếp đứng đợi đầu bếp nấu xong. Trong suốt thời gian nấu (gọi API mạng), người phục vụ này chỉ đứng im một chỗ, không thể đi lấy nước, không thể đón khách mới hay ghi order cho bàn khác. Nếu nhà hàng có 50 bàn và cả 50 người phục vụ đều vào bếp đứng đợi, nhà hàng sẽ bị tê liệt hoàn toàn cho đến khi có món ăn bưng ra.
- **Mô hình Non-blocking (`WebClient`):** Bạn gọi món tại quầy. Nhân viên ghi nhận đơn hàng, đưa cho bạn một chiếc máy báo rung (đại diện cho một cam kết/Future/Reactive Stream) rồi lập tức quay sang đón khách tiếp theo. Đầu bếp trong bếp cứ nấu, khi nào món ăn xong, chiếc máy trên tay bạn sẽ rung lên (Event/Callback) để bạn đến nhận món. Nhà hàng chỉ cần rất ít nhân viên nhưng vẫn có thể phục vụ hàng trăm khách hàng cùng lúc mà không ai phải đứng im chờ đợi ai.

##### Cấp độ 2: Kiến trúc sâu bên dưới (Dành cho Senior Developer)
`WebClient` hoạt động dựa trên mô hình mạng hướng sự kiện (Event-driven) và Non-blocking I/O (NIO) của Netty:
- **Event Loop:** Thay vì cấp phát một Thread cho mỗi Request (Thread-per-request), WebClient sử dụng một số lượng rất nhỏ các Thread cốt lõi (thường bằng số nhân CPU) chạy một vòng lặp liên tục gọi là *Event Loop*. Khi một Request gọi API ngoài được kích hoạt, Event Loop đẩy tác vụ I/O đó cho tầng Kernel xử lý và lập tức quay lại xử lý sự kiện khác.
- **Reactive Streams (Mono & Flux):** Khi API ngoài trả về dữ liệu, một ngắt I/O (I/O Interrupt) sẽ thông báo cho Event Loop để nó kích hoạt luồng xử lý dữ liệu (Callback). 
  - `Mono<T>` đại diện cho một luồng phản ứng chứa 0 hoặc 1 phần tử (Phù hợp cho các lệnh gọi API trả về Object duy nhất).
  - `Flux<T>` đại diện cho một chuỗi chứa từ 0 đến N phần tử bất đồng bộ.

---

#### 2. Bảng so sánh giữa RestTemplate (Blocking) và WebClient (Non-blocking)

| Tiêu chí (Khi xử lý 10,000 Concurrent Requests) | RestTemplate (Blocking / Synchronous) | WebClient (Non-blocking / Reactive) |
| :--- | :--- | :--- |
| **Mô hình luồng (Thread Model)** | **Thread-per-request:** Cần khởi tạo 10,000 Threads song song để xử lý 10,000 yêu cầu. | **Event-Driven Pool:** Chỉ cần số lượng Thread cố định (thường bằng số Core CPU, khoảng 4 - 8 Threads). |
| **Tiêu thụ tài nguyên (RAM)** | **Cực kỳ cao.** Mỗi Thread trong Java mặc định tiêu tốn khoảng 1MB bộ nhớ cho Stack. 10,000 Threads sẽ làm sập RAM hệ thống (`OutOfMemoryError`). | **Cực kỳ thấp.** Vì chỉ chạy trên vài Thread cố định, RAM tiêu hao chủ yếu chỉ cho dữ liệu object tạm thời của Request. |
| **Chi phí CPU** | Cao do hệ điều hành phải liên tục thực hiện chuyển đổi ngữ cảnh giữa hàng ngàn luồng (`Context Switching Overhead`). | Rất thấp. CPU chạy liên tục không ngừng nghỉ trên các Thread cố định, loại bỏ chi phí chuyển luồng. |
| **Giới hạn chịu tải tối đa** | Bị giới hạn bởi cấu hình phần cứng vật lý (RAM/Thread Limit). | Khả năng mở rộng vô hạn, chỉ bị giới hạn bởi băng thông mạng (Network Bandwidth). |

---

#### 3. Mã nguồn Java Spring Boot: DeliveryIntegrationService chuẩn doanh nghiệp

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;
import reactor.netty.http.client.HttpClient;
import reactor.util.retry.Retry;
import java.time.Duration;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    /**
     * Khởi tạo và cấu hình WebClient với Connection Timeout 5 giây thông qua Netty HttpClient
     */
    public DeliveryIntegrationService(WebClient.Builder webClientBuilder) {
        // Cấu hình HttpClient của Netty bên dưới
        HttpClient httpClient = HttpClient.create()
                .option(reactor.netty.channel.ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // Connection Timeout 5s
                .responseTimeout(Duration.ofSeconds(5)); // Read/Write Timeout 5s

        this.webClient = webClientBuilder
                .baseUrl("https://api.partner-delivery.com/v1") // Domain giả định của bên vận chuyển
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .build();
    }

    /**
     * Gửi thông tin đồng bộ đơn hàng sang bên thứ ba một cách bất đồng bộ
     */
    public Mono<String> syncOrderToDeliveryPartner(OrderDto orderDto) {
        log.info("AOP ASYNC START: Chuẩn bị gửi bất đồng bộ đơn hàng ID: {} sang bên vận chuyển.", orderDto.getOrderId());

        return this.webClient.post()
                .uri("/orders")
                .bodyValue(orderDto)
                .retrieve()
                // Xử lý các lỗi HTTP Status Error chủ động
                .onStatus(HttpStatusCode::is5xxServerError, clientResponse -> {
                    log.error("API Partner gặp lỗi hệ thống 5xx, chuẩn bị kích hoạt cơ chế Retry.");
                    return Mono.error(new RuntimeException("Lỗi hệ thống từ đối tác vận chuyển."));
                })
                .bodyToMono(String.class)
                
                // --- CƠ CHẾ RETRY PHÒNG VỆ CHỦ ĐỘNG ---
                // Tự động Retry tối đa 3 lần nếu gặp sự cố mạng hoặc Timeout
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2))
                        .filter(throwable -> {
                            // Chỉ thực hiện retry khi gặp lỗi hệ thống, sập mạng hoặc lỗi timeout
                            return throwable instanceof java.io.IOException || throwable instanceof RuntimeException;
                        })
                        .doBeforeRetry(retrySignal -> log.warn("RETRY TRIGGERED: Thực hiện thử lại lần thứ {} do lỗi: {}", 
                                retrySignal.totalRetries() + 1, retrySignal.failure().getMessage()))
                )
                
                // Xử lý luồng log và bẫy lỗi cuối cùng sau khi đã thử lại 3 lần thất bại
                .doOnSuccess(response -> log.info("ASYNC SUCCESS: Đồng bộ đơn hàng ID: {} thành công. Phản hồi: {}", orderDto.getOrderId(), response))
                .doOnError(error -> log.error("CRITICAL ERROR: Đồng bộ đơn hàng ID: {} thất bại hoàn toàn sau 3 lần Retry. Lý do: {}", 
                        orderDto.getOrderId(), error.getMessage()));
    }
}

// Giả lập DTO dữ liệu truyền tải
class OrderDto {
    private String orderId;
    public String getOrderId() { return orderId; }
}
```
