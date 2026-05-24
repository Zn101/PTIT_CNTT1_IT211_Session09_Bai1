Tại sao không dùng System.out.println() trên Production
- Không có log level (INFO, WARN, ERROR...) nên khó lọc và quản lý log.
- Không lưu log chuyên nghiệp ra file hoặc hệ thống monitoring, server restart là mất dữ liệu log.
- Hiệu năng kém và gây rối console khi hệ thống có nhiều request đồng thời.