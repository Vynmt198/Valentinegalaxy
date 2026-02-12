# Hướng dẫn hosting trang web trái tim

Trang web của bạn chỉ gồm 1 file `index.html`, nên có thể host miễn phí rất dễ. Dưới đây là 3 cách phổ biến; chọn 1 cách là đủ.

---

## Cách 1: Netlify Drop (nhanh nhất, không cần tài khoản code)

1. **Vào:** [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. **Kéo thả** cả thư mục chứa file `index.html` (hoặc kéo trực tiếp file `index.html`) vào vùng “Drag and drop your site output folder here”.
3. Netlify sẽ tạo link dạng: `https://tên-ngẫu-nhiên.netlify.app`
4. Bạn có thể đổi tên (ví dụ: `trai-tim-cua-ban.netlify.app`) trong **Site settings → Domain management → Edit site name**.
5. Dùng link này để **tạo mã QR** (xem phần “Tạo mã QR” bên dưới).

---

## Cách 2: GitHub Pages (miễn phí, link đẹp)

1. **Tạo tài khoản GitHub** (nếu chưa có): [github.com](https://github.com)
2. **Tạo repository mới:**
   - Vào GitHub → **New repository**
   - Đặt tên (ví dụ: `trai-tim-web`)
   - Chọn **Public** → **Create repository**
3. **Đẩy code lên:**
   - Trong thư mục dự án (có file `index.html`), mở terminal/PowerShell và chạy:
   ```bash
   git init
   git add index.html
   git commit -m "Add heart website"
   git branch -M main
   git remote add origin https://github.com/TEN-DANG-NHAP/trai-tim-web.git
   git push -u origin main
   ```
   (Thay `TEN-DANG-NHAP` và `trai-tim-web` bằng tên GitHub và tên repo của bạn.)
4. **Bật GitHub Pages:**
   - Vào repo → **Settings** → **Pages**
   - Ở **Source** chọn **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)** → **Save**
5. Sau vài phút, trang sẽ có tại:  
   `https://TEN-DANG-NHAP.github.io/trai-tim-web/`  
   Dùng link này để tạo mã QR.

---

## Cách 3: Vercel (miễn phí, nhanh)

1. **Vào:** [vercel.com](https://vercel.com) và đăng nhập (có thể dùng GitHub).
2. **New Project** → **Import** thư mục chứa `index.html` (kéo thả hoặc kết nối GitHub repo).
3. **Deploy**; Vercel sẽ cho link dạng: `https://ten-du-an.vercel.app`
4. Dùng link này để tạo mã QR.

---

## Chỉnh sửa nội dung trước khi host

Mở file **index.html**, tìm object **CONFIG** (đầu phần `<script>`):

- **correctName**: Tên đúng để mở khóa (mặc định: `"Janet"`).
- **confirmText**: Câu xác nhận sau khi nhập đúng tên.
- **flowerText**: Câu hỏi hoa và “hôn anh ấy”.
- **senderName**: Tên hiển thị trên bao thư (góc phải).
- **letter**: `title`, `body`, `sign` — tiêu đề, nội dung và chữ ký bức thư.
- **images**: Mảng đường dẫn ảnh hiện khi mở thư (ví dụ: `['images/photo1.jpg', 'images/photo2.jpg']`).

Sửa xong thì upload lại (Netlify Drop kéo thả lại thư mục, GitHub/Vercel push code mới). **Nếu dùng ảnh:** đặt ảnh vào thư mục **images/** cùng cấp với `index.html`, và khai báo đúng tên file trong `CONFIG.images`.

---

## Tạo mã QR để người khác quét truy cập

1. **Dùng web (không cần cài gì):**
   - Vào [https://www.qr-code-generator.com](https://www.qr-code-generator.com) hoặc [https://goqr.me](https://goqr.me)
   - Chọn loại **URL / Website**, dán link trang (ví dụ: `https://ten-ban.netlify.app`)
   - Tạo mã QR và tải ảnh về (PNG) để in hoặc gửi.

2. **In hoặc gửi:** In mã QR ra giấy hoặc gửi ảnh mã QR qua tin nhắn; người nhận mở camera/ứng dụng quét QR và truy cập thẳng vào trang trái tim → chạm trái tim để mở thư.

---

## Tóm tắt nhanh

| Cách        | Độ khó   | Link ví dụ                    |
|------------|----------|-------------------------------|
| Netlify Drop | Rất dễ   | `xxx.netlify.app`             |
| GitHub Pages | Trung bình | `username.github.io/repo`   |
| Vercel     | Dễ       | `xxx.vercel.app`              |

Chỉ cần 1 trong 3 cách; sau khi có link, tạo mã QR và chia sẻ là người ngoài có thể quét và xem trang (và mở thư khi chạm trái tim).
