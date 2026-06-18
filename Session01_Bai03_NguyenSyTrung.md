# Bài 3: Đọc hiểu & Dò lỗi qua Prompt

## Prompt mới do em thiết kế

```text
Hãy kiểm tra đoạn code Java dưới đây trong bối cảnh tính thuế VAT 10% cho hóa đơn sản phẩm. Đặc biệt chú ý rủi ro nghiệp vụ khi amount là số âm hoặc bằng 0; hãy giải thích ngắn gọn lỗi logic nếu có và chỉnh sửa lại code Java để chặn các giá trị đầu vào không hợp lệ này.

public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```

## Phản hồi nhận được từ AI

```text
Đoạn code không có lỗi cú pháp, nhưng có lỗi logic nghiệp vụ vì hàm vẫn tính VAT cho amount <= 0. Trong thực tế, giá trị hóa đơn phải lớn hơn 0; nếu amount bằng 0 hoặc là số âm thì cần chặn lại bằng cách báo lỗi đầu vào không hợp lệ.
```

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }

        return amount * 0.1;
    }
}
```
