Phần 1 – Phân tích logic:

- Triệu chứng: Frontend gọi GET /movies (sau khi deploy) nhận về một chuỗi như
  [Movie@3a1b2c3d, Movie@4f2e1a0b] thay vì JSON.

- Nguyên nhân gốc rễ:
  - Trong phiên bản lỗi, phương thức controller trả về một String bằng cách gọi
	movies.toString(). Khi gọi toString() trên một List, Java tạo một chuỗi bằng cách
	gọi toString() trên từng phần tử của list.
  - Lớp Movie không override phương thức toString(), nên Movie.toString() dùng
	implementation mặc định từ Object, trả về "ClassName@hexHash" (ví dụ Movie@3a1b2c3d).
  - Kết quả: client nhận chuỗi dạng Java object representation, không phải JSON hợp lệ —
	vì vậy client không thể parse.

  - Yếu tố quan trọng khác: Controller trả về kiểu String thay vì trả về một đối tượng/collection
	(ví dụ List<Movie> hoặc ResponseEntity<List<Movie>>) để Spring MVC/Boot có thể sử dụng
	Jackson để tự động chuyển đổi sang JSON.

Kiểm tra nhanh:

- Khi server Spring Boot chạy, truy cập:

  GET http://localhost:8080/api/v1/movies

  sẽ trả về JSON như ví dụ ở trên và client (web/mobile) có thể parse được.

Ghi chú: Nếu muốn thêm metadata khác (status, paging...), có thể đổi sang trả
ResponseEntity hoặc một wrapper object chứa `data` và `meta`.


