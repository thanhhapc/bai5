# Hướng dẫn nhanh: Dashboard tư vấn với Supabase

## Các phần trong `dashboard.html`

1. **`<head>`**: thông tin trang, CSS và thư viện Supabase JS v2 từ CDN.
2. **CSS (`<style>`)**: màu sắc, bố cục và giao diện thích ứng với nhiều kích thước màn hình.
3. **HTML (`<body>`)**: danh sách yêu cầu, tìm kiếm, form tạo/sửa, hộp thoại và các trạng thái giao diện.
4. **JavaScript (`<script>`)**: tạo Supabase Client, định nghĩa `SupabaseAPI` và xử lý thao tác giao diện.

## Các hàm CRUD

Các hàm gọi bảng `yeu_cau_tu_van` và trả kết quả theo dạng `{ status, data, message }`:

- **`list(searchText)`**: đọc danh sách, sắp xếp `tao_luc` mới nhất trước; nếu có từ khóa thì tìm không phân biệt hoa thường trong `ten` và `email`.
- **`get(id)`**: đọc một bản ghi theo ID; trả 404 nếu không tìm thấy.
- **`create(values)`**: kiểm tra tên, email và nhu cầu; gửi bản ghi mới lên Supabase với trạng thái “Mới”; trả 201 hoặc 400 nếu dữ liệu sai.
- **`update(id, changes)`**: chỉ gửi các trường cần cập nhật; trả 200 nếu cập nhật thành công, 400 nếu dữ liệu sai, hoặc 404 nếu không tìm thấy.
- **`remove(id)`**: xóa theo ID; trả 200 nếu thành công hoặc 404 nếu không tìm thấy.

Lỗi mạng, lỗi quyền truy cập hoặc lỗi máy chủ được chuyển thành thông báo lỗi của giao diện. Công tắc “Mô phỏng lỗi mạng” chủ động tạo lỗi để thử trạng thái này.

## Mã trạng thái thường gặp

- **200**: thao tác thành công, chẳng hạn đọc, sửa hoặc xóa.
- **201**: đã tạo bản ghi mới.
- **400**: dữ liệu nhập không hợp lệ.
- **404**: không tìm thấy bản ghi theo ID.

## Đặt lại dữ liệu mẫu

Nút “Đặt lại dữ liệu mẫu” có hộp xác nhận. Khi đồng ý, ứng dụng xóa các bản ghi trong bảng rồi thêm lại 5 bản ghi mẫu. Đây là hai thao tác riêng; nếu bước thêm mẫu lỗi sau khi xóa, bảng có thể đang rỗng.

Các bản ghi được lưu trên Supabase nên vẫn còn sau khi tải lại trang. Cột `id` cần được cấu hình tự tăng (identity/sequence) để Supabase tự cấp ID khi thêm bản ghi.

## Lưu ý bảo mật

Supabase publishable key được đặt trong trình duyệt nên người dùng có thể xem được; không dùng service-role key ở đây. Nếu chính sách RLS cho phép vai trò `anon` đọc, thêm, sửa và xóa toàn bộ bảng, bất kỳ ai truy cập trang cũng có thể thực hiện các thao tác đó. Chỉ dùng quyền rộng như vậy cho dữ liệu thử nghiệm; ứng dụng thật nên yêu cầu đăng nhập và giới hạn RLS theo người dùng.
