1. PHÂN TÍCH CÁC LỖ HỔNG NGHIÊM TRỌNG CỦA ĐOẠN CODE BAN ĐẦU
Lỗi NullPointerException tiềm ẩn: Gọi trực tiếp product.setStock(...) mà không kiểm tra sản phẩm trả về từ findById có bị null hay không (nếu ID không tồn tại).

Thiếu kiểm tra logic nghiệp vụ (Validation): Không kiểm tra số lượng tồn kho trước khi trừ, dẫn đến tình trạng kho bị âm nếu hàng đã hết.

Không quản lý giao dịch (Thiếu tính Atomicity): Không có @Transactional. Nếu bước trừ kho thành công nhưng bước thanh toán paymentGateway.charge() bị lỗi, dữ liệu kho sẽ bị trừ mất mà không được hoàn tác (rollback).

Lỗ hổng bảo mật & thất thoát tài chính: Lưu đơn hàng orderRepository.save(order) xảy ra sau khi đã thanh toán. Nếu lưu đơn lỗi, khách hàng đã bị trừ tiền nhưng hệ thống không hề ghi nhận đơn hàng.

Thiếu hệ thống giám sát (Logging): Hoàn toàn không ghi nhận log quá trình xử lý, gây bất khả thi khi cần debug hoặc tra soát giao dịch lỗi.

2. CHI TIẾT NỘI DUNG 3 LƯỢT PROMPT (REFINEMENT CHAIN)
Lượt Prompt 1: Robustness (Xử lý ngoại lệ & Tính hợp lệ)
Bạn là một Senior Java Developer. Hãy refactor phương thức placeOrder trong lớp OrderPlacementService dưới đây để đảm bảo an toàn dữ liệu:

Kiểm tra dữ liệu đầu vào: order, danh sách mặt hàng, customerId và totalAmount không được null hoặc rỗng.

Kiểm tra tồn kho: Nếu sản phẩm không tồn tại hoặc số lượng tồn kho nhỏ hơn số lượng đặt mua, ném ngoại lệ OutOfStockException.

Bắt lỗi thanh toán: Nếu paymentGateway.charge thất bại, ném ngoại lệ PaymentFailedException.

Lượt Prompt 2: Maintainability & Clean Code (Transaction & Log)
Tiếp tục tối ưu đoạn code ở vòng 1 bằng cách tích hợp các chuẩn công nghệ Spring Boot:

Thêm annotation @Transactional ở cấp phương thức để đảm bảo tính nguyên tử (Atomicity), nếu thanh toán hoặc lưu đơn lỗi thì kho phải rollback.

Đổi thứ tự xử lý: Trừ kho -> Lưu đơn hàng -> Gọi cổng thanh toán để đảm bảo an toàn trạng thái hệ thống.

Tích hợp thư viện Lombok bằng cách dùng @RequiredArgsConstructor để inject dependency và @Slf4j để ghi log tường tận trạng thái ở cấp độ log.info (khi bắt đầu, khi hoàn thành) và log.error (khi gặp ngoại lệ).

Lượt Prompt 3: Context-specific Tuning (Đầu ra chuẩn & Unit Test)
Hoàn thiện vòng cải tiến cuối cùng theo đúng chuẩn Production-ready:

Thay vì trả về void, hãy cập nhật phương thức trả về đối tượng OrderPlacementResult chứa thông tin: success (boolean), orderId, transactionId, và message.

Viết một class JUnit 5 Test (OrderPlacementServiceTest) sử dụng thư viện Mockito để kiểm thử kịch bản thanh toán thất bại. Đảm bảo test case kiểm tra được PaymentFailedException được ném ra và các hàm repository được rollback/gọi đúng cách.

3. MINH CHỨNG CHẠY THỰC TẾ (AI LOG RESPONSE LUYỆN CUỐI)
3.1. Mã nguồn Java OrderPlacementService hoàn chỉnh
Java
package com.speedycart.service;

