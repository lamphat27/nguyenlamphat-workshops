---
title: "Worklog Tuần 3"
date: 2026-05-11
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---
### Mục tiêu tuần 3:
* Triển khai hệ thống lưu trữ chia sẻ (NFS) trên Cloud với Amazon EFS.
* Kiểm tra hiệu năng hệ thống bằng các công cụ đo đạc thực tế.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 6 | - Tìm hiểu kiến trúc EFS:<br>&emsp; + Mount targets & Security Groups.<br>&emsp; + Performance Modes (General, Max I/O). | 01/05/2026 | 01/05/2026 | Tài liệu Amazon EFS |
| 2 | - **Thực hành EFS:**<br>&emsp; + Tạo Amazon EFS File System.<br>&emsp; + Cấu hình Mount Targets cho các VPC Subnets. | 04/05/2026 | 04/05/2026 | Hướng dẫn Mount Targets & VPC cho EFS |
| 3 | - **Kết nối NFS:**<br>&emsp; + Mount EFS vào nhiều EC2 instance.<br>&emsp; + Cấu hình `/etc/fstab` để tự động mount khi boot. | 05/05/2026 | 05/05/2026 | Hướng dẫn mount EFS trên EC2 / fstab |
| 4 | - Công cụ Stress-test:<br>&emsp; + Tìm hiểu lệnh `dd` để tạo file kiểm tra I/O.<br>&emsp; + Đánh giá thông số đọc/ghi thực tế trên EFS. | 06/05/2026 | 06/05/2026 | Tài liệu benchmark I/O với lệnh dd |
| 5 | - **Báo cáo hiệu năng:**<br>&emsp; + Thực hiện test đọc/ghi 1GiB dữ liệu.<br>&emsp; + Lưu log kết quả và tối ưu hóa thiết lập. | 07/05/2026 | 07/05/2026 | Tài liệu Performance Modes của EFS |

### Kết quả đạt được tuần 3:
* Thiết lập thành công hệ thống lưu trữ chia sẻ EFS giữa nhiều máy chủ EC2.
* Hiểu cách cấu hình NFS mount tự động trên Linux.
* Nắm vững kỹ thuật kiểm tra hiệu năng (benchmark) lưu trữ bằng công cụ `dd`.
