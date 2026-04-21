## Phần 1 - Phân tích

Việc đưa các thông số vào `application.properties` thay vì hard-code trong Java mang lại lợi ích:

* **Dễ thay đổi**: Chỉ cần sửa 1 nơi, không phải sửa nhiều file code.
* **Tách biệt cấu hình và logic**: Code sạch hơn, dễ bảo trì.
* **Linh hoạt môi trường**: Có thể cấu hình khác nhau cho dev, test, production.
* **Giảm lỗi**: Tránh sót khi sửa nhiều chỗ trong code.

=> Giúp hệ thống dễ quản lý và mở rộng hơn.
