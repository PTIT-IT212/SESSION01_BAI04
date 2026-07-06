# BT04: Phân tích & Lựa chọn (Tối ưu hóa hiệu năng)

## Đáp án: **Prompt 2**

## Lý do lựa chọn

**Prompt 2** mang lại kết quả tối ưu và chính xác hơn vì tuân thủ đầy đủ tiêu chuẩn thiết kế prompt có mục tiêu và ràng buộc rõ ràng:

| Tiêu chí | Prompt 2 ✅ | Prompt 1 ❌ |
|----------|------------|------------|
| **Mục tiêu cụ thể** | "Chuyển đổi sang Java Stream API" – rõ ràng, đo lường được | "Chạy nhanh hơn" – mơ hồ, không định hướng |
| **Ràng buộc** | "Code ngắn gọn và dễ bảo trì hơn" + "Giải thích lý do tối ưu" | Không có ràng buộc cụ thể |
| **Định hướng đầu ra** | AI biết chính xác cần dùng Stream API, code sẽ nhất quán | AI có thể trả về bất kỳ hướng nào: đổi thuật toán, dùng parallel stream, đổi cấu trúc dữ liệu... không đoán trước được |

### Vì sao Prompt 1 chưa tốt?

Prompt 1 chỉ nói "tối ưu chạy nhanh hơn" – đây là yêu cầu quá chung chung. AI có thể:
- Dùng `parallelStream()` → không cần thiết cho danh sách nhỏ
- Đổi sang thuật toán khác → phức tạp hóa vấn đề
- Thêm cache, đổi cấu trúc dữ liệu → over-engineering

**Nguyên tắc thiết kế prompt trong Lesson 2:** Prompt càng cụ thể về mục tiêu và ràng buộc, đầu ra càng chính xác và nhất quán.

### Kết quả mong đợi từ Prompt 2 (Stream API)

```java
import java.util.List;

public class NumberFinder {

    public static boolean hasLargeNumber(List<Integer> numbers) {
        return numbers.stream().anyMatch(n -> n > 100);
    }

}
```

→ Code giảm từ 6 dòng logic xuống 1 dòng, dễ đọc và dễ bảo trì hơn.
