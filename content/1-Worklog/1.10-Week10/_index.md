---
title: "Week 10 Worklog"
date: 2026-04-17
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---
### Week 10 Objectives:
* Integrate VNPay sandbox payment and finalize e-tickets.
* Enable CloudWatch RUM; handle API / CORS / env errors during demo.

### Tasks to be implemented:
| Day | Tasks | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| Fri | - Configure VNPAY_TMN_CODE, VNPAY_HASH_SECRET.<br>- API to create payment URL + return URL. | 19/06/2026 | 19/06/2026 | VNPay sandbox docs |
| Mon | - UI Checkout → redirect VNPay → Payment result.<br>- Issue e-ticket (ticket code / QR placeholder). | 22/06/2026 | 22/06/2026 | Frontend payment flow |
| Tue | - Enable CloudWatch RUM (spirit-movie-rum).<br>- Integrate RUM SDK on the frontend. | 23/06/2026 | 23/06/2026 | CloudWatch RUM |
| Wed | - Debug CORS, env, seat lock TTL.<br>- View Lambda logs / API latency on CloudWatch. | 24/06/2026 | 24/06/2026 | CloudWatch Logs |
| Thu | - Finalize Admin: Dashboard, Movies, Bookings, Traffic.<br>- Assign user to Cognito admin group. | 25/06/2026 | 25/06/2026 | Cognito Groups |

### Week 10 Achievements:
* VNPay sandbox payment and e-tickets operate end-to-end.
* RUM + Admin Traffic support monitoring real-world performance.
