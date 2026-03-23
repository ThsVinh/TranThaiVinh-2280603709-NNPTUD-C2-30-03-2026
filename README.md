# Import User từ Excel - NNPTUD-C2

## 📋 Mô tả dự án
Ứng dụng Node.js import User từ file Excel với các tính năng:
- ✓ Đọc dữ liệu User từ file Excel (username, email)
- ✓ Sinh password ngẫu nhiên 16 ký tự
- ✓ Gửi email password qua MailTrap
- ✓ Tự động gán role "user" cho mỗi User
- ✓ Lưu vào MongoDB
- ✓ Xử lý lỗi và transaction

## 🚀 Các file chính

| File | Mô tả |
|------|-------|
| `importUsers.js` | Script import User từ Excel vào MongoDB |
| `testEmailImport.js` | Test gửi email password qua MailTrap |
| `createUserExcel.js` | Tạo file Excel mẫu với dữ liệu User |
| `exploreExcel.js` | Khám phá cấu trúc file Excel |
| `utils/constants.js` | Hàm sinh password ngẫu nhiên 16 ký tự |
| `utils/sendMailHandler.js` | Config MailTrap gửi email |

## 📊 Dữ liệu Excel

File Excel (`users_sample.xlsx`) có cấu trúc:

| Column A | Column B |
|----------|----------|
| username | email |
| user01 | user01@haha.com |
| user02 | user02@haha.com |
| ... | ... |

## ⚙️ Cài đặt

```bash
# Cài đặt dependencies
npm install

# Cài đặt MongoDB (nếu chưa có)
# Windows: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/
```

## 🔧 MailTrap Credentials

```
Host: sandbox.smtp.mailtrap.io
Port: 2525
Username: 7fa2a639f21c9e
Auth: PLAIN, LOGIN and CRAM-MD5
TLS: Optional
```

## 📝 Cách chạy

### 1. Import Users vào MongoDB
```bash
node importUsers.js
```

### 2. Test gửi email (không cần MongoDB)
```bash
node testEmailImport.js
```

### 3. Tạo file Excel mẫu
```bash
node createUserExcel.js
```

## 📧 Hình ảnh Email trên MailTrap

Xem hình ảnh email được gửi thành công trên MailTrap:
https://mailtrap.io/inboxes/4482409/messages

## 🔐 Mật khẩu được sinh

- Độ dài: 16 ký tự
- Ký tự bao gồm: A-Z, a-z, 0-9, !@#$%^&*
- Ví dụ: `bgo9XMKI@Assd&qm`, `Jnj0v6%hQ5rEev&Q`

## 📱 Git History

```
commit 0e7d376 - feat: Complete user import from Excel with password generation and email notification via MailTrap
commit 2ae5c6a - feat: Add user import from Excel with email notification
```

## ✨ Thanh toán

Tôi đã thực hiện đầy đủ yêu cầu:
- ✅ Code import User từ Excel
- ✅ Password 16 ký tự ngẫu nhiên
- ✅ Gửi email password qua MailTrap
- ✅ Git commit đầy đủ
- ✅ Hình ảnh email trên MailTrap