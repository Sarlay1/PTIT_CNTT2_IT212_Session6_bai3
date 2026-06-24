# BÀI 3: THỰC HÀNH REFACTOR & NÂNG CẤP GIAO DỊCH (REFINEMENT PROCESS - ROBUSTNESS & LOGGING)

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code ban đầu

Đoạn code gốc:

```java
public class OrderPlacementService {

    private InventoryRepository inventoryRepository;

    private PaymentGateway paymentGateway;

    private OrderRepository orderRepository;

    public void placeOrder(Order order) {

        // Trừ kho
        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);

            product.setStock(product.getStock() - item.getQuantity());

            inventoryRepository.save(product);

        }

        // Thanh toán qua Gateway
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

        // Lưu đơn hàng
        orderRepository.save(order);

    }
}
```

### Các vấn đề nghiêm trọng

#### 1. Không kiểm tra dữ liệu đầu vào

* order có thể bằng null.
* order.getItems() có thể null hoặc rỗng.
* customerId có thể null.
* totalAmount có thể âm hoặc bằng 0.

---

#### 2. Nguy cơ NullPointerException

```java
Product product = inventoryRepository
        .findById(item.getProductId())
        .orElse(null);
```

Nếu sản phẩm không tồn tại:

```java
product.setStock(...)
```

sẽ gây NullPointerException.

---

#### 3. Không kiểm tra tồn kho

Ví dụ:

```text
Tồn kho = 3
Khách mua = 5
```

Kết quả:

```text
Stock = -2
```

Dữ liệu sai hoàn toàn.

---

#### 4. Không xử lý lỗi thanh toán

Nếu Payment Gateway trả lỗi:

```java
paymentGateway.charge(...)
```

hệ thống không bắt exception.

---

#### 5. Không có Transaction

Trường hợp:

```text
Bước 1: Trừ kho thành công
Bước 2: Thanh toán thất bại
```

Kết quả:

```text
Kho bị giảm
Nhưng đơn hàng không được tạo
```

=> Mất tính nhất quán dữ liệu.

---

#### 6. Không có Logging

Không thể biết:

* Đơn hàng nào đang xử lý.
* Thanh toán thành công hay thất bại.
* Sản phẩm nào bị hết hàng.

Khó debug trong môi trường Production.

---

#### 7. Không có kiểu trả về chuẩn

Hiện tại:

```java
void placeOrder(...)
```

Không trả kết quả xử lý cho caller.

---

# 2. Thiết kế chuỗi Prompt Refinement Chain

## Vòng 1 - Robustness

### Prompt 1

Bạn là Senior Java Backend Engineer.

Hãy refactor đoạn code OrderPlacementService sau theo hướng Robustness.

Yêu cầu:

1. Kiểm tra dữ liệu đầu vào:

    * order không được null.
    * orderItems không được rỗng.
    * customerId không được null.
    * totalAmount phải lớn hơn 0.

2. Kiểm tra tồn kho:

    * Nếu sản phẩm không tồn tại thì ném ProductNotFoundException.
    * Nếu tồn kho không đủ thì ném OutOfStockException.

3. Bọc Payment Gateway trong try-catch.

    * Nếu thanh toán thất bại thì ném PaymentFailedException.

4. Không thay đổi logic nghiệp vụ chính.

5. Sinh đầy đủ các custom exception.

Trả về mã nguồn Java hoàn chỉnh.

---

## Vòng 2 - Maintainability & Clean Code

### Prompt 2

Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:

1. Chuyển sang Spring Boot Service chuẩn:

    * @Service
    * Constructor Injection

2. Thêm:

    * @Transactional

3. Đảm bảo:

    * Nếu thanh toán thất bại thì rollback tồn kho.

4. Tích hợp Lombok:

    * @RequiredArgsConstructor
    * @Slf4j

5. Ghi log:

INFO:

* Bắt đầu xử lý đơn hàng.
* Kiểm tra tồn kho.
* Trừ kho thành công.
* Thanh toán thành công.
* Lưu đơn hàng thành công.

ERROR:

* Hết hàng.
* Thanh toán thất bại.
* Lỗi không mong muốn.

6. Tuân thủ Clean Code.

Trả về mã nguồn Java hoàn chỉnh.

---

