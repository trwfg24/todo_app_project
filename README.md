# Ứng Dụng Quản Lý Công Việc (Todo App)

Một ứng dụng web quản lý công việc đơn giản được xây dựng bằng Django Framework, giúp người dùng tổ chức và theo dõi các nhiệm vụ hàng ngày.

## 📋 Tính Năng

- **Đăng ký tài khoản**: Người dùng có thể tạo tài khoản mới
- **Đăng nhập/Đăng xuất**: Hệ thống xác thực người dùng an toàn
- **Tạo công việc**: Thêm các nhiệm vụ mới cần hoàn thành
- **Chỉnh sửa công việc**: Cập nhật nội dung các nhiệm vụ đã tạo
- **Xóa công việc**: Loại bỏ các nhiệm vụ không cần thiết
- **Sắp xếp theo thời gian**: Hiển thị công việc mới nhất trước
- **Bảo mật người dùng**: Mỗi người dùng chỉ thấy công việc của riêng mình

## 🛠️ Công Nghệ Sử Dụng

- **Backend**: Django 5.2.7
- **Database**: SQLite3
- **Frontend**: HTML, CSS, JavaScript
- **Authentication**: Django Auth System

## 📁 Cấu Trúc Project

```
todo/
├── db.sqlite3              # Database SQLite
├── manage.py               # Django management script
├── README.md               # File hướng dẫn
└── todo/                   # Django app chính
    ├── models.py           # Định nghĩa model database
    ├── views.py            # Logic xử lý views
    ├── urls.py             # Cấu hình URL routing
    ├── settings.py         # Cài đặt Django
    ├── migrations/         # Database migrations
    ├── static/             # File tĩnh (CSS, JS)
    └── templates/          # HTML templates
```

## 🚀 Cài Đặt và Chạy

### Yêu Cầu Hệ Thống

- Python 3.8+
- Django 5.2.7
- pip (Python package manager)

### Hướng Dẫn Cài Đặt

1. **Clone repository**

   ```bash
   git clone https://github.com/trwfg24/todo_app_project.git
   cd todo_app_project
   ```

2. **Tạo môi trường ảo (khuyến nghị)**

   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # hoặc
   venv\Scripts\activate     # Windows
   ```

3. **Cài đặt dependencies**

   ```bash
   pip install django
   ```

4. **Chạy migrations**

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Tạo superuser (tùy chọn)**

   ```bash
   python manage.py createsuperuser
   ```

6. **Chạy server**

   ```bash
   python manage.py runserver
   ```

7. **Truy cập ứng dụng**
   - Mở trình duyệt và truy cập: `http://127.0.0.1:8000/`

## 📱 Hướng Dẫn Sử Dụng

1. **Đăng ký tài khoản**: Truy cập trang chủ để tạo tài khoản mới
2. **Đăng nhập**: Sử dụng thông tin tài khoản để đăng nhập
3. **Thêm công việc**: Nhập tên công việc và nhấn thêm
4. **Chỉnh sửa**: Click vào công việc để chỉnh sửa nội dung
5. **Xóa**: Sử dụng nút xóa để loại bỏ công việc
6. **Đăng xuất**: Nhấn đăng xuất khi hoàn thành

## 🌐 URL Routes

- `/` - Trang đăng ký
- `/login/` - Trang đăng nhập
- `/todopage/` - Trang chính quản lý công việc
- `/edit_todo/<id>` - Chỉnh sửa công việc
- `/delete_todo/<id>` - Xóa công việc
- `/signout/` - Đăng xuất
- `/admin/` - Trang quản trị Django

## 🗄️ Database Schema

### Model TODOO

- `srno`: ID tự động tăng (Primary Key)
- `title`: Tiêu đề công việc (CharField, max 25 ký tự)
- `date`: Ngày tạo (DateTimeField, tự động)
- `user`: Liên kết với User (ForeignKey)

## 🎨 Giao Diện

Ứng dụng sử dụng:

- **CSS**: Tùy chỉnh giao diện với `static/css/style.css` và `index.css`
- **JavaScript**: Tương tác động với `static/js/todo.js`
- **HTML Templates**:
  - `signup.html` - Đăng ký
  - `login.html` - Đăng nhập
  - `todo.html` - Trang chính
  - `edit_todo.html` - Chỉnh sửa công việc

## 🔒 Bảo Mật

- Sử dụng Django Authentication System
- CSRF Protection được kích hoạt
- Session-based authentication
- Login required decorators cho các trang bảo mật

## 🤝 Đóng Góp

Mọi đóng góp đều được chào đón! Vui lòng:

1. Fork repository
2. Tạo branch cho tính năng mới
3. Commit thay đổi
4. Push lên branch
5. Tạo Pull Request

## 📞 Liên Hệ

- **Tác giả**: trwfg24

🌟 **Nếu project hữu ích, đừng quên cho một ⭐ star!** 🌟
