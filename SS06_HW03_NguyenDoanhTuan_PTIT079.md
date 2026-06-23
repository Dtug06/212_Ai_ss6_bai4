# BÀI 4: THỰC HÀNH TÍCH HỢP API VẬN CHUYỂN BẤT ĐỒNG BỘ

## Technical Learning Prompts

---

# 1. Phân tích bối cảnh

Hệ thống SpeedyCart sau khi đặt hàng thành công cần gửi dữ liệu đơn hàng sang đối tác vận chuyển.

Nếu gọi API vận chuyển theo kiểu đồng bộ:

* Người dùng phải chờ.
* Tăng thời gian phản hồi.
* Dễ nghẽn Thread.
* Khó mở rộng khi lượng đơn lớn.

Tech Lead yêu cầu:

* Gọi API bất đồng bộ.
* Không chặn luồng xử lý.
* Tự động retry.
* Ghi log lỗi.
* Chịu được tải lớn.

Đây là bài toán phù hợp với kỹ thuật **Technical Learning Prompt** gồm:

1. Level-based Explanation.
2. Comparative Analysis.
3. Practical Examples.
4. Context-specific Learning.

---

# 2. Prompt học kiến thức kỹ thuật

## Vai trò

Bạn là Senior Java Reactive Developer và Technical Mentor.

---

## Nhiệm vụ

### 1. Level-based Explanation

Giải thích WebClient và Non-blocking ở hai cấp độ:

#### Level 1

Dành cho người mới.

* Sử dụng ví dụ thực tế.
* Sử dụng phép ẩn dụ nhà hàng.

#### Level 2

Dành cho Senior Developer.

Giải thích:

* Event Loop.
* Reactive Streams.
* Publisher.
* Subscriber.
* Mono.
* Flux.
* Backpressure.

---

### 2. Comparative Analysis

Lập bảng so sánh:

* RestTemplate.
* WebClient.

Tiêu chí:

* Thread.
* RAM.
* Tốc độ.
* Khả năng mở rộng.
* 10.000 request đồng thời.

---

### 3. Practical Examples

Viết class:

```text id="vjjh9j"
DeliveryIntegrationService
```

Yêu cầu:

* Spring Boot.
* WebClient.
* POST Request.
* Timeout 5 giây.
* Retry 3 lần.
* Logging @Slf4j.
* Xử lý Exception.
* Non-blocking.

---

## Yêu cầu đầu ra

1. Giải thích 2 cấp độ.
2. Bảng so sánh.
3. Mã nguồn đầy đủ.
4. Kết luận.

---

# 3. Minh chứng phản hồi AI

# Level 1: Giải thích cho người mới

Hãy tưởng tượng bạn đi nhà hàng.

## RestTemplate

Bạn gọi món và đứng chờ nhân viên.

Trong lúc chờ:

* Không làm việc khác.
* Bị chặn.

Đây gọi là:

```text id="q8dxyu"
Blocking
```

---

## WebClient

Bạn gọi món.

Nhân viên đưa số thứ tự.

Bạn quay lại bàn:

* Nói chuyện.
* Làm việc khác.

Khi món xong:

* Nhà hàng gọi bạn.

Đây gọi là:

```text id="xzyjfr"
Non-blocking
```

---

# Level 2: Giải thích cho Senior Developer

WebClient sử dụng:

* Reactive Streams.
* Netty Event Loop.
* Publisher-Subscriber.

---

## Event Loop

Một số ít Thread xử lý:

* Hàng nghìn kết nối.
* Không block.

---

## Mono

Đại diện:

```text id="8l0sl9"
0 hoặc 1 kết quả.
```

Ví dụ:

```java id="3g44eu"
Mono<DeliveryResponse>
```

---

## Flux

Đại diện:

```text id="q06pkf"
0 tới N phần tử.
```

Ví dụ:

```java id="7uqvns"
Flux<Order>
```

---

## Reactive Streams

Luồng:

```text id="n29clz"
Publisher → Subscriber
```

---

## Backpressure

Ngăn hệ thống bị quá tải khi dữ liệu đến quá nhanh.

---

# 4. So sánh RestTemplate và WebClient

| Tiêu chí         | RestTemplate         | WebClient    |
| ---------------- | -------------------- | ------------ |
| Kiểu xử lý       | Blocking             | Non-blocking |
| Thread           | 1 request = 1 thread | Event Loop   |
| RAM              | Cao                  | Thấp         |
| Hiệu năng        | Trung bình           | Rất cao      |
| 10.000 request   | Khó xử lý            | Tốt          |
| Khả năng mở rộng | Thấp                 | Cao          |
| Reactive         | Không                | Có           |
| Spring tương lai | Deprecated           | Khuyến nghị  |

---

## Khi xử lý 10.000 request

### RestTemplate

```text id="0y86zi"
10.000 request
≈ 10.000 thread
RAM rất lớn
```

---

### WebClient

```text id="v15g8o"
10.000 request
≈ vài chục Event Loop Thread
```

---

# 5. WebClient Configuration

```java id="o1hmxg"
@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient() {

        HttpClient httpClient =
                HttpClient.create()
                        .responseTimeout(
                                Duration.ofSeconds(5));

        return WebClient.builder()
                .clientConnector(
                        new ReactorClientHttpConnector(
                                httpClient))
                .build();
    }
}
```

---

# 6. DeliveryIntegrationService

```java id="v5g8yc"
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;

import reactor.core.publisher.Mono;

import java.time.Duration;

@Service
@Slf4j
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public Mono<DeliveryResponse>
    sendOrder(OrderRequest request) {

        log.info(
                "Sending order {}",
                request.getOrderId());

        return webClient
                .post()
                .uri(
                  "https://api.delivery.com/orders")
                .bodyValue(request)
                .retrieve()
                .bodyToMono(
                        DeliveryResponse.class)

                .timeout(
                        Duration.ofSeconds(5))

                .retry(3)

                .doOnSuccess(
                        response ->
                                log.info(
                                        "Delivery success"))

                .doOnError(
                        ex ->
                                log.error(
                                        "Delivery failed",
                                        ex));
    }
}
```

---

# 7. Retry nâng cao

```java id="e5qplh"
.retryWhen(
    Retry.fixedDelay(
            3,
            Duration.ofSeconds(2))
)
```

---

# Ví dụ log thành công

```text id="zqzcuh"
INFO Sending order 1001
INFO Delivery success
```

---

# Ví dụ log lỗi

```text id="n2c1nh"
INFO Sending order 1001
ERROR Delivery failed
TimeoutException
```

---

