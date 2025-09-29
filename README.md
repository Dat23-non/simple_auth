## 1. Run Project
```bash
cd simple_auth
npm install
node basic_auth.js     # chạy Basic Auth
node cookie_auth.js    # chạy Cookie Auth

2. Test with Postman
A. Basic Auth
Mở Postman → chọn GET.
URL: http://localhost:3000/public
Không cần auth.
Kết quả: "Welcome! Visit first public resource."
URL: http://localhost:3000/private
Chọn tab Authorization → type = Basic Auth.
Username = admin, Password = 1234.
Đúng → trả về "Welcome ...".
Sai (ví dụ Password = wrong) → 401 Unauthorized.

B. Cookie Auth
Chọn POST → URL: http://localhost:3000/login.
Body → x-www-form-urlencoded.
Key: username=test, password=1234.
Kết quả: nhận Set-Cookie.
Chọn GET → URL: http://localhost:3000/profile.
Postman sẽ gửi cookie kèm theo.
Kết quả: hiển thị user.
Chọn GET → URL: http://localhost:3000/logout.
Kết quả: cookie bị xóa.
