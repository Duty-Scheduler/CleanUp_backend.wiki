# Minimum Viable Product (MVP) Features

Đây là danh sách các tính năng cốt lõi sẽ được phát triển trong phiên bản sản phẩm khả dụng tối thiểu (MVP) của "Ứng dụng Quản lý Trực Nhật" để giải quyết những vấn đề cấp bách nhất của người dùng.

## Mục lục
* [1. Tạo & Quản lý Nhóm (Group Management)](#1-tạo--quản-lý-nhóm-group-management)
* [2. Hệ thống Phân Quyền (Role System)](#2-hệ-thống-phân-quyền-role-system)
* [3. Quản lý Công Việc (Task Management)](#3-quản-lý-công-việc-task-management)
* [4. Hệ thống Penalty (Phạt & Đánh Giá)](#4-hệ-thống-penalty-phạt--đánh-giá)
* [5. Bảo Mật & Quyền Truy Cập (Privacy & Access Control)](#5-bảo-mật--quyền-truy-cập-privacy--access-control)
* [MVP Prioritization (Impact–Effort Matrix)](#mvp-prioritization-impacteffort-matrix)
* [MVP Deliverables (Kết quả mong đợi)](#mvp-deliverables-kết-quả-mong-đợi)

---

### 1. Tạo & Quản lý Nhóm (Group Management)
* **Mục tiêu:** Cho phép người dùng tạo nhóm, tham gia nhóm và quản lý quyền truy cập.
* **Chức năng chính:**
    * Người dùng có thể **tạo nhóm mới** và trở thành ADMIN của nhóm đó.
    * ADMIN có thể **mời thành viên**, **duyệt yêu cầu tham gia**, hoặc thiết lập chế độ tham gia tự do.
    * ADMIN có thể chỉnh sửa thông tin nhóm (tên, mô tả, quy định) và xóa nhóm.
    * Thành viên có thể tự do rời nhóm.

### 2. Hệ thống Phân Quyền (Role System)
* **Mục tiêu:** Xác định rõ vai trò và quyền hạn của mỗi thành viên trong nhóm.
* **Các vai trò chính:**
    * **ADMIN:** Có toàn quyền quản lý nhóm, phân quyền cho thành viên, và quản lý các công việc/thông báo chung.
    * **COLLAB (Collaborator):** Có quyền quản lý công việc (tạo, gán, chỉnh sửa, đặt phạt) và đánh giá tiến độ của USER.
    * **USER:** Chỉ có quyền nhận việc, cập nhật trạng thái, và gửi minh chứng hoàn thành.

### 3. Quản lý Công Việc (Task Management)
* **Mục tiêu:** Quản lý, giao việc và theo dõi tình trạng công việc hằng ngày.
* **Chức năng chính:**
    * ADMIN/COLLAB tạo task, gán cho USER kèm theo mô tả và hạn chót.
    * USER cập nhật trạng thái công việc: “Chưa làm”, “Đang làm”, “Hoàn thành”, “Trễ hạn”.
    * USER gửi minh chứng bằng hình ảnh sau khi hoàn thành.
    * COLLAB xác nhận hoặc từ chối minh chứng và ghi nhận trạng thái cuối cùng.

### 4. Hệ thống Penalty (Phạt & Đánh Giá)
* **Mục tiêu:** Khuyến khích tính kỷ luật và minh bạch trong nhóm.
* **Chức năng chính:**
    * COLLAB có thể đặt mức phạt khi thành viên nộp trễ công việc hoặc không có minh chứng.
    * Lịch sử phạt và đánh giá được lưu lại theo từng thành viên.
    * Thông tin phạt được hiển thị công khai cho tất cả thành viên trong nhóm.

### 5. Bảo Mật & Quyền Truy Cập (Privacy & Access Control)
* **Mục tiêu:** Bảo vệ dữ liệu nhóm và đảm bảo quyền riêng tư.
* **Chức năng chính:**
    * Người ngoài nhóm không thể xem bất kỳ nội dung nào (task, thành viên, thông báo).
    * Mỗi nhóm là một không gian dữ liệu độc lập, thông tin không bị rò rỉ giữa các nhóm.

---

## MVP Prioritization (Impact–Effort Matrix)

Dưới đây là bảng phân tích mức độ ưu tiên cho các tính năng trong giai đoạn MVP. Tính năng "Thông báo & Nhắc hẹn" được xác định là quan trọng nhưng sẽ được phát triển ở giai đoạn sau (Phase 2) để tập trung nguồn lực cho các chức năng cốt lõi nhất.

| Tính năng | Mức độ ảnh hưởng | Nỗ lực thực hiện | Ưu tiên MVP |
| :--- | :--- | :--- | :--- |
| **Quản lý nhóm** | Cao | Trung bình | ✅ |
| **Phân quyền** | Cao | Trung bình | ✅ |
| **Quản lý công việc** | Rất cao | Cao | ✅ |
| **Hệ thống penalty** | Trung bình | Trung bình | ✅ |
| **Bảo mật & quyền truy cập** | Rất cao | Trung bình | ✅ |
| **Thông báo & nhắc hẹn** | Trung bình | Cao | 🔜 (Phase 2) |

---

## MVP Deliverables (Kết quả mong đợi)

Kết thúc giai đoạn MVP, ứng dụng sẽ cho phép người dùng:
-   Đăng ký, đăng nhập, tạo nhóm, và mời thành viên.
-   ADMIN/COLLAB tạo và giao nhiệm vụ cho các thành viên khác.
-   USER nhận nhiệm vụ, cập nhật trạng thái và gửi bằng chứng hoàn thành (ảnh).
-   Tất cả thông tin về công việc, phân công, và phạt được hiển thị minh bạch trong phạm vi một nhóm.