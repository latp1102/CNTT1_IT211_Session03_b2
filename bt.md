câu 1: các thành phần của HTTP
1.Method: Dùng để gửi dữ liệu lên server nhằm tạo tài nguyên mới
2.URL: Endpoint API dùng để thao tác với tài nguyên sản phẩm
3.Header
4.Body: Dữ liệu sản phẩm client gửi lên server để tạo mới

câu 2: các thành phần của HTTP response
1.Status Line
2.Status Code
201 Created thuộc nhóm 2xx
Ý nghĩa
Request thành công
Server đã tạo mới tài nguyên
Header Location cho biết URL của tài nguyên vừa tạo
3.Reason Headers
date: thời điểm
content-type: kiểu dữ liệu trả về
location: URL của tài nguyên vừa tạo
4.Body: Dữ liệu sản phẩm server trả về client

câu 3: Response get nhưng sản phẩm ko tồn tại
Nếu client gửi
GET /api/sanpham/999
và sản phẩm không tồn tại, server trả
HTTP Status Code: 404 Not Found
Giải thích
Server hoạt động bình thường
Nhưng không tìm thấy tài nguyên được yêu cầu

câu 4:Lỗi xử lý không xác định từ Server
Khi server gặp lỗi nội bộ không xác định
500 Internal Server Error
Thuộc nhóm: 5xx — Server Error
Ý nghĩa
Request hợp lệ
Server xảy ra lỗi khi xử lý logic (exception, lỗi database, bug chương trình…)
