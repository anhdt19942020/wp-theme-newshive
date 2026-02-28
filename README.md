# Bộ Sưu Tập Theme WordPress Tổng Hợp

Repository này lưu trữ danh sách các giao diện WordPress bản quyền (Premium Themes) đã được trích xuất (extract) "sạch" từ các gói bundle lớn. Cấu trúc repo phân loại rõ ràng phần lõi (Theme) và các thành phần mở rộng (Plugins) đi kèm để tiện cho việc cài đặt và tái sử dụng cho các dự án WordPress.

## 📂 Danh sách Giao diện (Themes Coverage)

| Thư mục                         | Tên Giao Diện          | Thể loại                     | Mô tả                                                                                                                                                              |
| ------------------------------- | ---------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `01_Newshive_News_Magazine`     | **Newshive**           | Tin tức / Tạp chí            | Giao diện chuyên nghiệp cho trang blog, báo điện tử, tạp chí mạng. Đi kèm plugin `wp-magazine-modules`.                                                            |
| `02_Avanam_Multipurpose`        | **Avanam**             | Đa dụng / Bán hàng           | Giao diện đa mục đích (Multipurpose), phù hợp cho landing page website công ty, bán hàng. Đi kèm plugin `messy`.                                                   |
| `03_WooVina_Madina_eCommerce`   | **WooVina (Madina)**   | Thương mại điện tử           | Giao diện bán hàng chuyên nghiệp, được thiết kế riêng trang thương mại điện tử (bản Madina). Đi kèm 10+ plugin xịn sò (Elementor widgets, Popup login, ...).       |
| `04_WooVina_Kassadin_eCommerce` | **WooVina (Kassadin)** | Thương mại điện tử           | Cũng hướng đến thương mại điện tử chuyên với concept hiển thị dành riêng cho nhà thuốc, điện máy (bản Kassadin). Bao gồm kho plugin phong phú.                     |
| `05_Kava_Booking`               | **Kava (Crocoblock)**  | Tối giản / Dịch vụ / Booking | Theme Kava siêu nhẹ. Đặc biệt đi kèm theo plugin `bookit` cao cấp - rất tuyệt vời để làm hệ thống đặt lịch hẹn (Booking / Appointment) như phòng khám, salon, spa. |

---

## 🚀 Hướng Dẫn Cài Đặt (Installation Details)

Vì các tệp trong repo đều đã được sàng lọc những file rác đi kèm, bạn chỉ cần chọn dự án và upload thẳng lên WordPress theo hướng dẫn dưới đây:

### 1. Cài Đặt Theme (Giao Diện Chính)

1. Đăng nhập vào trang quản trị (WP Admin) của bạn (`/wp-admin`).
2. Vào **Appearance** (Giao diện) > **Themes** (Giao diện).
3. Click phím **Add New** (Thêm mới) > **Upload Theme** (Tải giao diện lên).
4. Mở thư mục chứa giao diện ở kho lưu trữ này (ví dụ: mở thư mục `01_Newshive_News_Magazine`).
5. Chọn tệp zip đóng vai trò là theme (ví dụ: `newshive.zip`).
6. Click **Install Now** (Cài đặt ngay) sau đó click nút **Activate** (Kích hoạt).

### 2. Cài Đặt Plugin Kèm Theo (Bắt buộc để theme chạy đủ chức năng)

1. Sau khi cài theme xong, đi tới **Plugins** (Gói mở rộng) > **Add New** (Cài mới).
2. Click **Upload Plugin** (Tải plugin lên).
3. Trong đúng thư mục theme bạn vừa chọn ở bước 1, tìm các files có đuôi `.zip` khác (đó chính là các plugins đi kèm, ví dụ: thư mục `03_WooVina_Madina_eCommerce` có rất nhiều tính năng như `woovina-elementor-widgets.zip`, `woovina-popup-login.zip`, v.v.).
4. Lần lượt cài đặt và **Activate** tất cả.

> **💡 Lưu ý dành cho lập trình viên (Developer Setup):**
> Nếu bạn truy cập được vào mã nguồn hosting (`wp-content`), giải nén trực tiếp bằng dòng lệnh sẽ là cách nhanh nhất.
>
> - Giải nén các file theme (.zip) vào folder: `/wp-content/themes/`
> - Giải nén các file plugin (.zip) vào folder `/wp-content/plugins/`

---

## 🚫 Lịch Sử Lọc File

- Tệp bundle tên `6c06a4ce7bde259e33e1ed168e3cd21e.zip` (Theme_OPC030055) đã được tự động loại bỏ khỏi repo do cấu trúc đó dành cho mã nguồn OpenCart/PrestaShop, không tương thích với dự án nền tảng WordPress.

## 🤝 Quyền sở hữu

Trực thuộc quản lý nội bộ trên Github tại `anhdt19942020/wp-theme-newshive`.
