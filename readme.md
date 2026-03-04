# Báo cáo Kiểm thử Hiệu năng với JMeter

**Mục tiêu:** Hiểu cách sử dụng JMeter để thiết lập kịch bản, chạy kiểm thử tải và phân tích hiệu năng của trang web.

## 1. Môi trường kiểm thử
- **Công cụ kiểm thử:** Apache JMeter (Phiên bản 5.6.3)
- **Hành vi kiểm thử:** Gửi các yêu cầu HTTP GET đến trang chủ và các trang con.
- **Tài nguyên lưu trữ:** Thư mục `/jmeter` trên GitHub Repository.

## 2. Các kịch bản kiểm thử (Test Scenarios)

1. **Thread Group 1 (Kịch bản cơ bản):**
   - **Tham số:** 10 Users, Loop Count: 5.
   - **Hành vi:** Gửi request HTTP GET đến trang chủ (`/`).
2. **Thread Group 2 (Kịch bản tải nặng):**
   - **Tham số:** 50 Users, Ramp-up: 30s.
   - **Hành vi:** Gửi request HTTP GET đến Trang chủ (`/`) và 1 Trang con.
3. **Thread Group 3 (Kịch bản tùy chỉnh):**
   - **Tham số:** 20 Users, chạy liên tục trong 60 giây.
   - **Hành vi:** Gửi request HTTP GET đến 2 trang con khác nhau (Page 1 và Page 2).

## 3. Phân tích kết quả kiểm thử

Sau khi tiến hành chạy độc lập từng kịch bản, các chỉ số hiệu năng thu được từ **Summary Report** như sau:

| Kịch bản                  | Số lượng Request (# Samples) | Thời gian phản hồi TB (Average) | Thông lượng (Throughput) | Tỷ lệ lỗi (Error %) |
| **Kịch bản 1 (Cơ bản)**   | 150                          | 144 ms                          | 9.6 req/sec              | 0.00% |
| **Kịch bản 2 (Tải nặng)** | 100 (tổng)                   | 202 ms                          | 3.4 req/sec              | 50.00% (tổng) |
| **Kịch bản 3 (Tùy chỉnh)**| 15,383 (tổng)                | 75 ms                           | 256.2 req/sec            | 100.00% |

### 📌 Đánh giá và Nhận xét:
* **Đối với trang chủ (Homepage):** Hệ thống phản hồi rất tốt. Ở Kịch bản 1, với tải cơ bản, tỷ lệ lỗi là 0% và thời gian phản hồi trung bình khá nhanh (chỉ 144ms). Ở Kịch bản 2, khi số lượng người dùng tăng lên 50, thời gian phản hồi của trang chủ có tăng lên (325ms) nhưng vẫn không xuất hiện lỗi (0%).
* **Phát hiện lỗi ở các trang con:** Ở Kịch bản 2 và 3, các request gửi đến các trang con (`Subpage`, `Page 1`, `Page 2`) ghi nhận **tỷ lệ lỗi 100%**. 
* **Nguyên nhân dự đoán:** 1. Các đường dẫn (Path) cấu hình trong JMeter không tồn tại trên máy chủ thực tế (dẫn đến lỗi HTTP 404 Not Found).
    2. Máy chủ có cơ chế bảo mật / Rate Limiting chống spam, nên khi Kịch bản 3 nhồi hơn 15.000 requests trong vòng 60 giây (Throughput lên tới 256.2 req/sec), hệ thống đã từ chối toàn bộ các kết nối này.

## 4. Minh chứng (Screenshots)
*(Dưới đây là ảnh chụp màn hình Summary Report của 3 kịch bản)*

- **Kết quả Thread Group 1:**
![Result Thread 1](./Summary_Report_Thread1.jpg)

- **Kết quả Thread Group 2:**
![Result Thread 2](./Summary_Report_Thread2.png)

- **Kết quả Thread Group 3:**
![Result Thread 3](./Summary_Report_Thread3.png)