import com.speedycart.exception.OutOfStockException;
import com.speedycart.exception.PaymentFailedException;
import com.speedycart.model.*;
import com.speedycart.repository.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("Bắt đầu xử lý đặt đơn hàng cho khách hàng: {}", order != null ? order.getCustomerId() : "Null");

        // 1. Kiểm tra dữ liệu đầu vào (Robustness)
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Đơn hàng hoặc danh sách sản phẩm bị rỗng.");
            throw new IllegalArgumentException("Thông tin đơn hàng không hợp lệ.");
        }

        // 2. Trừ kho và cập nhật sản phẩm
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new OutOfStockException("Sản phẩm không tồn tại với ID: " + item.getProductId()));

            if (product.getStock() < item.getQuantity()) {
                log.error("Sản phẩm {} hết hàng. Tồn kho: {}, Đặt mua: {}", product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Sản phẩm " + product.getId() + " không đủ số lượng tồn kho.");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // 3. Lưu đơn hàng trước khi thanh toán để có trạng thái đơn PENDING
        order.setStatus("PENDING");
        Order savedOrder = orderRepository.save(order);

        // 4. Gọi cổng thanh toán (Payment Gateway)
        String transactionId;
        try {
            transactionId = paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            if (transactionId == null || transactionId.isEmpty()) {
                throw new PaymentFailedException("Giao dịch bị từ chối từ cổng thanh toán.");
            }
        } catch (Exception e) {
            log.error("Thanh toán thất bại cho đơn hàng {}. Lý do: {}", savedOrder.getId(), e.getMessage());
            throw new PaymentFailedException("Lỗi thanh toán: " + e.getMessage());
        }

        // 5. Cập nhật trạng thái đơn hàng thành công
        savedOrder.setStatus("SUCCESS");
        savedOrder.setTransactionId(transactionId);
        orderRepository.save(savedOrder);

        log.info("Đặt đơn hàng thành công! OrderID: {}, TransactionID: {}", savedOrder.getId(), transactionId);
        return new OrderPlacementResult(true, savedOrder.getId(), transactionId, "Đặt hàng thành công.");
    }
}
3.2. Lớp kiểm thử JUnit 5 với Mockito (OrderPlacementServiceTest)
Java
package com.speedycart.service;

import com.speedycart.exception.PaymentFailedException;
import com.speedycart.model.*;
import com.speedycart.repository.*;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class OrderPlacementServiceTest {

    @Mock private InventoryRepository inventoryRepository;
    @Mock private PaymentGateway paymentGateway;
    @Mock private OrderRepository orderRepository;

    @InjectMocks private OrderPlacementService orderPlacementService;

    private Order sampleOrder;
    private Product sampleProduct;

    @BeforeEach
    void setUp() {
        OrderItem item = new OrderItem("PROD-01", 2);
        sampleOrder = new Order();
        sampleOrder.setId("ORD-999");
        sampleOrder.setCustomerId("CUST-123");
        sampleOrder.setTotalAmount(new BigDecimal("500000"));
        sampleOrder.setItems(Collections.singletonList(item));

        sampleProduct = new Product("PROD-01", 10); // Tồn kho ban đầu là 10
    }

    @Test
    void testPlaceOrder_PaymentFailed_ShouldThrowExceptionAndRollback() {
        // GIVEN
        when(inventoryRepository.findById("PROD-01")).thenReturn(Optional.of(sampleProduct));
        when(orderRepository.save(any(Order.class))).thenReturn(sampleOrder);
        
        // Giả lập Cổng thanh toán ném ra lỗi ngoại lệ
        when(paymentGateway.charge(anyString(), any(BigDecimal.class)))
                .thenThrow(new RuntimeException("Kết nối mạng bị ngắt quãng"));

        // WHEN & THEN
        assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(sampleOrder);
        });

        // Kiểm tra xem dữ liệu kho có được cập nhật lưu tạm trước khi lỗi không
        verify(inventoryRepository, times(1)).save(sampleProduct);
        assertEquals(8, sampleProduct.getStock()); // Đã trừ đi 2 (Giao dịch rollback sẽ do Spring đảm nhận thực tế)
        
        // Đảm bảo trạng thái đơn hàng không bị cập nhật thành SUCCESS
        assertNotEquals("SUCCESS", sampleOrder.getStatus());
    }
}