# Phân tích: Vì sao không dùng System.out.println() trên Production

- Không quản lý được cấp độ log:
  System.out.println() chỉ in dữ liệu ra console, không phân biệt được mức độ thông tin như INFO, WARN, ERROR. Khi hệ thống chạy thực tế, dev rất khó lọc ra log quan trọng để điều tra lỗi.

- Khó truy vết lỗi sau khi hệ thống restart:
  Dữ liệu in bằng System.out.println() thường chỉ xuất hiện trên console. Nếu server bị restart hoặc container bị xóa, các thông tin quan trọng có thể bị mất, khiến hệ thống giống như một "hộp đen".

- Không phù hợp với hệ thống Production:
  System.out.println() không hỗ trợ định dạng log chuyên nghiệp, không dễ tích hợp với các công cụ giám sát như ELK, Grafana, Loki. Ngoài ra, e.printStackTrace() có thể làm lộ thông tin nhạy cảm và khó kiểm soát log lỗi.