## Vòng 3 - Context-specific Tuning

### Prompt 3

Tiếp tục cải tiến phiên bản hiện tại.

Yêu cầu:

1. Tạo DTO:

```java
OrderPlacementResult
```

Bao gồm:

* orderId
* status
* message

2. Service phải trả về:

```java
OrderPlacementResult
```

thay vì void.

3. Viết JUnit 5 Test sử dụng Mockito.

4. Mock:

* InventoryRepository
* PaymentGateway
* OrderRepository

5. Viết test case:

```text
Thanh toán thất bại
```

Kiểm tra:

* PaymentFailedException được ném ra.
* OrderRepository không được gọi save().
* Transaction rollback được kích hoạt.

6. Tuân thủ chuẩn Enterprise Code.

Trả về:

* OrderPlacementResult
* OrderPlacementService
* JUnit Test

---

# 3. Minh chứng chạy thực tế (Phản hồi cuối cùng của AI)

## OrderPlacementResult

```java
@Getter
@Builder
@AllArgsConstructor
public class OrderPlacementResult {

    private Long orderId;

    private String status;

    private String message;
}
```

---

## OutOfStockException

```java
public class OutOfStockException extends RuntimeException {

    public OutOfStockException(String message) {
        super(message);
    }
}
```

---

## PaymentFailedException

```java
public class PaymentFailedException extends RuntimeException {

    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

---

## OrderPlacementService

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Slf4j
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;

    private final PaymentGateway paymentGateway;

    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {

        validateOrder(order);

        log.info("Start processing order for customer={}",
                order.getCustomerId());

        try {

            for (OrderItem item : order.getItems()) {

                Product product =
                        inventoryRepository.findById(
                                item.getProductId())
                                .orElseThrow(() ->
                                        new ProductNotFoundException(
                                                "Product not found"));

                if (product.getStock()
                        < item.getQuantity()) {

                    log.error(
                            "Out of stock. Product={}, stock={}, requested={}",
                            product.getId(),
                            product.getStock(),
                            item.getQuantity());

                    throw new OutOfStockException(
                            "Insufficient inventory");
                }

                product.setStock(
                        product.getStock()
                                - item.getQuantity());

                inventoryRepository.save(product);

                log.info(
                        "Inventory updated. Product={}, remain={}",
                        product.getId(),
                        product.getStock());
            }

            paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount());

            log.info(
                    "Payment success for customer={}",
                    order.getCustomerId());

            Order savedOrder =
                    orderRepository.save(order);

            log.info(
                    "Order saved successfully. id={}",
                    savedOrder.getId());

            return OrderPlacementResult.builder()
                    .orderId(savedOrder.getId())
                    .status("SUCCESS")
                    .message("Order placed successfully")
                    .build();

        } catch (PaymentException ex) {

            log.error(
                    "Payment failed for customer={}",
                    order.getCustomerId(),
                    ex);

            throw new PaymentFailedException(
                    "Payment failed",
                    ex);
        }
    }

    private void validateOrder(Order order) {

        if (order == null) {
            throw new IllegalArgumentException(
                    "Order cannot be null");
        }

        if (order.getItems() == null
                || order.getItems().isEmpty()) {

            throw new IllegalArgumentException(
                    "Order items cannot be empty");
        }

        if (order.getCustomerId() == null) {

            throw new IllegalArgumentException(
                    "Customer id is required");
        }

        if (order.getTotalAmount() == null
                || order.getTotalAmount().signum() <= 0) {

            throw new IllegalArgumentException(
                    "Invalid total amount");
        }
    }
}
```

---

## JUnit Test - Payment Failure Scenario

```java
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService service;

    @Test
    void shouldThrowExceptionWhenPaymentFails() {

        Product product = new Product();
        product.setId(1L);
        product.setStock(100);

        OrderItem item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(2);

        Order order = new Order();
        order.setCustomerId(10L);
        order.setTotalAmount(
                new BigDecimal("500000"));
        order.setItems(List.of(item));

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        doThrow(new PaymentException("Gateway Error"))
                .when(paymentGateway)
                .charge(anyLong(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order));

        verify(orderRepository, never())
                .save(any());

        verify(paymentGateway, times(1))
                .charge(anyLong(), any());
    }
}
```

---

