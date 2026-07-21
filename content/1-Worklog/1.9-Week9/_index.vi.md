---
title: "Worklog Tuần 9"
date: 2026-04-17
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---
### Mục tiêu tuần 9:
* Xây dựng backend serverless: API Gateway, Lambda, DynamoDB, SQS.
* Hoàn thiện luồng khóa ghế và tạo booking bất đồng bộ.

### Các công việc cần triển khai:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 6 | - Thêm Lambda booking-api + HTTP API (movie-booking-api).<br>- Route GET /health, ANY /{proxy+}. | 12/06/2026 | 12/06/2026 | API Gateway HTTP API |
| 2 | - Tạo DynamoDB BookingStoreTable (pk/sk, TTL).<br>- Map Amplify Data tables (Movie, Booking, Ticket…). | 15/06/2026 | 15/06/2026 | DynamoDB single-table |
| 3 | - Tạo SQS BookingQueue + DLQ.<br>- Lambda booking-worker consume queue. | 16/06/2026 | 16/06/2026 | SQS + Lambda ESM |
| 4 | - API lock seats / create booking.<br>- Cập nhật VITE_API_URL từ amplify_outputs.json. | 17/06/2026 | 17/06/2026 | Project backend.ts |
| 5 | - Kiểm thử /health, /movies, lock ghế trên sandbox.<br>- Review IAM role tối thiểu cho Lambda. | 18/06/2026 | 18/06/2026 | AWS Console |

### Kết quả đạt được:
* Backend serverless hoạt động: API → Lambda → DynamoDB / SQS.
* Luồng đặt vé đồng bộ + worker bất đồng bộ chạy trên sandbox.