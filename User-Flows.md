# User Flows (Luồng Người Dùng)

Tài liệu này mô tả các luồng tương tác chính của người dùng với các tính năng cốt lõi trong ứng dụng, bao gồm Quản lý Nhóm và Hệ thống Penalty & Công việc.

## Mục lục
1.  [Luồng Quản lý Nhóm (Group Management Flow)](#1-luồng-quản-lý-nhóm-group-management-flow)
    * [a. Luồng Tạo Nhóm Mới](#a-luồng-tạo-nhóm-mới)
    * [b. Luồng Tham Gia Nhóm](#b-luồng-tham-gia-nhóm)
    * [c. Luồng Xem và Chỉnh sửa Thông tin Nhóm](#c-luồng-xem-và-chỉnh-sửa-thông-tin-nhóm)
2.  [Luồng Hệ thống Penalty & Công việc (Penalty & Task Management Flow)](#2-luồng-hệ-thống-penalty--công-việc-penalty--task-management-flow)
    * [a. Luồng Thiết lập Hệ thống Penalty](#a-luồng-thiết-lập-hệ-thống-penalty)
    * [b. Luồng Quản lý Công việc (Task)](#b-luồng-quản-lý-công-việc-task)

---

## 1. Luồng Quản lý Nhóm (Group Management Flow)

Luồng này mô tả các hành động chính liên quan đến việc tạo, tham gia và quản lý một nhóm trong ứng dụng.

### a. Luồng Tạo Nhóm Mới
1.  **Bắt đầu:** Người dùng nhấn vào nút "Tạo nhóm mới".
2.  **Nhập thông tin:** Hệ thống yêu cầu người dùng nhập các thông tin cần thiết cho nhóm (tên nhóm, mô tả...).
3.  **Xác nhận:** Người dùng xác nhận việc tạo nhóm.
    * Nếu **Yes**: Nhóm được tạo thành công và người dùng tự động trở thành **Admin** của nhóm đó.
    * Nếu **No**: Người dùng được đưa trở lại màn hình nhập thông tin để chỉnh sửa.

### b. Luồng Tham Gia Nhóm
1.  **Bắt đầu:** Người dùng nhấn vào nút "Tham gia nhóm".
2.  **Nhập thông tin:** Người dùng nhập mã hoặc tên nhóm muốn tham gia.
3.  **Kiểm tra nhóm:** Hệ thống kiểm tra xem nhóm có tồn tại không.
    * Nếu **No**: Yêu cầu người dùng nhập lại thông tin.
    * Nếu **Yes**: Người dùng được phép tham gia và hệ thống kiểm tra cơ chế duyệt thành viên của nhóm.
4.  **Kiểm tra cơ chế duyệt:**
    * Nếu nhóm ở chế độ **Tự do (Public)**: Người dùng ngay lập tức trở thành thành viên.
    * Nếu nhóm yêu cầu **Duyệt (Private)**: Yêu cầu tham gia được gửi đến Admin. Sau khi **Được duyệt**, người dùng mới trở thành thành viên.

### c. Luồng Xem và Chỉnh sửa Thông tin Nhóm
1.  **Bắt đầu:** Người dùng nhấn vào nút "Thông tin nhóm".
2.  **Kiểm tra quyền:** Hệ thống kiểm tra vai trò của người dùng.
    * Nếu là **Admin**: Người dùng có quyền **Chỉnh sửa thông tin nhóm** và **Duyệt thành viên**.
        * Admin có thể **Xóa nhóm**. Nếu xác nhận, nhóm sẽ bị xóa vĩnh viễn.
    * Nếu là **Thành viên thường (User)**: Người dùng chỉ có thể **Xem thông tin** và thực hiện hành động **Rời nhóm**. Nếu xác nhận, người dùng sẽ rời khỏi nhóm thành công.

![Sơ đồ luồng Quản lý Nhóm](https://github.com/Duty-Scheduler/CleanUp_document/blob/main/assets/GroupManagement.png?raw=true)

---

## 2. Luồng Hệ thống Penalty & Công việc (Penalty & Task Management Flow)

Luồng này mô tả cách Admin/Collab thiết lập hình phạt và cách các thành viên tương tác với công việc được giao.

### a. Luồng Thiết lập Hệ thống Penalty
1.  **Bắt đầu:** Admin/Collab chọn mục "Penalty" trong nhóm.
2.  **Xem lịch sử:** Người dùng có thể xem lại lịch sử các lần phạt đã được áp dụng trong nhóm.
3.  **Tạo Penalty mới:** Người dùng chọn "Tạo Penalty".
    * Nếu **No**: Kết thúc luồng.
    * Nếu **Yes**: Người dùng tiến hành thiết lập các quy tắc phạt.
4.  **Thiết lập quy tắc:**
    * **Đặt mức phạt:** Nhập điểm phạt hoặc hình thức phạt.
    * **Đặt tiêu chí:** Mô tả các điều kiện để áp dụng hình phạt (ví dụ: trễ hạn, không nộp minh chứng).
5.  **Xác nhận:** Hệ thống yêu cầu xác nhận.
    * Nếu **Yes**: Quy tắc Penalty được tạo thành công và áp dụng cho toàn nhóm.
    * Nếu **No**: Quay lại bước thiết lập để chỉnh sửa.

### b. Luồng Quản lý Công việc (Task)
*Lưu ý: Luồng này mô tả cả vai trò của người giao việc (Admin/Collab) và người nhận việc (User).*

1.  **Bắt đầu:** Người dùng chọn mục "Task".
2.  **Kiểm tra quyền Admin/Collab:**
    * Nếu **Không phải Admin/Collab**: Người dùng chỉ có quyền **Chọn công việc** đã được giao cho mình.
        * Sau đó, họ có thể **Cập nhật trạng thái** (ví dụ: "Đang làm", "Hoàn thành") và **Nộp minh chứng** (ảnh chụp) để kết thúc nhiệm vụ.
    * Nếu **Là Admin/Collab**: Người dùng có thêm quyền **Tạo Task mới**.
        * **Nhập thông tin công việc:** Tên task, mô tả, hạn chót...
        * **Cập nhật người phụ trách:** Gán công việc này cho một hoặc nhiều thành viên (User).
        * **Xác nhận:** Sau khi xác nhận, Task được tạo và giao thành công.

![Sơ đồ luồng Hệ thống Penalty](https://github.com/Duty-Scheduler/CleanUp_document/blob/main/assets/PenaltyManagement.png?raw=true)