# Quy chuẩn & Logic dự án

Tài liệu giữ lại các logic chuẩn đang áp dụng cho các trang dự án (`<project>.html`) và trang chi tiết (`<project>-<room>.html`).

## 1. Trang chủ & Danh sách dự án (`index.html`, `project.html`, `index.js`)
- Dự án mới/ưu tiên cập nhật đồng bộ ở cả desktop và mobile, thêm đủ chỉ báo carousel (`data-slide-to`) khớp số lượng `.carousel-item`.
- Tên hàm điều hướng trên `project.html` khai báo trong `index.js` theo mẫu `goTo<ProjectName>()` (ví dụ: `goToTheShowDuplex()`, `goToItTakesTwo()`).

## 2. Trang dự án — Desktop (`<project>.html`)
- Bố cục 3 cột: `col-2` (hạng mục `.ul-right`), `col-5` (ảnh theo từng nhóm phòng/tầng), `col-5` (thông tin `.house-info` + bài viết mô tả dùng `readMoreOrLess()`).
- Ảnh đại diện mỗi nhóm nằm trong khung `position-relative` cùng caption `.common` (`<span>` tiếng Việt + `<span>` tiếng Anh).
- Dải thumbnail `.img-8` chỉ đặt tối đa 8 ảnh để vừa khung không tràn; lưới nhiều hàng dùng `col-4` (3 ảnh/hàng) trong `row m-0` hoặc `col-6` (2 ảnh/hàng).
- **Dự án nhiều ảnh**: không xếp toàn bộ các hàng `.img-8` (8 ảnh) liên tiếp nhau; xen kẽ giữa các hàng `.img-8` bằng các hàng 2 ảnh (`col-6`) hoặc 3 ảnh (`col-4`) để bố cục cân đối, đỡ đơn điệu.
- Không giữ ảnh cover trong trang chi tiết dự án (bắt đầu thẳng vào các nhóm phòng/tầng).
- Mọi ảnh bọc trong `<a href="./<project>-<room>.html?active=n">` trỏ đúng index `a-n` ở trang carousel chi tiết.

## 3. Trang dự án — Mobile (`<!-- Phone -->`, `.container-customer.d-block.d-lg-none`)
- **Mỗi ảnh 1 dòng**: từng ảnh là `div.col-12.p-0.img-1.pb-2` con trực tiếp của `.row` (không lồng `row m-0`, không chia `col-4`/`col-6`).
- **Caption nhóm**: ảnh đầu của mỗi nhóm (phòng/tầng) đặt trong `div.col-12.p-0.img-1.pb-2.position-relative`, bên trong gồm `div.col-12.p-0.img-1.pb-2` (chứa `<a><img></a>`) và `.common` đặt ngay sau khung ảnh.
- **Chữ mô tả xen kẽ**: dùng `div style="text-align: justify" class="vn hide"` và `en hide` (hiển thị theo ngôn ngữ đang chọn, không dùng nút Xem thêm). **Giữ đầy đủ nguyên văn nội dung bài viết như bản desktop** (không tóm tắt, không cắt bớt chữ), chỉ tách các đoạn đặt xen kẽ cân đối giữa các ảnh cho dễ đọc và **không đặt chữ ở cuối cùng** (sau ảnh cuối).
- **Đồng nhất số lượng ảnh**: toàn bộ ảnh trong folder dự án (trừ ảnh cover dùng cho trang chủ / danh sách dự án / `og:image`) phải xuất hiện đầy đủ và đồng nhất ở cả **bản web (desktop)**, **các trang carousel chi tiết**, và **bản mobile**.
- **Không cho click ảnh trên mobile**: ảnh đặt trực tiếp trong `div.col-12.p-0.img-1.pb-2`, không bọc thẻ `<a>`.

## 4. Vị trí caption `.common` (`index.css`, `<project>.html`)
- `index.css` định nghĩa 8 lớp vị trí cho `.common`: `pos-tl`, `pos-tc`, `pos-tr`, `pos-ml`, `pos-mr`, `pos-bl`, `pos-bc`, `pos-br` (4 góc + giữa 4 cạnh).
- Khi code dự án lần đầu, chọn ngẫu nhiên 1 trong 8 lớp trên và **hardcode cố định** trực tiếp vào HTML (`<div class="common pos-...">`), không dùng JS random lại mỗi lần F5/tải trang.
- Phần tử cha `position-relative` chứa `.common` phải ôm trọn ảnh hoặc lưới ảnh (có chiều cao thực) để các vị trí giữa/dưới đặt đúng chỗ.

## 5. Trang chi tiết phòng/tầng (`<project>-<room>.html`)
- Gồm 3 carousel: `#right-carousel` (cột trái `col-2`, ảnh kế trước), `#mid-carousel` (cột giữa `col-8`, ảnh chính), `#left-carousel` (cột phải `col-2`, ảnh kế sau).
- Đủ class `a-0..a-(n-1)` theo số ảnh `n` của phòng/tầng; `active=0` ở `#mid-carousel` tương ứng ảnh `n-1` ở `#right-carousel` và ảnh `1` ở `#left-carousel`.
- **Mở ảnh lớn**: `index.js` xử lý click vào `#mid-carousel .carousel-item.active img` để mở file ảnh gốc ở tab mới (`window.open(this.currentSrc || this.src, '_blank')`).

## 6. Kiểm tra trước khi hoàn tất
- Thẻ `div` cân bằng; không thiếu file ảnh/link nội bộ.
- Carousel chi tiết đủ `a-0..a-(n-1)` và 2 carousel bên xoay đúng ảnh kế trước/kế sau.
- Link `?active=n` trên trang dự án khớp đúng ảnh tại `a-n` ở trang chi tiết.
