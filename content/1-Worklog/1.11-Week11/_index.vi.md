---
title: "Worklog Tuần 11"
date: 2026-04-17
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---
### Mục tiêu tuần 11:
* Deploy frontend production lên Amplify Hosting.
* Bật WAF bảo vệ edge; kiểm thử E2E trên URL live.

### Các công việc cần triển khai:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 6 | - npm run build production.<br>- Script deploy-hosting.ps1 upload zip Amplify. | 26/06/2026 | 26/06/2026 | Amplify Hosting |
| 2 | - Xác nhận URL live main.d2zv6ka00i1nyo.amplifyapp.com.<br>- Đồng bộ FRONTEND_URL / VNPay return URL. | 29/06/2026 | 29/06/2026 | Amplify Console |
| 3 | - Tạo WAF Web ACL (CloudFront / us-east-1).<br>- Bật managed rules; gắn firewall trên Amplify. | 30/06/2026 | 30/06/2026 | AWS WAF |
| 4 | - Test E2E: duyệt phim → ghế → VNPay → vé.<br>- Kiểm tra Admin + /health trên production. | 01/07/2026 | 01/07/2026 | Live app |
| 5 | - Public repo GitHub; cập nhật README / DEPLOY docs.<br>- Ghi lại kiến trúc và checklist vận hành. | 02/07/2026 | 02/07/2026 | GitHub |

### Kết quả đạt được:
* Frontend production ổn định trên Amplify Hosting + WAF.
* Luồng đặt vé E2E chạy được trên môi trường live.
